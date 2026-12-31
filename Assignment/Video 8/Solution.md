# Video 8 Solution: A Travel Desk That Remembers

## Setup
Run `pip install "google-adk==2.12.0"`. Put `GOOGLE_API_KEY=your-key` in `.env` beside `run_agent.py`. Then run:
```bash
python run_agent.py save
python run_agent.py recall
```
To use automatic retrieval, set `MEMORY_TOOL=preload` in `.env` or the terminal. Delete `trip_memory.db` (and any `-wal` or `-shm` files) before repeating from the start.

## Task 1: Where each fact belongs
| Fact | Choice | Reason |
|---|---|---|
| Account name | `user:` state | Known in advance and needed exactly |
| Dislikes overnight journeys | Memory | An unplanned remark that may help later |
| "Make it two" | Session history | Depends on the current conversation |

A travel app that always needs this preference could reasonably make it a `user:` state key.

## Tasks 2 to 4: Code

`trip_agent/__init__.py`
```python
from . import agent
```

`trip_agent/agent.py`
```python
import os

from google.adk.agents import Agent
from google.adk.agents.callback_context import CallbackContext
from google.adk.tools import load_memory, preload_memory

USE_PRELOAD = os.getenv("MEMORY_TOOL", "load") == "preload"


async def save_user_messages(callback_context: CallbackContext) -> None:
    """Save only what the user said in this invocation."""
    events = [
        event
        for event in callback_context.session.events
        if event.invocation_id == callback_context.invocation_id
        and event.author == "user"
    ]
    if events:
        await callback_context.add_events_to_memory(events=events)


instruction = (
    "You are a travel booking desk. Keep replies short. "
    "Use past conversations only when they help with the current request. "
    "If you have no saved information, say so and never invent a preference."
)
if not USE_PRELOAD:
    instruction += (
        " Before recommending a trip, or when the traveller mentions a usual "
        "choice or preference, call load_memory with a short keyword such as "
        "'seat' or 'hotel'."
    )

root_agent = Agent(
    name="trip_agent",
    model="gemini-3.6-flash",
    description="Helps travellers plan bookings.",
    instruction=instruction,
    tools=[preload_memory if USE_PRELOAD else load_memory],
    after_agent_callback=save_user_messages,
)
```

`run_agent.py`
```python
import asyncio
import sys

from dotenv import load_dotenv
from google.adk.memory import SqliteMemoryService
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService
from google.genai import types

load_dotenv()

from trip_agent.agent import root_agent  # noqa: E402

APP = "trip_desk"
sessions = InMemorySessionService()
memory = SqliteMemoryService("trip_memory.db")
runner = Runner(
    agent=root_agent,
    app_name=APP,
    session_service=sessions,
    memory_service=memory,
)


async def chat(user_id, messages):
    """Send the messages in one new session."""
    session = await sessions.create_session(app_name=APP, user_id=user_id)
    print(f"\n--- {user_id}: new session ---")
    for text in messages:
        print("User:", text)
        message = types.Content(role="user", parts=[types.Part(text=text)])
        async for event in runner.run_async(
            user_id=user_id, session_id=session.id, new_message=message
        ):
            for call in event.get_function_calls():
                print("  tool call:", call.name, call.args)
            if event.is_final_response() and event.content and event.content.parts:
                print("Desk:", "".join(p.text or "" for p in event.content.parts))


async def show_memory(user_id, query):
    result = await memory.search_memory(app_name=APP, user_id=user_id, query=query)
    found = [p.text for m in result.memories for p in m.content.parts if p.text]
    print(f"Search [{user_id}] '{query}':", found)


async def save():
    await chat("meera", ["I always want a window seat on trains."])
    await chat("meera", ["I avoid overnight journeys."])


async def recall():
    await chat("meera", ["Book my usual seat to Pune."])
    await chat("meera", ["Suggest how I should travel to Goa."])
    await chat("kabir", ["Book my usual seat to Pune."])
    for user_id, query in (
        ("meera", "seat"),
        ("meera", "chair"),
        ("kabir", "seat"),
    ):
        await show_memory(user_id, query)


if __name__ == "__main__":
    if len(sys.argv) != 2 or sys.argv[1] not in ("save", "recall"):
        sys.exit("Usage: python run_agent.py save|recall")
    asyncio.run(save() if sys.argv[1] == "save" else recall())
```

## How it works
- **Session history** serves the current chat. Each `chat` call creates a new session, so later recall comes from memory.
- **The callback** picks events with the current invocation ID and the author `user`, then adds them. It does not depend on a fixed number of events, and earlier turns are not sent again.
- **`load_memory`** is called when the model decides to, with a query it chooses.
- **`preload_memory`** searches automatically with the whole latest message.
- **SQLite** keeps memories in a file, so a second process can read them. Sessions here are still in memory.
- **Isolation** comes from searching by app name and user ID.

## Task 5: Expected results
| Test | Expected behaviour |
|---|---|
| Meera's usual seat | The window seat message is retrieved |
| Kabir's usual seat | Meera's messages never appear; the desk should ask for his choice |
| Search `seat` | Finds Meera's window seat message |
| Search `chair` | Finds nothing, although the meaning is similar |
| Stored content | User messages only |

The `recall` messages are saved too, so a search may also return "Book my usual seat to Pune." Repeated runs add more such entries.

## Task 6: Reflection
`preload_memory` searches even though the Goa message mentions no earlier visit. With keyword search, however, it may match on ordinary words such as "I" or "seat", or miss a relevant memory that shares no words. `load_memory` can choose a better keyword but may not be called. Either answer earns marks if the student explains this trade-off from their output.

Vertex AI Memory Bank addresses keyword-only matching with semantic search, and stores extracted facts instead of whole messages. It needs a Google Cloud project, billing and more configuration.

## What to check, since model output varies
- Tool calls and retrieved text, not the wording of replies.
- With `load`, whether the model called the tool and which query it used. A missed call is a valid observation.
- With `preload`, no tool call is printed even when memory was used.
- The reply does not invent a preference.

## Acceptable alternatives
- Saving the latest user message by another method that survives tool calls, such as tracking saved event IDs.
- `InMemoryMemoryService` shows recall within one process, but does not meet the restart requirement.
- Filtering out empty or trivial messages as well.

## Common mistakes and feedback
| Mistake | Feedback |
|---|---|
| Saving `events[-2:]` | Tool calls add events, so a turn may be longer. |
| Saving the whole session | It includes agent replies and processes old events again. |
| No `memory_service` on the Runner | The callback and memory tools need it. |
| Testing recall in the same session | That shows session history, not memory. |
| Recall under another user ID | Memories are separated by user. |
| Expecting `chair` to find `seat` | This service matches words, not meaning. |
| Committing the database | It contains what travellers said. |