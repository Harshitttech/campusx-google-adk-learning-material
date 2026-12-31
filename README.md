# Google ADK Learning Materials

Assignments and a final assessment for eight CampusX videos on Google’s Agent Development Kit (ADK).

**Author:** Harshit Kumar

## Contents

| Folder | Topic |
|---|---|
| `Assignment/Video 1` | Introduction to Google ADK |
| `Assignment/Video 2` | First agent: setup, LiteLLM model swapping and Web UI |
| `Assignment/Video 3` | Tools: function calling, built-in tools and agents as tools |
| `Assignment/Video 4` | ADK with MCP |
| `Assignment/Video 5` | Structured output with Pydantic |
| `Assignment/Video 6` | Sessions, Runners and event-driven architecture |
| `Assignment/Video 7` | State and state scopes |
| `Assignment/Video 8` | Short-term and long-term memory |
| `Assessment` | Final assessment covering all eight videos |

Each video folder has an assignment file for students and a solution file with working code or answers, explanations and common mistakes. The `Assessment` folder keeps questions and solutions in separate files.

The quizzes are submitted separately as Google Docs in the shared Drive folder.

## Setup

You need Python 3.11 or later and a Gemini API key.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install "google-adk[mcp]==2.12.0"
```

Each solution file explains which files to create and how to run them. Some assignments may need extra packages, which are listed in that assignment.

Store your key in a `.env` file in the location given by each solution file:

```
GOOGLE_API_KEY=your-key
```

Never commit `.env` files or API keys.

## Notes on model and output

- **Model version:** Solutions use `gemini-3.6-flash` instead of `gemini-3.5-flash` (shown in the videos) because Gemini 3.5 Flash is deprecated.
- **Variable output:** Model responses can differ between runs. Check tool calls, arguments, and saved data instead of exact wording.
