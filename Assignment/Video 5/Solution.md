# Video 5 Solution

## Task 1: Why prompt-only JSON and patterns fail
Any three: the reply may be wrapped in a Markdown block or start with extra text; a key may appear as `room` instead of `room_number`; days may arrive as the text "three"; a key may be missing; and patterns break when students word the same problem differently.

## Tasks 2–4: Code
Install with `pip install google-adk==2.12.0`. Create a folder `complaint_agent/` with the two files below and a `.env` file containing `GOOGLE_API_KEY=your-key`. Run `adk web` from the folder that contains `complaint_agent/`.

`__init__.py`

```python
from . import agent
```

`agent.py`

```python
from typing import Literal

from google.adk.agents import Agent
from pydantic import BaseModel, Field

Issue = Literal["Electrical", "Plumbing", "Internet", "Furniture", "Other"]


class Complaint(BaseModel):
    student_name: str | None = Field(None, description="Name, only if stated")
    room_number: str | None = Field(None, description="Room, such as B-12")
    issues: list[Issue] = Field(
        default_factory=list, description="Every problem type mentioned")
    days_pending: int | None = Field(
        None, ge=0, le=365, description="Days the problem has lasted")
    urgency: Literal["Low", "Medium", "High"] | None = Field(
        None, description="Null if there is no complaint")
    needs_warden: bool = Field(description="True if the warden must act")


root_agent = Agent(
    name="complaint_agent",
    model="gemini-3.6-flash",
    description="Turns hostel complaints into structured records.",
    instruction="""
Extract a complaint record from the student's message.
Use null for anything not stated and never guess.
List only problems the student actually mentions. Wi-Fi or network faults are
Internet, not Electrical.
If there is no complaint, use an empty issues list.
Urgency: High for a safety risk or no water or power; Medium if daily use is
affected; otherwise Low.
Set needs_warden to true for safety risks, repeated complaints or when the
student asks for the warden.
""",
    output_schema=Complaint,
    output_key="complaint",
)


def teams_to_notify(record: dict) -> list[str]:
    teams = list(dict.fromkeys(record.get("issues") or []))
    if record.get("urgency") == "High" or record.get("needs_warden"):
        teams.append("Warden")
    return teams
```

## Why it works
- ADK sends the schema to the model and validates the reply against it.
- Null means “not stated”. An empty string or zero would be misleading, and 0 days can be a real value.
- A list keeps two problems separate. Fixed values stop “wifi” and “net” becoming different categories, and `Other` covers the rest.
- `output_key` stores the record in state as a dictionary, so code reads fields directly.

The schema checks shape and limits. It cannot prove that the extracted facts are true.

## Task 5: Expected behaviour
ADK leaves null fields out of the stored dictionary, so a missing key means null. Read values with `record.get(...)`.

| Test | Expected |
|---|---|
| No name | `student_name` is null |
| Two problems | Both appear in `issues` |
| Unlisted issue, such as pests | `Other` |
| “Hi” after a complaint | Empty record **overwrites** `complaint` |

**Keeping the record:** Save each non-empty record to a database before the next message, or use a new session for each complaint. A design where a separate chat agent handles greetings is also valid.

**Optional fields:** Students often leave out their name, room, duration or any complaint at all, so forcing values would invite guessing.

## What to check, since output varies
- Every reply matches the schema and unstated details are null.
- Issue types are correct for clear complaints. Urgency and the warden flag may differ in borderline cases, so judge them against the written rules.
- A safety risk, such as a sparking socket, must be High and include the warden.

## Acceptable alternatives
- An `Enum` instead of `Literal`.
- Required but nullable fields (no default).
- Routing every `Other` complaint to the warden.

## Common mistakes and feedback
| Mistake | Feedback |
|---|---|
| `room_number: int` | Room numbers can contain letters. |
| Single string for issues | Use a list. |
| Default `0` or `"Unknown"` | Use null for missing information. |
| Treating state as a permanent database | State belongs to the session and the same key is replaced. |
| Reading state as a JSON string | It is already a dictionary. |