# Final Assessment: Google ADK (Videos 1–8)

**Total marks: 70.** Part A: 16, Part B: 24, Part C: 30.

## Part A: Multiple choice (1 mark each, one correct answer)

**1. Which design gains most from a proposer and a critic?**
- A. Three independent files must be searched at once
- B. A legal summary must be revised until it passes a check
- C. A greeting must be translated into one language
- D. Four fixed stages must each run exactly once

**2. A single agent works well. A manager wants five agents “for quality”. What is the strongest objection?**
- A. An agent framework can run only one model call
- B. Specialist agents cannot be given their own tools
- C. Cost and coordination rise without a clear benefit
- D. Multiple agents must all share one context window

**3. After switching an agent from Gemini to another provider through LiteLLM, authentication fails. What is the likely cause?**
- A. The new provider’s API key is not configured
- B. The agent name must match the provider name
- C. LiteLLM works only in the terminal interface
- D. The session must be renamed after a model change

**4. A college portal must call your agent from its backend. Which way of running it fits?**
- A. The interactive terminal chat
- B. The project creation command
- C. The web UI trace view
- D. The ADK API server

**5. A model asks for `delete_record`. Where must a “only admins may delete” rule be enforced to be reliable?**
- A. In the description of the agent
- B. In the wording of the final reply
- C. In the code that performs the deletion
- D. In the order of the tools list

**6. A support agent needs a specialist’s answer and must then finish its own reply. What fits?**
- A. The specialist used as a tool
- B. A second root agent
- C. A longer system instruction
- D. A new session for the specialist

**7. A support agent uses one MCP server that can read, edit and delete records. It must read freely, edit only after approval and never delete. Which setup does this?**
- A. One toolset with all three tools, requiring confirmation for each of them
- B. One toolset with all three tools, and an instruction that forbids deleting
- C. Two toolsets with all the tools, one requiring confirmation and one not
- D. A read-only filtered toolset, plus an edit-only one that requires confirmation

**8. Which statement about MCP is correct?**
- A. It removes the need for any credentials
- B. A server exposes tools that a client can discover and call
- C. It works only with servers on your own machine
- D. It trains the model on the data of each service

**9. An optional age field is absent from a user’s message. What should the schema allow?**
- A. A null value
- B. The number zero
- C. The text “not given”
- D. A guessed average age

**10. A structured reply passes schema validation. What does this guarantee?**
- A. The extracted facts are true
- B. The user agrees with the record
- C. The reply has the required fields and types
- D. The record has been saved permanently

**11. One user question causes a tool call, a tool result and a reply. What do these share?**
- A. One event ID
- B. One invocation ID
- C. One timestamp
- D. One author

**12. Chats must survive a restart. Which change is required?**
- A. Give the Runner a longer app name
- B. Create the session before every message
- C. Keep the agent in a global variable
- D. Use a persistent Session Service

**13. An app uses a database Session Service. In one chat, tools save `temp:quote`, `quote` and `user:tier`. After a restart, the same user starts a new chat. Which of these can it read?**
- A. All three, since the database stores every key
- B. `quote` and `user:tier`, but not `temp:quote`
- C. `temp:quote` and `user:tier`, but not `quote`
- D. `user:tier`, but neither of the other two

**14. An app uses a database Session Service and an in-memory memory service. It stores `app:offer` in state and saves finished chats to memory. What is true after a restart?**
- A. Both the offer and the saved chats are still available
- B. The offer is still available, but the saved chats are not in memory
- C. The saved chats are in memory, but the offer is not available
- D. Neither the offer nor the saved chats are available to the app

**15. A user says “suggest a dinner”. Past food allergies must be checked even though the past is not mentioned. Which tool is safer?**
- A. `load_memory`, because it searches memory automatically on every message
- B. `output_key`, because it searches earlier chats
- C. `preload_memory`, because it searches automatically
- D. `temp:` state, because it lasts between sessions

**16. A tool saves `user:diet`, and each chat is saved to memory. The instruction includes `{user:diet?}`, but the agent has no memory tool. In a new chat, what reaches the model from the earlier one?**
- A. The diet value, but not remarks that were only spoken in that chat
- B. The diet value and every remark, because both were saved for the user
- C. Only the spoken remarks, because memory replaces user-scoped state
- D. Neither of them, because a new chat begins with no stored information

## Part B: Design and debugging (4 marks each)

**B1.** A research assistant must study three independent sources and combine the results. It currently uses one agent that runs out of context. Propose a multi-agent design, and state one benefit and one cost.

**B2.** An agent can issue refunds. Its only safety rule is the instruction “do not refund above ₹1,000”. Explain the weakness and give two changes.

**B3.** An agent connects to a filesystem MCP server with access to the home directory and all tools. It only needs to read reports. Give two restrictions and explain what each prevents.

**B4.** A booking schema has `seats: str` and `city: str`, where a user may name several cities and may omit the seat count. Correct the schema and justify the changes.

**B5.** A cart tool runs `tool_context.state.get("cart", []).append(item)` and returns success. After the first addition, the cart is missing from state. Explain why and fix it. The agent also says “removed” when a user drops an item, but has no removal tool. What is wrong?

**B6.** A developer saves `session.events[-2:]` to memory after each turn. Turns may call tools. Give two problems and a better approach.

## Part C: Coding (30 marks)

Build a campus studio equipment desk agent and a `main.py` that runs it with your own Runner.

**Requirements**
1. Tools `reserve_item(item)` and `cancel_reservation(item)`. Valid items: tripod, mic, projector. **(8)**
2. Reservations belong to one chat. The limit of 2 is shared by all users and set only when the first session is created. Reject duplicates, unknown items, over-limit requests and cancelling an item not reserved. **(8)**
3. Save each finished turn’s session to memory with an agent callback, and let the agent search memory. **(8)**
4. In `main.py`, demonstrate a reservation, a cancellation and all four rejections. Then show that a new chat by the same user can recall an equipment preference, its reservations start empty, another user cannot recall the preference, and both new chats see the limit. **(6)**

**Constraints:** Python 3.11 or later, `google-adk==2.12.0`, in-memory session and memory services, `gemini-3.6-flash`. Rules must be enforced in Python.

**Submission:** Submit `answers.md` (Parts A and B), `studio_agent/agent.py`, `studio_agent/__init__.py`, `main.py` and the printed output (Part C). Push them to a GitHub repository and share the link. Do not submit `.env`.