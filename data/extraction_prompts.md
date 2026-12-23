# Notebook 03 | Narrative feature extraction

## Qwen/Qwen2.5-3B-Instruct

Float16, batch size 8. Input prefix: Claim description: 

Average next-letter logits after aligning answer positions. Apply the evidence checks in Section 3.4. Missing narratives receive Unclear.

### ai_incident_type · order 1

Classify how the claimant's vehicle was damaged. Use only the narrative.
Multi-vehicle collision: another motor vehicle makes contact in traffic. Includes a car behind tapping the claimant in a queue, at a toll, at a red light or waiting to exit a garage. A motorcycle also counts.
Single-vehicle accident: the claimant hits a fixed object, skids, rolls over or reverses into a pillar without hitting another vehicle. Driving into a parking bay is still driving.
Parked vehicle damage: claimant already parked or left the vehicle and discovered accidental damage, even if another car reversed into it or a shopping cart struck it. A parking location alone is insufficient.
Vandalism: deliberate acts against the car such as keying, slashing or smashing. This takes priority over being parked.
Unclear: no cause can be inferred. Ignore damage severity. Do not infer a crash type from a location.
Choose exactly one letter.
A = Multi-vehicle collision
B = Single-vehicle accident
C = Parked vehicle damage
D = Vandalism
E = Unclear

### ai_incident_type · order 2

Classify how the claimant's vehicle was damaged. Use only the narrative.
Multi-vehicle collision: another motor vehicle makes contact in traffic. Includes a car behind tapping the claimant in a queue, at a toll, at a red light or waiting to exit a garage. A motorcycle also counts.
Single-vehicle accident: the claimant hits a fixed object, skids, rolls over or reverses into a pillar without hitting another vehicle. Driving into a parking bay is still driving.
Parked vehicle damage: claimant already parked or left the vehicle and discovered accidental damage, even if another car reversed into it or a shopping cart struck it. A parking location alone is insufficient.
Vandalism: deliberate acts against the car such as keying, slashing or smashing. This takes priority over being parked.
Unclear: no cause can be inferred. Ignore damage severity. Do not infer a crash type from a location.
Choose exactly one letter.
A = Parked vehicle damage
B = Vandalism
C = Unclear
D = Multi-vehicle collision
E = Single-vehicle accident

### ai_damage_severity · order 1

Classify physical damage only. Ignore the accident type, repair price and emotional language.
Minor: superficial paint chips, light scuffs, scratches, or a small shallow dent alone.
Moderate: a damaged door, substantial dent, broken mirror or light, bent rim, split bumper, loose panel or broken component. Several damaged panels or a door that sticks are still Moderate without severe evidence.
Major: explicit structural collapse, crushed body or roof, deployed airbags, required towing, rollover, engine failure or damage, ruptured radiator, collapsed suspension, or multiple smashed windows with extensive additional damage.
Unclear: no usable damage detail. Do not predict Major just because a collision sounded forceful.
Choose exactly one letter.
A = Minor
B = Moderate
C = Major
D = Unclear

### ai_damage_severity · order 2

Classify physical damage only. Ignore the accident type, repair price and emotional language.
Minor: superficial paint chips, light scuffs, scratches, or a small shallow dent alone.
Moderate: a damaged door, substantial dent, broken mirror or light, bent rim, split bumper, loose panel or broken component. Several damaged panels or a door that sticks are still Moderate without severe evidence.
Major: explicit structural collapse, crushed body or roof, deployed airbags, required towing, rollover, engine failure or damage, ruptured radiator, collapsed suspension, or multiple smashed windows with extensive additional damage.
Unclear: no usable damage detail. Do not predict Major just because a collision sounded forceful.
Choose exactly one letter.
A = Major
B = Unclear
C = Minor
D = Moderate

## gemini-2.5-flash

Temperature 0, up to 20 ID and description pairs per batch, JSON schema.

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

## Incident checks after Qwen

On every run, Section 3.4 checks the description for deliberate damage, an already parked claimant, fixed objects or road hazards, and contact with another road user. Vandalism without supporting evidence becomes Unclear unless another cause is established. Otherwise the model decision is retained. The original checkpoint is preserved. See incident_result in Notebook 03 for the exact patterns and priority. The declaration and fraud label are excluded.