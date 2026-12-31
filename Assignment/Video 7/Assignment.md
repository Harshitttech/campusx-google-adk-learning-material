# Video 7 Assignment: A Reservation Desk for a Public Library

**Total marks: 30**

## Scenario
A public library wants an assistant that keeps a member's reservation list correct, remembers each member across visits, applies a library-wide deposit discount and follows a reply-style setting chosen in the app.

## Objectives
Keep important facts in state, give each one the right scope, and change state in four ways.

## Learning outcomes
You will be able to:
- choose between session, `user:`, `app:` and `temp:` state
- update state at session creation, through tools, with `output_key` and with `state_delta`
- use state in instructions, including values that may be missing
- check state rather than trust the agent's reply

## Inputs
| Book | Deposit (₹) |
|---|---|
| Wings of Fire | 300 |
| Train to Pakistan | 250 |
| Godan | 200 |

Library-wide discount: 10%. Test members: `meera` and `arjun`.

## Tasks
1. **Plan (5 marks):** For each of these, give the state key, scope and reason: member name, reply language, reservation list, discount, deposit before discount, last reply, reply style.
2. **Session setup (3 marks):** In `run_agent.py`, create every session with an empty list, and seed the discount only once, in the first session.
3. **Tools (9 marks):** Write tools that save the name and language, add a book, remove a book, calculate the deposit and apply the discount. The last two must pass the subtotal using temporary state. Reject unknown books, duplicates and removal of unlisted books.
4. **Instruction and output (4 marks):** Reference state in the instruction, handle missing values, and save the final reply using `output_key`.
5. **App setting (3 marks):** Send a reply style (`short` or `detailed`) from application code using `state_delta`.
6. **Test (4 marks):** Print state after each step: save a profile, add two books, remove one, ask for the deposit, try to add a book that is not in the table, then open a new session for `meera` and one for `arjun`.
7. **Reflect (2 marks):** The agent says "Removed", but the list is unchanged. Give a likely cause and explain how you would confirm it.

## Constraints
- Use `google-adk==2.12.0` with model `gemini-3.6-flash`, and `InMemorySessionService`.
- Change state only through the four methods above; do not edit `session.state` directly.
- Do not keep member data in global variables.

## Expected outcome
The list matches every successful add and remove. The deposit for Wings of Fire alone is ₹270. `meera`'s new session keeps her name and language but has an empty list. `arjun` sees the discount but none of her details. No `temp:` key remains in stored state.

## Submission
Submit `library_agent/agent.py`, `library_agent/__init__.py`, `run_agent.py` and `report.md` (Tasks 1 and 7, plus terminal output). Do not submit `.env`. Push these files to a GitHub repository and share the link.