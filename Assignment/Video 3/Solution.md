# Video 3 Solution: TechFest Hall Booking Agent
 
## Setup
Install with `pip install google-adk==2.12.0`. Create `hall_agent/` with the two files below and a `.env` file containing `GOOGLE_API_KEY=your-key`. Run `adk web` from the folder that contains `hall_agent/`.
 
`__init__.py`
 
```python
from . import agent
```
 
`agent.py`
 
```python
from datetime import date as Date
 
from google.adk.agents import Agent
from google.adk.tools import AgentTool, FunctionTool
 
MODEL = "gemini-3.6-flash"
HALLS = {"Lab Block Hall": 60, "Seminar Hall": 120, "Auditorium": 500}
BOOKINGS = {("Auditorium", "2027-02-12"): "Existing event"}
 
 
def _error(message: str) -> dict:
    return {"status": "error", "error_message": message}
 
 
def _check(date: str, attendees: int) -> str | None:
    try:
        valid = Date.fromisoformat(date).isoformat() == date
    except ValueError:
        valid = False
    if not valid:
        return "Date must be a real date in YYYY-MM-DD format."
    if attendees <= 0:
        return "Attendees must be a positive number."
    return None
 
 
def find_halls(date: str, attendees: int) -> dict:
    """Find free halls that can hold an event.
 
    Args:
        date: Event date in YYYY-MM-DD format.
        attendees: Expected number of people.
 
    Returns:
        status, and on success a list of halls, smallest first.
    """
    problem = _check(date, attendees)
    if problem:
        return _error(problem)
    halls = [
        {"hall": name, "capacity": size}
        for name, size in sorted(HALLS.items(), key=lambda item: item[1])
        if size >= attendees and (name, date) not in BOOKINGS
    ]
    return {"status": "success", "halls": halls}
 
 
def book_hall(hall: str, date: str, attendees: int, event_name: str) -> dict:
    """Book one hall. Use only after the user has chosen a hall.
 
    Args:
        hall: Exact hall name returned by find_halls.
        date: Event date in YYYY-MM-DD format.
        attendees: Expected number of people.
        event_name: Name of the event, as given by the user.
 
    Returns:
        status, and the booking details or an error message.
    """
    problem = _check(date, attendees)
    if problem:
        return _error(problem)
    if hall not in HALLS:
        return _error(f"Unknown hall. Choose from: {', '.join(HALLS)}.")
    if attendees > HALLS[hall]:
        return _error(f"{hall} holds only {HALLS[hall]} people.")
    if (hall, date) in BOOKINGS:
        return _error(f"{hall} is already booked on {date}.")
    if not event_name.strip():
        return _error("Event name is required.")
    BOOKINGS[(hall, date)] = event_name.strip()
    return {"status": "success", "hall": hall, "date": date,
            "event_name": event_name.strip()}
 
 
announcement_writer = Agent(
    name="announcement_writer",
    model=MODEL,
    description="Writes a short event notice from the details it is given.",
    instruction="Write a notice of at most 60 words. Use only the details given.",
)
 
root_agent = Agent(
    name="hall_agent",
    model=MODEL,
    description="Finds and books college halls.",
    instruction=(
        "Help users book halls. Ask for any missing date, attendee count or "
        "event name; never invent them. Call find_halls before book_hall. "
        "Say a hall is booked only if book_hall returns success. "
        "Call announcement_writer only when the user asks for a notice, "
        "and include all event details in your request to it."
    ),
    tools=[
        find_halls,
        FunctionTool(book_hall, require_confirmation=True),
        AgentTool(agent=announcement_writer),
    ],
)
```
 
## How it works
- The model reads each tool’s name, docstring and parameter types, then requests a call. ADK runs the function and returns the result to the model.
- The rules are inside the functions, so a mistaken or manipulated model cannot book an invalid slot.
- `require_confirmation=True` pauses the write action until the user approves it.
- `AgentTool` lets the main agent consult the writer and keep control of the conversation. The writer gets only what the main agent passes to it.
 
## Written answers (Task 6)
- **Rules in code:** A model may misread an instruction, but a Python check runs every time.
- **Confirmation only for booking:** Searching changes nothing. Booking takes a slot that others may need.
- **Writer as a tool:** The main agent needs the notice back and must stay in charge of the conversation.
 
## Acceptable alternatives
- Returning a `rejected` status with a reason instead of `error`.
- Storing bookings in SQLite, or requesting confirmation through `ToolContext`.
 
## What to check, since model output varies
Check the events panel rather than the wording: the right tool is called with the right arguments, nothing is saved before confirmation, and nothing is saved after a rejection. The model may refuse an oversized booking after `find_halls` without calling `book_hall`; that is acceptable. Bookings reset when the server restarts.
 
## Common mistakes and feedback
| Mistake | Feedback |
|---|---|
| Rules written only in the instruction | Instructions guide the model; code enforces the rule. |
| No docstring or type hints | The model depends on them to choose tools and arguments. |
| Returning only `True` or `False` | Say what happened and why, so the model can explain it. |
| Using `sub_agents` for the writer | That hands the conversation over; this task needs a tool call that returns. |
| Model says “booked” before approval | Report success only from the tool result. |
 