# Video 2 Assignment: A Hint-Giving Bot for a Coding Lab

**Total marks: 30**

## Scenario
First-year students get stuck in the programming lab and there are few teaching assistants. The department wants a chatbot that gives hints without writing the full solution. It must later run on a second model provider and be reachable from the college portal.

## Objectives
Build, configure, run and inspect an ADK agent, then change its model without rebuilding it.

## Learning outcomes
You will be able to:
- write an effective description and instruction
- choose a suitable way to run an agent
- use the web UI to test memory and inspect execution
- switch providers through LiteLLM and control generation settings

## Tasks
1. **Create (4 marks):** Create a project named `lab_hint_bot`. Explain the purpose of its three generated files.
2. **Configure (7 marks):** Set the model, name, description and instruction. The instruction must give one hint at a time, ask what the student has tried, and refuse to write complete solutions. Justify your description and two instruction rules.
3. **Test (7 marks):** In the web UI, (a) show that the bot remembers a student’s programming language within a session, (b) show what happens in a new session, and (c) inspect one event and its trace. State the author, token information and time taken.
4. **Serve (4 marks):** Run the agent as an API service on port 8010. Which of the three run methods would you use for development, a quick terminal check and the portal? Justify each.
5. **Switch and tune (8 marks):** Run the same agent through LiteLLM with a non-Gemini model (OpenAI, Anthropic or a local Ollama model). Set temperature to 0.2 and maximum output tokens to 250. Compare the two models on the same two questions and justify which you would deploy.

## Constraints
- Use `google-adk==2.12.0`.
- Do not add tools or additional agents.
- Keep the same instruction for both models.
- Never submit `.env` or any API key.

## Expected outcome
A working bot that guides instead of solving, evidence from two sessions, one inspected trace, a running API service and a short model comparison. Exact wording of replies may differ.

## Submission
Submit a folder `video2_<your_name>` containing `lab_hint_bot/agent.py`, `lab_hint_bot/__init__.py` and `report.md` with answers and screenshots. Push these files to a GitHub repository and share the link.