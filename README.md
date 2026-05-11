1. The problem and who it affects
Maria, a Fremont resident, lives near an area where a homeless encampment has formed in a park. She filed a report via 311 that included descriptions of rodents, insects, blocked sidewalks, and other unsanitary conditions. The system routes the complaint to a singular department, which is most likely the Park & Recreation department due to the location of the encampment. Even though a cleanup crew arrived, the sidewalk blockage and the public health issues were never addressed because the Code Enforcement and Environmental Service departments were never involved in the issue. The problem stems from the fact that the schema essentially forces the response to be a single department, and the public is the ones that are suffering from it.

2. The AI capability used and why it fits
Image Recognition was used in Lab 3 as Maria attached a photo and Gemini returned four fields: public health impact, urgency, recommended action, problem. In Lab 2, we did structured data extraction as Maria passed a JSON schema and extended Lab2’s original schema with two additional fields.

3. The workflow 
The work flow begins when the user submits a photo along with their text complaint. This  is then sent to Gemini to analyze the images as well as complete the schema-constrained extraction. The output is JSON along with the department, secondary_department, priority, and needs_human_review. The cases that successfully auto-route go directly to the department while flagged cases go to the human review queue.
<img width="1132" height="853" alt="Image" src="https://github.com/user-attachments/assets/df9b1a4f-da4e-4b61-b9cc-f33913009a89" />

<img width="1653" height="592" alt="Image" src="https://github.com/user-attachments/assets/da1680a0-6244-4871-971c-934eea5980ef" />

<img width="1048" height="1024" alt="Image" src="https://github.com/user-attachments/assets/715d5944-d703-4bd0-8bf1-e972412c0f4c" />

<img width="1991" height="751" alt="Image" src="https://github.com/user-attachments/assets/5f9d4c3f-6e87-4378-a2e4-f77fd973901a" />

4. One failure case tied to a lab output
The failure case is when someone makes the report in a language other in English.
<img width="492" height="247" alt="Image" src="https://github.com/user-attachments/assets/e7889f2f-9625-4d2c-90d4-e1cb5ad50982" />

6. The oversight decision and the one change, each with its tradeoff stated
OVERSIGHT DECISION: If the priority is said to be high, or returns multiple departments, or talks about a person rather than property, the complaint is held in a human review queue before unsuccessful auto-routes. When running Lab 2, homeless encampment inputs that mentioned the help of different departments returned a single department continuously, proving that the AI is confident and consistent in being only partially able to solve the issue. This shows the need for human review and indicates the mistakes of the system.

THE ONE CHANGE: We added on to the schema and added “secondary_departments”(list of strings) and “needs_human_review”(boolean). Whenever another department is involved, secondary_department gets populated by the model, in turn setting needs_human_review to equal true when the complaint is regarding something to do with hazardous waste, a person is involved, or something that is a HIGH priority. 

TRADEOFF: The trade off mainly comes with time as when flagged entries are sitting in a queue rather than automatically being routed, a delay starts to form for the cases that are the highest priority. Along with this, we are completely adding a human into the workflow which is what the auto-routing process was supposed to be a replacement for. The tradeoff is acceptable for the cases that involve people or the ones that are HIGH priority.

