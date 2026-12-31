# Video 1 Assignment: Designing AI Support for a Grocery Delivery Company

**Total marks: 30**

## Overview

This assignment evaluates your understanding of the fundamental concepts introduced in Google Agent Development Kit (ADK). Rather than implementing code, you will analyze realistic scenarios and make design decisions about when to use LLMs, agents, multi-agent systems, and Google ADK.

## Learning Outcomes

After completing this assignment, you should be able to:

- Distinguish between a plain LLM workflow and an autonomous agent.
- Explain the agent loop.
- Select suitable multi-agent collaboration patterns.
- Evaluate when Google ADK is an appropriate framework.
- Justify architectural decisions using real-world scenarios.

## Scenario
FreshCart delivers groceries. It wants AI help with three jobs:

- **Job A:** Rewrite a support executive’s draft apology so that it sounds polite.
- **Job B:** A customer reports a missing item. The system must check the order and the packing record, then give store credit if company rules allow it.
- **Job C:** Every week, find out why deliveries were late. Rider logs, warehouse records and customer complaints can each be studied independently. The findings must be combined into one report.

The company runs on Google Cloud. Its developers know Java. A delivery partner already has an agent built with LangGraph. Management may change the model provider later to reduce cost.

## Tasks
1. **(6 marks)** For each job, choose a plain LLM call, a single agent or a multi-agent system. Give one reason for each.
2. **(7 marks)** Design the agent for Job B. State its goal, the role of the LLM, its tools, what it must remember and one full loop of action, observation and next decision. Include what happens when the packing record cannot be loaded, and when the agent should stop.
3. **(6 marks)** Name the most suitable pattern for each case and explain why:
   - (a) Job C
   - (b) A reply is written, checked against company rules, and revised until the checker accepts it
   - (c) A complaint is translated, then summarised, then filed, in that fixed order
4. **(5 marks)** An intern proposes eight agents for Job A, all able to issue store credit. Identify three problems and propose a better design.
5. **(6 marks)** Should FreshCart use Google ADK? Give three reasons linked to the scenario, two limitations, and explain how your system could work with the partner’s agent and be deployed.

## Constraints
- No code is required. Write 600–900 words.
- Use only ideas taught in Video 1.
- Tie every answer to the scenario. Definitions alone earn no marks.
- You may add one simple diagram for Task 2 or 3.

## Expected outcome
A design report in which each choice has a reason and at least one trade-off is recognised. More than one answer can earn full marks if it is well justified.

## Submission Instructions
Submit one file named `video1_<your_name>.md` or `.pdf`, with headings Task 1 to Task 5. Push this file to a GitHub repository and share the link.