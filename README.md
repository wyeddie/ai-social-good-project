1. The problem and who it affects
Maria, a Fremont resident, lives near an area where a homeless encampment has formed in a park. She filed a report via 311 that included descriptions of rodents, insects, blocked sidewalks, and other unsanitary conditions. The system routes the complaint to a singular department, which is most likely the Park & Recreation department due to the location of the encampment. Even though a cleanup crew arrived, the sidewalk blockage and the public health issues were never addressed because the Code Enforcement and Environmental Service departments were never involved in the issue. The problem stems from the fact that the schema essentially forces the response to be a single department, and the public is the ones that are suffering from it.

2. The AI capability used and why it fits
Image Recognition was used in Lab 3 as Maria attached a photo and Gemini returned four fields: public health impact, urgency, recommended action, problem. In Lab 2, we did structured data extraction as Maria passed a JSON schema and extended Lab2’s original schema with two additional fields.

3. The workflow 
The work flow begins when the user submits a photo along with their text complaint. This  is then sent to Gemini to analyze the images as well as complete the schema-constrained extraction. The output is JSON along with the department, secondary_department, priority, and needs_human_review. The cases that successfully auto-route go directly to the department while flagged cases go to the human review queue.
<img width="1132" height="853" alt="Image" src="https://github.com/user-attachments/assets/df9b1a4f-da4e-4b61-b9cc-f33913009a89" />

