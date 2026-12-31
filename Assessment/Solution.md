# Final Assessment: Solutions

## Part A
| Q | Answer | Explanation |
|---|---|---|
| 1 | B | A critic gives feedback until the draft is accepted. |
| 2 | C | Extra agents add model calls and hand-off errors, so they need a reason. |
| 3 | A | Each provider needs its own key. |
| 4 | D | The API server exposes endpoints for other programs. |
| 5 | C | Code runs every time; instructions can be missed. |
| 6 | A | An agent used as a tool returns control to the caller. |
| 7 | D | Filtering removes the delete tool. Two toolsets allow confirmation for editing but not for reading. |
| 8 | B | Discovery and calling of server tools is the core of MCP. |
| 9 | A | Null means the value was not provided. |
| 10 | C | Validation checks shape and limits, not truth. |
| 11 | B | An invocation is one turn and groups its events. |
| 12 | D | Only persistent storage survives a restart. |
| 13 | D | `temp:` values are not stored, and `quote` belongs to the old session. `user:` values follow the user and the database keeps them. |
| 14 | B | Each service stores its own data. The database keeps the state, while the in-memory service loses its memories. |
| 15 | C | It does not depend on the model choosing to search. Search quality still depends on the memory service. |
| 16 | A | State referenced in the instruction is supplied directly. Memory reaches the model only if it is retrieved. |

## Part B
Give full marks for equivalent reasoning.

**B1.** An orchestrator assigns one source to each worker and combines their summaries. Parallel workers with a merging step are also valid. Benefit: separate context or speed. Cost: more tokens and harder debugging.

**B2.** A model may ignore or be talked out of an instruction. Check the amount inside the refund tool, and require confirmation or human approval. Logging helps review but does not prevent the refund.

**B3.** Limit the server to the reports folder, which protects other files. Filter to read and list tools, which prevents changes. Read-only file permissions are also valid.

**B4.** Use `seats: int | None` with a positive range and `cities: list[str]`. A number can be checked and compared, null avoids invented counts and a list keeps cities separate.

**B5.** `append` changes a temporary or in-place object without assigning the key, so no state change is recorded. Use `cart = list(tool_context.state.get("cart", []))`, append, then assign `tool_context.state["cart"] = cart`. Without a removal tool the reply is false; add the tool and report only its result.

**B6.** The last two events may cut off a tool turn, and a short turn such as “two of those” lacks context. Track which events are already saved, and include a few earlier turns when facts are extracted. Note that not every memory service supports `add_events_to_memory`.

**Marking:** 2 marks for identifying the problem and 2 for the remedy and reason.

## Part C
Use Python 3.11 or later. Install with `pip install google-adk==2.12.0`, put `GOOGLE_API_KEY=your-key` in `.env` beside `main.py`, and run `python main.py`.

`studio_agent/__init__.py`

```python
from . import agent
```

`studio_agent/agent.py`

```python
from google.adk.agents import Agent
from google.adk.agents.callback_context import CallbackContext
from google.adk.tools import ToolContext, load_memory

ITEMS = {"tripod", "mic", "projector"}


def _error(message: str) -> dict:
    return {"status": "error", "message": message}


def reserve_item(item: str, tool_context: ToolContext) -> dict:
    """Reserve studio equipment: tripod, mic or projector."""
    name = item.strip().lower()
    held = list(tool_context.state.get("items", []))
    if name not in ITEMS:
        return _error("Unknown item")
    if name in held:
        return _error("Already reserved")
    if len(held) >= tool_context.state.get("app:limit", 0):
        return _error("Limit reached")
    tool_context.state["items"] = held + [name]
    return {"status": "success", "items": held + [name]}


def cancel_reservation(item: str, tool_context: ToolContext) -> dict:
    """Cancel a reservation made in this chat."""
    name = item.strip().lower()
    held = list(tool_context.state.get("items", []))
    if name not in held:
        return _error("Not reserved")
    held.remove(name)
    tool_context.state["items"] = held
    return {"status": "success", "items": held}


async def save_memory(callback_context: CallbackContext):
    await callback_context.add_session_to_memory()


root_agent = Agent(
    name="studio_agent",
    model="gemini-3.6-flash",
    instruction="""
You run a campus studio equipment desk. Reserved in this chat: {items?}
For every reserve or cancel request, call the tool, even if you expect it to
fail. Report success only if the tool succeeds.
When asked about the user's preferences or earlier visits, call load_memory with a
short keyword such as "prefer".
""",
    tools=[reserve_item, cancel_reservation, load_memory],
    after_agent_callback=save_memory,
)
```

`main.py`

```python
import asyncio
from types import SimpleNamespace

from dotenv import load_dotenv
from google.adk.memory import InMemoryMemoryService
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService
from google.genai import types

from studio_agent.agent import (
    cancel_reservation, reserve_item, root_agent)

load_dotenv()
APP = "studio"
sessions = InMemorySessionService()
runner = Runner(agent=root_agent, app_name=APP, session_service=sessions,
                memory_service=InMemoryMemoryService())


def check_rules():
    """Test the rules directly, without depending on the model."""
    ctx = SimpleNamespace(state={"app:limit": 2})
    cases = [
        (reserve_item, "camera", "error"),
        (reserve_item, "tripod", "success"),
        (reserve_item, "tripod", "error"),
        (reserve_item, "mic", "success"),
        (reserve_item, "projector", "error"),
        (cancel_reservation, "projector", "error"),
        (cancel_reservation, "mic", "success"),
    ]
    for tool, item, expected in cases:
        result = tool(item, ctx)
        print(tool.__name__, item, result)
        assert result["status"] == expected
    assert ctx.state["items"] == ["tripod"]


async def chat(user_id, texts, state=None):
    session = await sessions.create_session(
        app_name=APP, user_id=user_id, state=state)
    for text in texts:
        print(f"{user_id}: {text}")
        message = types.Content(role="user", parts=[types.Part(text=text)])
        async for event in runner.run_async(
                user_id=user_id, session_id=session.id, new_message=message):
            for response in event.get_function_responses():
                if response.name != "load_memory":
                    print("Tool:", response.response)
            if event.is_final_response() and event.content:
                print("Desk:", "".join(
                    p.text or "" for p in event.content.parts or []))
    saved = await sessions.get_session(
        app_name=APP, user_id=user_id, session_id=session.id)
    print("State:", saved.state)


async def main():
    check_rules()
    await chat("isha", [
        "I prefer wireless mics.",
        "Reserve a tripod.",
        "Reserve a mic.",
        "Cancel the mic.",
    ], state={"app:limit": 2})
    await chat("isha", ["What equipment do I prefer?"])
    await chat("kabir", ["What equipment do I prefer?"])


if __name__ == "__main__":
    asyncio.run(main())
```

### How it works
Reservations use an unprefixed key, so they stay in one chat. `app:limit` is set only in the first session, yet later sessions of both users see it because `app:` state is shared. `check_rules` passes a stand-in context to the tools, so every rule is tested the same way on each run. The callback saves the session after each turn, and memory search is kept separate for each user.

### Acceptable alternatives
`preload_memory`, which suits semantic search better than this keyword-based service; saving with `add_events_to_memory` where the service supports it; or a database Session Service as an extra.

### What to check, since output varies
The second chat searches memory and mentions wireless mics. Both later states show `app:limit` and no items. The other user learns nothing about the preference. In the first chat, only the tripod remains. Wording and the chosen search word may differ; in-memory search needs a matching word.

### Common mistakes and feedback
| Mistake | Feedback |
|---|---|
| No memory service on the Runner | Saving and searching both need it. |
| `user:items` | Reservations would follow the user into new chats. |
| Changing the list in place | Assign the new list to state. |
| Limit only in the instruction | Enforce it in the tool. |
| Setting `app:limit` in every session | It hides whether sharing works. |
| Expecting memory after a restart | In-memory data is lost. |

### Marking
Tools 8, state and rules 8, memory 8, demonstration 6.