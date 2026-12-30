# Video 1 Solution

## Overview

This solution presents one well-reasoned approach to the case study. Alternative answers are acceptable if they are technically correct, justified using concepts from Video 1, and supported with clear reasoning.

## Task 1: Level of system
| Job | Choice | Reason |
|---|---|---|
| A | Plain LLM call | Text goes in and text comes out; no action is needed. |
| B | Single agent | It must use tools, observe results and decide the next step, within one narrow task. |
| C | Multi-agent system | The three sources are independent, so specialists can work in parallel with their own context. |

## Task 2: Agent for Job B
- **Goal:** Resolve the missing-item complaint according to company rules.
- **LLM (brain):** Decides the next step from the goal and what has been observed.
- **Tools (hands):** Get order, get packing record, check credit rules, add store credit.
- **Memory:** Order ID, missing item, records already checked, and whether credit was given.

**Sample loop:** The agent fetches the order and sees that the item was billed. It then fetches the packing record. If the record shows the item was not packed, it checks the rules and adds credit if allowed, then confirms the result.

**Failure:** Retry the lookup a limited number of times. If it still fails, stop, give no credit and pass the case to a person as a fallback.

**Stop:** When the complaint is resolved, the rules refuse credit, or the agent cannot get the information it needs.

## Task 3: Patterns
- **(a) Orchestrator-worker.** A lead agent assigns each source to a worker and combines the findings. A parallel multi-agent system with result merging is also correct, since the three parts are known in advance.
- **(b) Proposer-critic.** Feedback goes back to the writer until the checker accepts. In practice, also set a maximum number of rounds to control cost.
- **(c) Sequential pipeline.** Each stage needs the output of the one before it.

## Task 4: The intern’s design
Any three:

- **Cost:** More model calls and tokens for a simple rewrite.
- **Coordination:** Agents may repeat work, miscommunicate or lose details.
- **Debugging:** It is harder to find which agent caused a fault.
- **Lack of focus:** Rewriting does not need a credit tool, and unnecessary access invites wrong actions.

**Better design:** One LLM call with no tools. Store credit belongs only to the Job B agent.

## Task 5: Framework
Google ADK is a suitable choice. Any three reasons: the company is already on Google Cloud; ADK supports Java; it is model-flexible, which helps if the provider changes; it is designed for multi-agent work such as Job C; its web UI, traces and evaluation help with testing.

**Limitations:** It is opinionated about project and agent structure, and it is best optimised for Google’s models and cloud, which may increase dependence on them.

**Partner and deployment:** A2A lets an ADK agent communicate with the partner’s LangGraph agent, so it need not be rebuilt. Agent Engine can deploy the system and is not limited to ADK agents.

## Acceptable alternatives
- **Job B as fixed program code:** If the steps never vary, ordinary code with no agent is reasonable when the student explains that autonomy is not needed.
- **LangGraph instead of ADK:** Acceptable if the student values low-level control and maturity, and addresses Java support and the Google Cloud setup.
- **Vanilla Python for Job B:** Reasonable for a simple agent, if the student notes that retries, fallbacks and provider changes become their own work.

## What to check, since answers vary
Look for a link between each choice and a fact in the scenario, a clear stopping condition and at least one honest trade-off.

## Common mistakes and feedback
| Mistake | Feedback |
|---|---|
| Choosing multi-agent for every job | Use it only when the benefit outweighs cost and complexity. |
| Calling Job A an agent because it uses an LLM | An agent acts in a loop towards a goal. |
| Loop with no observation step | Show how a result changes the next decision. |
| Confusing A2A with Agent Engine | A2A is for communication; Agent Engine is for deployment and runtime. |
| Saying ADK works only with Gemini | It is optimised for Gemini but supports other providers. |