# Video 5 Assignment: Hostel Complaint Intake Agent

**Total marks: 30**

## Scenario
Students send hostel complaints as free text, often in mixed English and Hindi. The warden’s software needs clean records to store and to route. Wrong or invented values cause the wrong worker to be sent.

## Objectives
Design a schema that code can trust and use its result from session state.

## Learning outcomes
You will be able to:
- explain why prompt-only JSON is unreliable
- design a Pydantic schema with nulls, lists, fixed values and ranges
- use `output_schema` and `output_key`
- act on stored output in ordinary code

## Tasks
1. **Reason (4 marks):** A teammate wants to ask for JSON in the prompt and extract values with patterns. Give three specific ways this could fail for this scenario.
2. **Design (10 marks):** Create a `Complaint` model with: student name, room number, one or more issue types (Electrical, Plumbing, Internet, Furniture, Other), days the problem has lasted (0 to 365), urgency (Low, Medium, High) and whether the warden must act. Unmentioned details must be null. If there is no issue, the issue list is empty. The warden field is always true or false. Add field descriptions.
3. **Agent (6 marks):** Use the model as `output_schema` and store the result under `complaint`. State your urgency rules in the instruction.
4. **Route (5 marks):** Write a Python function that takes the stored dictionary and returns the teams to notify. High urgency or a warden flag must include the warden.
5. **Test and justify (5 marks):** Test (a) a complaint with no name, (b) one with two problems, (c) an issue outside your list and (d) a plain “Hi” after a real complaint. Explain what happens to state in (d), how you would avoid losing the record and why each optional field is optional.

## Constraints
- Use `google-adk==2.12.0`.
- No regular expressions or manual text parsing.
- Never guess a missing name, room number or duration.
- Room numbers may contain letters, such as B-12.

## Expected outcome
Every reply is a record that matches the schema, missing single values are null (ADK leaves null fields out of the stored state), invalid values are rejected and the routing function returns the correct teams. Model judgements such as urgency may vary at borderline cases.

## Submission
Submit `complaint_agent/agent.py`, `complaint_agent/__init__.py` and `report.md` with test screenshots, including the State tab. Do not submit `.env`. Push these files to a GitHub repository and share the link.