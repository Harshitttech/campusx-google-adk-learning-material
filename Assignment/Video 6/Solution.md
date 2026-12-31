# Video 6 Solution

## Setup
Run `pip install "google-adk[db]==2.12.0"`. Put `GOOGLE_API_KEY=your-key` in `.env` beside `app.py`, then run `python app.py`.

`shop_agent/__init__.py`

```python
from . import agent
```

`shop_agent/agent.py`

```python
from google.adk.agents import Agent

PRICES = {"puncture": 80, "brake": 150, "full service": 500}


def get_service_price(service: str) -> dict:
    """Get the price of a repair service.

    Args:
        service: One of puncture, brake or full service.
    """
    price = PRICES.get(service.lower().strip())
    if price is None:
        return {"status": "error", "available": list(PRICES)}
    return {"status": "success", "price_inr": price}


root_agent = Agent(
    name="shop_agent",
    model="gemini-3.6-flash",
    description="Answers questions for a bicycle repair shop.",
    instruction="Use get_service_price for prices. Never guess a price.",
    tools=[get_service_price],
)
```

`app.py`

```python
import asyncio

from dotenv import load_dotenv
from google.adk.runners import Runner
from google.adk.sessions import DatabaseSessionService
from google.genai import types

from shop_agent.agent import root_agent

load_dotenv()
APP = "repair_shop"
service = DatabaseSessionService(db_url="sqlite+aiosqlite:///chats.db")
runner = Runner(agent=root_agent, app_name=APP, session_service=service)


async def ask(user_id, session_id, text):
    message = types.Content(role="user", parts=[types.Part(text=text)])
    async for event in runner.run_async(
            user_id=user_id, session_id=session_id, new_message=message):
        if event.get_function_calls():
            kind = "tool call"
        elif event.get_function_responses():
            kind = "tool result"
        else:
            kind = "text"
        print(f"  [{event.author} | {event.invocation_id} | {kind}]")
        if event.is_final_response() and event.content and event.content.parts:
            print("Shop:", "".join(p.text or "" for p in event.content.parts))


async def main():
    user = input("User ID: ").strip()
    current = None
    print("Commands: /new /list /open ID /delete ID /quit")
    while True:
        line = input("> ").strip()
        command, _, arg = line.partition(" ")
        key = {"app_name": APP, "user_id": user}
        if command == "/quit":
            break
        elif command == "/new":
            current = (await service.create_session(**key)).id
            print("Started", current)
        elif command == "/list":
            for s in (await service.list_sessions(**key)).sessions:
                print(s.id)
        elif command == "/open":
            found = await service.get_session(**key, session_id=arg)
            if found:
                current = found.id
                print(f"Opened with {len(found.events)} events")
            else:
                print("Chat not found")
        elif command == "/delete":
            if await service.get_session(**key, session_id=arg):
                await service.delete_session(**key, session_id=arg)
                current = None if current == arg else current
                print("Deleted")
            else:
                print("Chat not found")
        elif not current:
            print("Use /new or /open first")
        elif line:
            await ask(user, current, line)


if __name__ == "__main__":
    asyncio.run(main())
```

## Why it works
- The agent decides how to respond. The Session Service stores history. The Runner loads the session, runs tools and records events.
- One question can produce several events that share an invocation ID.
- The Runner records the user’s message as an event too, but does not return it in the loop, so it is not printed.
- `run_async` is the asynchronous form of `runner.run`, which suits an app that already awaits the Session Service.
- Looking up with both user ID and session ID means `ravi` cannot open `asha`’s chat by knowing its ID.
- The user ID typed here is only for practice. A real app must take it from a login.

## Test results and written answer
| Test | Expected |
|---|---|
| Recall in the same chat | The agent knows the earlier detail |
| New chat | It does not |
| `ravi` opens `asha`’s ID | “Chat not found” |
| Restart, then `/open` | Events are still there |

**Model answer:** An in-memory service loses chats on restart, so SQLite is used. A session is one stored chat, an invocation is one turn from the user’s message to the final answer, and an event is one record inside that turn.

## What to check, since output varies
- The price question calls `get_service_price` with a valid service and states the same price the tool returned.
- Wording, IDs and the number of events may differ between runs. The model may add text before a tool call.
- If the model answers a price without a tool call, that is a failure even when the number looks right.
- Recall must work within one chat and fail in a new chat.

## Acceptable alternatives
- `runner.run` with an ordinary `for` loop.
- PostgreSQL or MySQL with a suitable driver, or a Vertex AI Session Service.
- A menu in place of typed commands.

## Common mistakes and feedback
| Mistake | Feedback |
|---|---|
| Forgetting `await` on session methods | They are asynchronous. |
| Creating a new session for every message | History is lost; reuse the session ID. |
| Using `InMemorySessionService` | It cannot pass the restart test. |
| Printing every event as the answer | Show only the final response to the customer. |
| Different app names in the service calls and Runner | The Runner will not find the session. |