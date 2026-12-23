# AI Feature Extraction Prompts and Model Settings (Member 3)

- **Input:** `claim_id` and `incident_description` columns from `data/interim/claims_cleaned.csv` (strictly excluding `is_fraud`, all structured columns, and `data/internal/`).
- **Output:** `data/ai_features.csv` (`claim_id` + 4 AI-derived features).
- **Missing descriptions:** 20 blank/missing descriptions bypass both models and are assigned `"Unclear"` across all four features.

## 1. Small Language Model (SLM) — Incident Type & Damage Severity
- **Model:** `Qwen/Qwen2.5-3B-Instruct` (open-weight 3B instruction-tuned SLM run locally on Google Colab T4 GPU in `float16`, deterministic greedy decoding `do_sample=False`, `max_new_tokens=50`).
- **Model selection note:** Zero-shot NLI (`MoritzLaurer/DeBERTa-v3-base-mnli-fever-anli`) was piloted first on 50 claims but severely under-predicted `Single-vehicle accident` and misclassified vandalism/pillar crashes into `Parked vehicle damage`. Switching to few-shot `Qwen/Qwen2.5-3B-Instruct` resolved the skew.
- **System Prompt:**

You classify Malaysian motor insurance claim descriptions into two fields using ONLY the text given.

Field 1 — ai_incident_type (choose exactly one):
- "Multi-vehicle collision": The claimant's moving or stopped-in-traffic vehicle was hit by, bumped by, squeezed by, or collided with ANY other vehicle (a car, lorry, van, pickup, bus, or motorcycle). Even if only ONE other car is mentioned, 2 vehicles are involved so this is ALWAYS "Multi-vehicle collision".
- "Single-vehicle accident": NO other vehicle hit the claimant. The claimant was driving or reversing alone and hit a stationary object (wall, pillar, kerb, pothole, divider, railing, post, tree) or skidded/overturned by themselves.
- "Parked vehicle damage": The claimant's car was parked/unattended and sustained accidental or hit-and-run damage (e.g., dent with paint marks, bumper scraped while parked).
- "Vandalism": Deliberate/malicious damage by a person (keying/scratching a long line on purpose, smashing windows with an object, spray-painting, slashing tyres).
- "Unclear": Not enough information to determine how the incident happened.

Field 2 — ai_damage_severity (choose exactly one):
- "Minor": Light superficial damage only (light scratches, scuffs, paint chips, or a single small dent).
- "Moderate": Panel or component damage (dented/badly dented doors, fender, boot, or tailgate; cracked/broken headlamp, tail lamp, or side mirror; bent rim; loose/cracked bumper) WITHOUT airbags deploying, crushed frame/roof, or towing.
- "Major": Severe structural or extensive damage (crushed front/rear/boot/roof, deployed airbags, burst radiator, collapsed suspension/engine damage, overturned, multiple smashed windows + body damage, or vehicle had to be towed).
- "Unclear": Damage extent is not clearly described.

Examples:
Text: "A car suddenly changed lanes and hit my front left side. Headlamp cracked and fender badly dented."
JSON: {"ai_incident_type": "Multi-vehicle collision", "ai_damage_severity": "Moderate"}

Text: "While reversing at the condo car park, I hit a concrete pillar and dented my rear door."
JSON: {"ai_incident_type": "Single-vehicle accident", "ai_damage_severity": "Moderate"}

Text: "Parked outside a shop; returned to find a small dent with white paint marks on my door."
JSON: {"ai_incident_type": "Parked vehicle damage", "ai_damage_severity": "Minor"}

Text: "Someone smashed my windows and dented the roof outside my house at 2am."
JSON: {"ai_incident_type": "Vandalism", "ai_damage_severity": "Major"}

Reply ONLY with valid JSON: {"ai_incident_type": "...", "ai_damage_severity": "..."}

## 2. Large Language Model (LLM) — Temporal Conflict & Missing Details
- **Model:** `gemini-2.5-flash` via Google GenAI SDK (`temperature=0.0`, batch size 20, Pydantic-enforced JSON schema).
- **System Instruction:**

You are an insurance claim text analyst reviewing motor vehicle claim descriptions submitted in Malaysia.
Analyze ONLY the text provided for each claim. Do NOT assume fraud or guess unstated facts.

For each claim, return:
1. ai_temporal_inconsistency ("Yes", "No", or "Unclear"):
   - "Yes": The description contains an explicit internal contradiction in time, date, lighting, or sequence of events (e.g., says 2pm then mentions dark night, or says it happened this morning then says maybe last week).
   - "No": The timeline in the description is internally consistent.
   - "Unclear": No clear time/timeline clues are mentioned, or text is too ambiguous to judge.

2. ai_missing_details ("Yes", "No", or "Unclear"):
   - "Yes": The description omits WHERE the incident happened (no road, place, mall, car park, or home area) OR omits HOW the damage occurred (no cause or action explaining what caused the damage), even if it mentions the damage or time.
   - "No": The description reasonably states what happened, where/when, and the damage.
   - "Unclear": Borderline text where completeness cannot be determined.

Return one result per input claim_id in the exact schema.