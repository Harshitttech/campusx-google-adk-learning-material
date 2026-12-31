# Video 2 Solution

## Task 1: Create the project
```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install google-adk==2.12.0
adk create lab_hint_bot
```
Choose a Gemini Flash model and the Google AI backend, then enter your key.

| File | Purpose |
|---|---|
| `__init__.py` | Makes the folder a Python package. |
| `.env` | Holds API keys, kept out of the code. |
| `agent.py` | Defines `root_agent`, the starting point of the agent system. |

## Task 2: Configure
```python
from google.adk.agents import Agent

root_agent = Agent(
    model="gemini-3.6-flash",
    name="lab_hint_bot",
    description="Gives step-by-step hints for beginner programming problems.",
    instruction=(
        "You help first-year students with programming problems. "
        "First ask what they have tried. Give only one hint at a time. "
        "Never write a complete solution, even if asked directly. "
        "Use the programming language the student mentions."
    ),
)
```
- **Description:** States the bot’s job, so it could be picked correctly in a multi-agent system.
- **One hint at a time:** Keeps the student doing the thinking.
- **No complete solutions:** Matches the department’s goal and covers direct requests.

The Python variable must remain `root_agent` so that ADK can find it. The `name` value can be changed.

## Task 3: Test in the web UI
Run `adk web` from the folder that contains `lab_hint_bot`.

- **Same session:** After “I am using C”, later hints should use C, because earlier messages are part of the conversation.
- **New session:** The bot should not know the language, because each session is a separate conversation.
- **Inspection:** Select the bot’s reply. Its author is the agent, while the student’s message is authored by the user. Token counts appear in the response metadata and timing appears in the trace. Values differ between runs.

## Task 4: Serve and choose a run method
```bash
adk api_server --port 8010
```
| Need | Method | Reason |
|---|---|---|
| Development | `adk web` | Shows sessions, events, traces and state. |
| Quick check | `adk run lab_hint_bot` | Fast and needs no browser. |
| College portal | `adk api_server` | Gives endpoints that a backend can call. |

## Task 5: Switch and tune
Run `pip install litellm`, then add the matching key to `.env`, for example `OPENAI_API_KEY=your-key`. Replace `agent.py` with:

```python
from google.adk.agents import Agent
from google.adk.models.lite_llm import LiteLlm
from google.genai import types

root_agent = Agent(
    model=LiteLlm(model="openai/gpt-4o"),
    name="lab_hint_bot",
    description="Gives step-by-step hints for beginner programming problems.",
    instruction=(
        "You help first-year students with programming problems. "
        "First ask what they have tried. Give only one hint at a time. "
        "Never write a complete solution, even if asked directly. "
        "Use the programming language the student mentions."
    ),
    generate_content_config=types.GenerateContentConfig(
        temperature=0.2,
        max_output_tokens=250,
    ),
)
```
Only the model line changes to switch provider. A low temperature gives more consistent hints, and the token limit keeps them short. A very low limit can cut a reply off.

**Comparison:** Judge both models on whether they give a single hint and refuse the full solution. Also note response time and errors. Either model may be recommended if the evidence supports it. Cost claims need a cited source.

## What to check, since output varies
- Each reply gives one hint and no complete solution, including when the student insists.
- The bot uses the language stated earlier in the same session and does not know it in a new one.
- Wording, token counts and timing differ between runs and models.

## Acceptable alternatives
- An Anthropic model, or a local one such as `LiteLlm(model="ollama_chat/<model-name>")` with Ollama running and the model downloaded.
- Another free port if 8010 is busy.
- Different instruction wording that meets all three behaviour rules.

## Common mistakes and feedback
| Mistake | Feedback |
|---|---|
| Vague instruction such as “Be helpful” | State the behaviour you expect, including what to refuse. |
| Renaming the `root_agent` variable | ADK looks for this variable. |
| Testing new-session memory in the old session | Create a new session first. |
| Port already in use | Choose another port with `--port`. |
| Missing provider key after switching | A Google key does not authenticate another provider. |
| Treating a 503 as a code fault | The service may be busy; retry before changing code. |