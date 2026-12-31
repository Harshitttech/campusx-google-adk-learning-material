# Video 7 Solution: Library Reservation Desk

## Setup
Run `pip install "google-adk==2.12.0"`. Put `GOOGLE_API_KEY=your-key` in `.env` beside `run_agent.py`, then run `python run_agent.py`.

## Task 1: State plan
| Fact | Key | Scope | Reason |
|---|---|---|---|
| Member name | `user:name` | User | Needed in every visit |
| Reply language | `user:language` | User | A lasting preference |
| Reservation list | `books` | Session | Belongs to this reservation |
| Discount | `app:discount_percent` | Application | Same for all members |
| Subtotal | `temp:subtotal` | Temporary | Needed only between two tools in one invocation |
| Last reply | `last_reply` | Session | Latest reply in this chat |
| Reply style | `reply_style` | Session | Current UI choice; `user:reply_style` is fine if it should persist |

## Tasks 2 to 5: Code

`library_agent/__init__.py`
```python
from . import agent
```

`library_agent/agent.py`
```python
from google.adk.agents import Agent
from google.adk.tools import ToolContext

BOOKS = {"wings of fire": 300, "train to pakistan": 250, "godan": 200}


def save_profile(name: str, language: str, tool_context: ToolContext) -> dict:
    """Save the member's name and preferred reply language.

    Args:
        name: The member's name.
        language: The language the member wants replies in.
    """
    tool_context.state["user:name"] = name.strip()
    tool_context.state["user:language"] = language.strip().lower()
    return {"status": "success"}


def add_book(title: str, tool_context: ToolContext) -> dict:
    """Add a book to the current reservation list.

    Args:
        title: Title of the book.
    """
    title = title.strip().lower()
    books = list(tool_context.state.get("books", []))
    if title not in BOOKS:
        return {"status": "error", "message": "Not in catalogue", "books": books}
    if title in books:
        return {"status": "error", "message": "Already listed", "books": books}
    books.append(title)
    tool_context.state["books"] = books
    return {"status": "success", "books": books}


def remove_book(title: str, tool_context: ToolContext) -> dict:
    """Remove a book from the current reservation list.

    Args:
        title: Title of the book.
    """
    title = title.strip().lower()
    books = list(tool_context.state.get("books", []))
    if title not in books:
        return {"status": "error", "message": "Not on the list", "books": books}
    books.remove(title)
    tool_context.state["books"] = books
    return {"status": "success", "books": books}


def calculate_deposit(tool_context: ToolContext) -> dict:
    """Work out the deposit before discount. Call before apply_discount."""
    books = tool_context.state.get("books", [])
    if not books:
        return {"status": "error", "message": "The list is empty"}
    subtotal = sum(BOOKS[b] for b in books)
    tool_context.state["temp:subtotal"] = subtotal
    return {"status": "success"}


def apply_discount(tool_context: ToolContext) -> dict:
    """Apply the library discount. Call only after calculate_deposit."""
    subtotal = tool_context.state.get("temp:subtotal")
    if subtotal is None:
        return {"status": "error", "message": "Call calculate_deposit first"}
    percent = tool_context.state.get("app:discount_percent", 0)
    return {"status": "success", "deposit_inr": subtotal * (100 - percent) / 100}


root_agent = Agent(
    name="library_agent",
    model="gemini-3.6-flash",
    description="Handles book reservations at a public library.",
    instruction=(
        "You are a library reservation desk.\n"
        "Member name: {user:name?}\n"
        "Reply language: {user:language?}\n"
        "Books on this list: {books?}\n"
        "Reply style: {reply_style?}\n"
        "If a reply language or reply style is set, follow it in your reply. "
        f"Catalogue: {', '.join(BOOKS)}.\n"
        "Call save_profile when the member gives both name and language. "
        "Use add_book and remove_book for every change to the list. "
        "For a deposit, call calculate_deposit, then apply_discount. "
        "Never say a change happened unless the tool returned success."
    ),
    tools=[save_profile, add_book, remove_book, calculate_deposit, apply_discount],
    output_key="last_reply",
)
```

`run_agent.py`
```python
import asyncio

from dotenv import load_dotenv
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService
from google.genai import types

from library_agent.agent import root_agent

load_dotenv()
APP = "library"
service = InMemorySessionService()
runner = Runner(agent=root_agent, app_name=APP, session_service=service)


async def create_session(user_id, seed_discount=False):
    state = {"books": []}
    if seed_discount:
        state["app:discount_percent"] = 10
    session = await service.create_session(
        app_name=APP, user_id=user_id, state=state
    )
    return session.id


async def ask(user_id, session_id, text, state_delta=None):
    message = types.Content(role="user", parts=[types.Part(text=text)])
    async for event in runner.run_async(
        user_id=user_id,
        session_id=session_id,
        new_message=message,
        state_delta=state_delta,
    ):
        if event.is_final_response() and event.content and event.content.parts:
            print("Desk:", "".join(p.text or "" for p in event.content.parts))


async def show_state(user_id, session_id):
    session = await service.get_session(
        app_name=APP, user_id=user_id, session_id=session_id
    )
    print(user_id, session.state)


async def main():
    first = await create_session("meera", seed_discount=True)
    await show_state("meera", first)
    for text in (
        "I am Meera and I prefer Hindi.",
        "Add Godan and Wings of Fire.",
        "Remove Godan.",
        "What deposit do I pay?",
        "Add The Guide.",
    ):
        await ask("meera", first, text)
        await show_state("meera", first)

    await ask("meera", first, "Explain how to collect my books.",
              state_delta={"reply_style": "short"})
    await show_state("meera", first)

    for user_id in ("meera", "arjun"):
        await show_state(user_id, await create_session(user_id))


if __name__ == "__main__":
    asyncio.run(main())
```

## How it works
- **Session creation** gives every session an empty list but seeds the discount only in the first one. Later sessions, including `arjun`'s, see it because `app:` state is shared.
- **Tools** read with `tool_context.state.get` and write by assigning to a key. Each makes a copy of the list, changes it and assigns it back, so the change is recorded.
- **`temp:subtotal`** is visible to the second tool in the same invocation and is not stored afterwards.
- **`output_key`** saves the final reply as `last_reply`.
- **`state_delta`** carries the UI choice into state without asking the model to set it.
- **`?`** makes a reference optional. In ADK 2.12.0, a missing value without it raises `KeyError: Context variable not found`. The error shown in the video looks different.

## Task 6: Expected state
| Step | What should be true |
|---|---|
| New session | `books` is `[]`, discount is 10 |
| Profile saved | `user:name` is `Meera`, `user:language` is `hindi` |
| Two books added | `books` has `godan` and `wings of fire` |
| Godan removed | `books` has only `wings of fire` |
| Deposit | Reply gives ₹270; no `temp:subtotal` in stored state |
| `Add The Guide.` | `books` is unchanged; the model may refuse directly or get an error from `add_book` |
| New `meera` session | Name and language present, `books` empty |
| `arjun` session | Discount present, no name or language |

## Task 7: Reply and state differ
The model may have replied without calling `remove_book`, or the tool returned an error that the model ignored. It can also happen if the tool is missing. Inspect the events for a tool call and its result, then read the session state. The instruction reduces this risk but cannot guarantee it.

## What to check, since model output varies
- The correct tools were called, in the correct order for the deposit.
- State matches the table above, whatever the wording of the reply.
- Replies follow the saved language and reply style.
- If the model calls both deposit tools together and gets an error, it should call `apply_discount` again.

## Acceptable alternatives
- One deposit tool doing both steps is simpler, but does not meet the temporary-state task; award partial marks.
- Different key names or return messages, with correct scopes.
- A separate profile tool for each field, so a member can give one at a time.
- Running through `adk web`, if state evidence is shown. `state_delta` still needs application code.

`InMemorySessionService` keeps `user:` and `app:` values only while the program runs. A database Session Service is needed to keep them after a restart.

## Common mistakes and feedback
| Mistake | Feedback |
|---|---|
| Name saved without `user:` | It disappears in a new session. |
| List saved with `user:` | An old reservation appears in new sessions. |
| Subtotal saved without `temp:` | A stale amount can be reused later. |
| Appending to the list without assigning it back | Assign the new list to the key so the change is stored. |
| Editing `session.state` in `run_agent.py` | Use `state_delta`, so the change is recorded in an event. |
| No removal tool | The model cannot change the list by saying so. |
| `{user:name}` without `?` | A new member has no name yet, so the run fails. |
