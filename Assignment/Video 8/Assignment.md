# Video 8 Assignment: A Travel Desk That Remembers

**Total marks: 30**

## Scenario
A travel booking desk wants its assistant to remember what travellers have said, such as seat choices or journeys they avoid, even after the application restarts. One traveller must never receive another's memories. To limit noise and cost, only the traveller's messages are to be stored.

## Objectives
Save selected events to persistent memory and retrieve them in later sessions.

## Learning outcomes
You will be able to:
- distinguish session history, user-scoped state and memory
- save events incrementally using a callback
- compare `load_memory` with `preload_memory`
- recognise the limits of keyword search

## Inputs
- Travellers: `meera` and `kabir`
- Meera's first session: "I always want a window seat on trains."
- Meera's second session: "I avoid overnight journeys."
- Later sessions: "Book my usual seat to Pune." and "Suggest how I should travel to Goa." (Meera), and the Pune message again (Kabir)

## Tasks
1. **Plan (5 marks):** For a traveller's account name, a casual remark about disliking overnight journeys, and "make it two" within one chat, choose user state, memory or session history. Give reasons.
2. **Save (8 marks):** Attach a callback that runs when the agent finishes and saves only the user's messages from that turn, using `add_events_to_memory`. Do not assume a turn has exactly two events.
3. **Retrieve (6 marks):** Give the agent `load_memory` or `preload_memory`, selectable by the environment variable `MEMORY_TOOL` (`load` or `preload`).
4. **Persist (4 marks):** Write `run_agent.py` with `SqliteMemoryService` and two commands, `save` and `recall`, run as separate processes.
5. **Test (4 marks):** With both retrieval tools, show recall after a restart and isolation between travellers. Also search Meera's memory for `seat` and for `chair`.
6. **Reflect (3 marks):** Which retrieval tool suits the Goa request with this memory service, and why? Name one limitation that Vertex AI Memory Bank would address, and one cost or setup trade-off.

## Constraints
- Use `google-adk==2.12.0` with model `gemini-3.6-flash`.
- Do not copy facts into state or global variables to imitate memory.
- Do not use `add_session_to_memory` in your callback.
- Vertex AI setup is not required.
- Delete the database before a fresh test run. Do not commit it.

## Expected outcome
After a restart, Meera's seat choice can be found from a new session. Kabir cannot see it. The database holds user messages only.

## Submission
Submit `trip_agent/agent.py`, `trip_agent/__init__.py`, `run_agent.py` and `report.md` (Tasks 1 and 6, plus terminal output), by pushing them to a GitHub repository and sharing the link. Do not submit `.env` or the database.