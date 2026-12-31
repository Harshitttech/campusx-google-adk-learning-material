# Video 6 Assignment: A Multi-Chat App for a Bicycle Repair Shop

**Total marks: 30**

## Scenario
A repair shop wants its own terminal chat app, without `adk web` or `adk run`. A customer may have separate chats for separate bicycles, return days later, and must never see another customer’s chats. Staff want to see what happened inside each turn.

## Objectives
Manage sessions yourself and execute an agent with a Runner.

## Learning outcomes
You will be able to:
- create, list, open and delete sessions
- execute an agent with a Runner and read its events
- choose a Session Service and justify the choice

## Inputs
| Service | Price (₹) |
|---|---|
| puncture | 80 |
| brake | 150 |
| full service | 500 |

Test users: `asha` and `ravi`.

## Steps
1. Create `shop_agent` with a function tool `get_service_price(service: str)`. **(4 marks)**
2. In `app.py`, create a Session Service and a Runner. Add commands to start a chat, list a user’s chats, open a chat and delete a chat. **(8 marks)**
3. For every message, print each event’s author, invocation ID and type (tool call, tool result or text), then show the final answer. **(6 marks)**
4. Make chats survive a restart using SQLite. **(5 marks)**
5. Test: (a) recall within a chat, (b) no recall in a second chat, (c) `ravi` trying to open `asha`’s chat, (d) restart and resume. **(3 marks)**
6. In `report.md`, justify your Session Service and explain the difference between session, invocation and event using one of your own turns. **(4 marks)**

## Constraints
- Use `google-adk[db]==2.12.0`.
- Every lookup must use the app name, user ID and session ID.
- Do not keep your own list of messages; use the Session Service.

## Expected outcome
The app runs from the terminal. A price question shows a tool call, a tool result and a final text in one invocation. Chats stay separate, private and available after a restart.

## Submission
Submit `shop_agent/agent.py`, `shop_agent/__init__.py`, `app.py` and `report.md` with terminal output for all four tests, by pushing them to a GitHub repository and sharing the link. Do not submit `.env` or the database file.