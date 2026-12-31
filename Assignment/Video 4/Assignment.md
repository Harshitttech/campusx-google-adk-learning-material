# Video 4 Assignment: A Weekly Digest Agent for an Open-Source Club

**Total marks: 30**

## Scenario
A college open-source club keeps meeting notes as files on a laptop and tracks work in a GitHub repository. Every week the secretary reads both and writes a digest. You will build an ADK agent that does this using MCP servers. It may read the notes and GitHub, but it may create files only in the digest folder.

## Objectives
Connect one agent to a local and a remote MCP server, and give it only the access it needs.

## Learning outcomes
You will be able to:
- explain how MCP reduces integration work
- connect MCP servers over STDIO and Streamable HTTP
- limit an agent with folder restrictions, tool filters and confirmation
- handle tokens safely and test what the agent is not allowed to do

## Inputs
- Two short meeting notes that you write, saved in `digest_agent/club_files/notes/`
- A test GitHub repository of your own with at least two open issues and one open pull request
- GitHub MCP server URL: `https://api.githubcopilot.com/mcp/`
- Filesystem MCP server: `@modelcontextprotocol/server-filesystem@2.4.0`

## Tasks
1. **Plan (5 marks):** The college has 4 agents that each need 5 external services. How many integrations does the traditional approach need? Explain what MCP changes and what it does not remove. Identify the host, clients and servers in your design.
2. **Local connection (7 marks):** Connect the filesystem server so the agent can list and read notes, and can write only inside `club_files/digests/`. Writing must need confirmation; reading must not.
3. **Remote connection (6 marks):** Connect the GitHub server with a token from `.env`. Expose only the tools needed to list issues and pull requests. State the token permissions, repository access and expiry you chose, and why.
4. **Agent (4 marks):** Write an instruction that produces a digest with the headings Decisions, Open Issues and Open Pull Requests. The agent must not invent information when a source fails.
5. **Test (5 marks):** Show evidence for (a) a successful digest, (b) a rejected write confirmation, (c) a request to read a file outside the notes folder and (d) an invalid GitHub token.
6. **Reflect (3 marks):** A teammate wants every tool from both servers exposed "in case we need it". Respond with two reasons.

## Constraints
- Use `google-adk[mcp]==2.12.0`, Python 3.11 or later, and Node.js 24 or later with npm.
- Do not write your own function tools or MCP server, and do not add a shell server.
- No token in code, screenshots or Git.
- In ADK 2.12.0 the class is `McpToolset` (`MCPToolset` is the older name).

## Expected outcome
A saved digest that matches the notes and the repository, created only after approval. Attempts outside the allowed access fail safely. Wording may differ between runs.

## Submission
Submit a folder `video4_<your_name>` containing `digest_agent/agent.py`, `digest_agent/__init__.py`, `report.md` (Tasks 1, 3 and 6, plus test evidence), your two notes and the saved digest. Do not submit `.env`. Push these files to a GitHub repository and share the link.