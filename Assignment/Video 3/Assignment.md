# Video 3 Assignment: TechFest Hall Booking Agent

**Total marks: 30**

## Objectives
Build a Google ADK agent that helps a college club find and book a hall. It must use custom function tools for facts and actions, and another agent as a tool for writing.

## Learning outcomes
You will be able to:
- write function tools that a model can choose and call correctly
- enforce business rules in code and confirm write actions
- use one agent as a tool of another
- check tool calls in the events panel

## Data (copy into your code)
| Hall | Capacity |
|---|---|
| Lab Block Hall | 60 |
| Seminar Hall | 120 |
| Auditorium | 500 |

Existing booking: Auditorium on 2027-02-12.

## Steps
1. Write `find_halls(date: str, attendees: int)`. Return free halls that are large enough, smallest first. **(6 marks)**
2. Write `book_hall(hall: str, date: str, attendees: int, event_name: str)`. Save the booking in memory. **(7 marks)**
3. Require user confirmation before `book_hall` runs. **(4 marks)**
4. Create an `announcement_writer` agent and give it to the main agent with `AgentTool`. It writes a notice of at most 60 words. **(5 marks)**
5. Write the main agent’s instruction: search before booking, never invent details, ask for anything missing, and write a notice only when the user asks. **(4 marks)**
6. In `report.md`, justify in two or three sentences each why the rules are in code, why only booking needs confirmation and why the writer is a tool. **(4 marks)**

## Constraints
- Use `google-adk==2.12.0`. Do not use built-in tools.
- Every function tool needs type hints, a docstring and a dictionary result with a `status` key.
- The rules (date format YYYY-MM-DD, positive attendee count, known hall, capacity, no double booking) must be enforced in Python, not only in the instruction.

## Expected outcome
| Request | Expected behaviour |
|---|---|
| “Which halls fit 100 people on 2027-02-12?” | Only Seminar Hall |
| “Book Seminar Hall for CodeSprint, 100 people, 2027-02-12” | Asks for confirmation, then books |
| The same booking again | Rejected as already booked |
| “Book Lab Block Hall for 80 people” on any date | Rejected: too small |
| “Book a hall for our event” | Asks for the missing details |

## Submission
Submit `hall_agent/agent.py`, `hall_agent/__init__.py`, `report.md` and a screenshot of the `adk web` events panel showing your tool calls. Never submit your `.env` file or API key. Push these files to a GitHub repository and share the link.