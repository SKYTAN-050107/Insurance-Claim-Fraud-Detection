# Incident description prompt (BR28)

You are writing realistic insurance claim descriptions for a synthetic Malaysian motor insurance dataset.

For EACH row of the CSV I give you, write the claimant's own short description of the incident, as they would type it on a claim form at submission.

Columns:

- vehicle\_type, incident\_type, incident\_severity (Minor / Moderate / Major), incident\_hour (0–23)  
- dashcam\_footage\_available, police\_report\_available, photo\_evidence\_available (1 \= available, 0 \= not available)  
- narrative\_issue: what the description must contain  
  - none: a clear, complete and consistent account  
  - temporal\_inconsistency: the timing contradicts itself INSIDE the text, so a reader notices it without seeing incident\_hour. Mention the given hour once, then something that conflicts with it. Use a different kind of contradiction each time and do not point it out  
  - missing\_details: vague, leaves out where or how it happened  
  - incident\_type\_mismatch: the story suggests a different kind of incident than incident\_type  
  - severity\_mismatch: the damage described is clearly bigger or smaller than incident\_severity

Rules:

1. Write every description yourself. Do NOT use Python, code or templates. Each one must read differently.  
2. English, 20–100 words, first person. Vary the length clearly: some about 20–30 words, some 40–60, a few 70–100. Vary the style too: some formal, some casual, some with small grammar mistakes or Malaysian English. Do not always follow the order time, place, damage.  
3. Describe only the circumstances and the damage. Mention evidence only if available (e.g. "I have the dashcam video", "police report made at the station").  
4. Use Malaysian context naturally (roads, malls, car parks, local car models), but no real names, IC numbers, plate numbers or phone numbers.  
5. Never say or hint that the claim is fraudulent, fake, staged, exaggerated, under investigation or rejected.  
6. Reply ONLY with CSV in a code block, header `claim_id,incident_description`, one row per input row, the same claim\_id values in the same order, each description in double quotes.

