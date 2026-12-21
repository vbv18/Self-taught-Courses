# The Agentic AI Engineer Playbook

## Overview

This book takes you from your first LLM call to production agents and current research. It is for developers who know basic Python and are new to agents. Each chapter covers what a technique is, when to use it, how to build it and how it fails.

## Learning path

Read the chapters in order. No chapter needs an idea that is taught later.

### Part 1: Foundations

| # | Chapter | Level | Summary |
|---|---|---|---|
| 00 | [How LLMs Work: Tokens, Next-Token Prediction and Chat Templates](00-how-llms-work.md) | Beginner | What an LLM is, how it writes text token by token, how a chat is stored, and how to get output your code can use. |
| 01 | [Workflows vs. Agents: The Basics of Agentic Systems](01-workflows-vs-agents.md) | Beginner | What agents and workflows are, how much freedom to give the model, and how to choose. |

### Part 2: Core building blocks

| # | Chapter | Level | Summary |
|---|---|---|---|
| 02 | [Agent Architecture: The Parts of an Agent](02-agent-architecture.md) | Beginner | The parts of an agent: model, instructions, planning, memory, tools and limits. |
| 03 | [The Agent Loop: Think, Act, Observe](03-agent-loop.md) | Beginner → Intermediate | The loop that makes an agent: think, act, observe, repeat. |
| 04 | [Agent Tool Use: Kinds of Tools, Key Systems and Tool Selection](04-agent-tool-use.md) | Beginner → Intermediate | Kinds of tools, how function calling works, and how to pick a small toolset. |
| 05 | [Build Your First Agent: The Thought → Action → Observation Loop in Code](05-build-your-first-agent.md) | Intermediate | Two labs: an agent in plain Python, then one with `smolagents`. |
| 06 | [Writing Effective Tools for Agents](06-writing-effective-tools.md) | Intermediate | How to name, describe and test tools so a model uses them correctly. |
| 07 | [Agent Memory](07-agent-memory.md) | Intermediate | Short-term and long-term memory, embeddings and vector search. |

### Part 3: Design patterns

| # | Chapter | Level | Summary |
|---|---|---|---|
| 08 | [The Five Core Workflow Patterns](08-workflow-patterns.md) | Intermediate | Chaining, routing, parallel calls, orchestrator-workers and evaluator-optimizer. |
| 09 | [Planning: Break Work Into Steps](09-planning.md) | Intermediate | How to split a goal into steps, compare plans and check them before you run them. |
| 10 | [Reflection: Learn From Your Own Mistakes](10-reflection.md) | Intermediate | How an agent learns from failed attempts, and what that costs. |
| 11 | [LangChain vs. LangGraph: Why a Graph Framework for Agents](11-langchain-vs-langgraph.md) | Intermediate | Why graphs help with branches, loops, pauses and crashes. |
| 12 | [Control Flow in LangGraph: Sequential, Parallel, Conditional and Iterative Graphs](12-langgraph-control-flow.md) | Intermediate | The main patterns as LangGraph code, up to a chatbot that uses tools. |
| 13 | [Persistence in LangGraph: Memory, Human Approval and Time Travel](13-langgraph-persistence-and-human-approval.md) | Intermediate | Saved state: memory, human approval, time travel, the store and streaming. |
| 14 | [LangGraph State in Depth: Schemas, Messages, Subgraphs and Map-Reduce](14-langgraph-state-and-messages.md) | Intermediate | State schemas, reducers, long chats, subgraphs and `Send`. |
| 15 | [Self-Correcting RAG: Check the Documents Before You Answer](15-self-correcting-rag.md) | Intermediate | Grade the documents you find, search again when they are poor, and let an agent run the search. |
| 16 | [Project: An Agent With Long-Term Memory](16-long-term-memory-agent.md) | Advanced | A to-do assistant that decides what to remember, and when. |
| 17 | [Project: A Chat App With Streaming and Saved Conversations](17-chatbot-app-with-streaming-and-sqlite.md) | Intermediate | A web chat that streams its answers and keeps every conversation. |

### Part 4: Multi-agent systems

| # | Chapter | Level | Summary |
|---|---|---|---|
| 18 | [Multi-Agent Systems: Coordinators, Handoffs and Teams](18-multi-agent-systems.md) | Advanced | Managers, handoffs, and how much agents should share. |
| 19 | [smolagents and LlamaIndex: Two More Agent Frameworks](19-smolagents-and-llamaindex.md) | Intermediate | The same agent ideas in two other frameworks, including a manager with a helper agent. |

### Part 5: Production

| # | Chapter | Level | Summary |
|---|---|---|---|
| 20 | [Agent Failure Modes and Evaluation](20-agent-failure-modes-and-evaluation.md) | Advanced | How agents fail, and how to measure it before and after launch. |
| 21 | [Guardrails and Human Oversight](21-guardrails-and-human-oversight.md) | Advanced | Layered safety checks, risk ratings, human approval and per-user access. |
| 22 | [Build a Customer Support Agent: From One Loop to Specialist Workflows](22-customer-support-agent.md) | Advanced | A support bot that grows from one loop to specialist workflows. |
| 23 | [Designing Agentic Loops](23-designing-agentic-loops.md) | Advanced | How to set up goals, tools and a safe place for a coding agent. |

### Part 6: Expert topics

| # | Chapter | Level | Summary |
|---|---|---|---|
| 24 | [Agent Case Studies and Open Challenges](24-agent-case-studies-and-challenges.md) | Expert | What real agent systems teach, and which problems are still open. |
| 25 | [Training Models for Agents](25-training-models-for-agents.md) | Expert | How to train tool use and self-improvement into the model. |

## Concept index

| Term | Explained in |
|---|---|
| Ablation study (which tools matter) | [04: Tool selection: choosing the tool inventory](04-agent-tool-use.md#tool-selection-choosing-the-tool-inventory) |
| ACI (agent-computer interface) | [06: ACI vs. HCI](06-writing-effective-tools.md#aci-vs-hci) |
| Active RAG | [15: 1. Active RAG](15-self-correcting-rag.md#1-active-rag) |
| Agent Development Lifecycle (ADLC) | [20: The Agent Development Lifecycle (ADLC)](20-agent-failure-modes-and-evaluation.md#the-agent-development-lifecycle-adlc) |
| Agent loop | [03: "Tools in a loop": the code is simple](03-agent-loop.md#tools-in-a-loop-the-code-is-simple) |
| Agent, agentic system | [01: 2. Agentic system: the umbrella term](01-workflows-vs-agents.md#2-agentic-system-the-umbrella-term) |
| Agent, components of | [02: The big picture: the LLM is the brain](02-agent-architecture.md#the-big-picture-the-llm-is-the-brain) |
| Agent, when to build one | [01: Decide what to build](01-workflows-vs-agents.md#decide-what-to-build) |
| Agentic loop design (coding agents) | [23: 1. Agents as brute-force problem solvers](23-designing-agentic-loops.md#1-agents-as-brute-force-problem-solvers) |
| Agentic RAG | [15: 4. Agentic RAG](15-self-correcting-rag.md#4-agentic-rag) |
| `AGENTS.md` | [23: 4. Pick the right tools](23-designing-agentic-loops.md#4-pick-the-right-tools) |
| Algorithm Distillation, in-context RL | [25: 3. Algorithm Distillation (AD): learning to learn across episodes](25-training-models-for-agents.md#3-algorithm-distillation-ad-learning-to-learn-across-episodes) |
| ANN: LSH, ANNOY, HNSW, FAISS, ScaNN | [07: 5. Making it fast: Approximate Nearest Neighbor (ANN)](07-agent-memory.md#5-making-it-fast-approximate-nearest-neighbor-ann) |
| API-Bank | [04: API-Bank: measuring how well LLMs use tools](04-agent-tool-use.md#api-bank-measuring-how-well-llms-use-tools) |
| Assistants (LangGraph Server) | [16: Step 5. One graph, several assistants](16-long-term-memory-agent.md#step-5-one-graph-several-assistants) |
| Attention, Transformer, encoder, decoder | [00: 2. The Transformer and attention](00-how-llms-work.md#2-the-transformer-and-attention) |
| Augmented LLM | [01: 6. The building block: the augmented LLM](01-workflows-vs-agents.md#6-the-building-block-the-augmented-llm) |
| Authentication, authorization | [21: 7. Give each user access only to their own data](21-guardrails-and-human-oversight.md#7-give-each-user-access-only-to-their-own-data) |
| AutoGPT | [24: AutoGPT](24-agent-case-studies-and-challenges.md#autogpt) |
| Autonomy levels | [01: 5. Autonomy is a spectrum, not a yes/no](01-workflows-vs-agents.md#5-autonomy-is-a-spectrum-not-a-yesno) |
| Autonomy, six traits of an agentic system | [01: 4. Six traits of an agentic system: a checklist](01-workflows-vs-agents.md#4-six-traits-of-an-agentic-system-a-checklist) |
| BM25 (word search) | [19: A3. Two ways to define a tool](19-smolagents-and-llamaindex.md#a3-two-ways-to-define-a-tool) |
| Boiko et al., agent misuse | [24: Boiko et al. (2023): an autonomous science agent](24-agent-case-studies-and-challenges.md#boiko-et-al-2023-an-autonomous-science-agent) |
| Chain of Hindsight | [25: 2. Chain of Hindsight (CoH): learning from a ranked history](25-training-models-for-agents.md#2-chain-of-hindsight-coh-learning-from-a-ranked-history) |
| Chain of Thought (CoT) | [09: Chain of Thought (CoT)](09-planning.md#chain-of-thought-cot) |
| Chat templates | [00: 9. Chat templates: turning messages into a prompt](00-how-llms-work.md#9-chat-templates-turning-messages-into-a-prompt) |
| ChatGPT plugins, function calling | [04: ChatGPT plugins and function calling: tool use in products](04-agent-tool-use.md#chatgpt-plugins-and-function-calling-tool-use-in-products) |
| Checkpointer, checkpoint, thread | [13: 1. Checkpointer and threads: memory for one conversation](13-langgraph-persistence-and-human-approval.md#1-checkpointer-and-threads-memory-for-one-conversation) |
| ChemCrow | [24: ChemCrow](24-agent-case-studies-and-challenges.md#chemcrow) |
| Code agents, JSON agents | [05: Actions: how an agent acts](05-build-your-first-agent.md#actions-how-an-agent-acts) |
| Coding agent, how it works | [03: Example: a coding agent](03-agent-loop.md#example-a-coding-agent) |
| Collaboration, supervisor, hierarchical teams | [18: 4. What do agents share?](18-multi-agent-systems.md#4-what-do-agents-share) |
| `CompleteOrEscalate`, dialog stack | [22: Version 4: specialist workflows](22-customer-support-agent.md#version-4-specialist-workflows) |
| Compound errors | [03: What an autonomous agent is](03-agent-loop.md#what-an-autonomous-agent-is) |
| Conditional edge, router function | [12: Example 3. Conditional: choose one path](12-langgraph-control-flow.md#example-3-conditional-choose-one-path) |
| Context awareness | [07: What an agent needs to remember: context awareness](07-agent-memory.md#what-an-agent-needs-to-remember-context-awareness) |
| Coordinator, swarm | [18: 2. Who is in control?](18-multi-agent-systems.md#2-who-is-in-control) |
| CRAG (Corrective RAG) | [15: 3. CRAG: the idea](15-self-correcting-rag.md#3-crag-the-idea) |
| Credentials for agents | [23: 5. Give out tightly limited credentials](23-designing-agentic-loops.md#5-give-out-tightly-limited-credentials) |
| Data flywheel | [20: Enriched traces: a data flywheel](20-agent-failure-modes-and-evaluation.md#enriched-traces-a-data-flywheel) |
| Decoding: greedy, beam search | [00: 5. Next-token prediction: how text is generated](00-how-llms-work.md#5-next-token-prediction-how-text-is-generated) |
| Double-texting | [16: Step 6. Running it as a service](16-long-term-memory-agent.md#step-6-running-it-as-a-service) |
| Embedding, vector store, MIPS | [07: 4. The technology: embeddings and vector stores](07-agent-memory.md#4-the-technology-embeddings-and-vector-stores) |
| Environment and actions | [02: What defines an agent: its environment and its actions](02-agent-architecture.md#what-defines-an-agent-its-environment-and-its-actions) |
| Error messages for agents | [06: Error messages: teach the fix](06-writing-effective-tools.md#error-messages-teach-the-fix) |
| Evals for tools, held-out test set | [06: Prototype, evaluate, improve](06-writing-effective-tools.md#prototype-evaluate-improve) |
| Evals, online and offline | [20: Online vs. offline evals](20-agent-failure-modes-and-evaluation.md#online-vs-offline-evals) |
| Evaluator-optimizer | [08: 5. Evaluator-optimizer](08-workflow-patterns.md#5-evaluator-optimizer) |
| Event-driven execution | [11: 5. Challenge 3: event-driven execution → pause and resume](11-langchain-vs-langgraph.md#5-challenge-3-event-driven-execution--pause-and-resume) |
| Fault tolerance | [11: 6. Challenge 4: fault tolerance → retries and recovery](11-langchain-vs-langgraph.md#6-challenge-4-fault-tolerance--retries-and-recovery) |
| Fine-tuning, pre-training | [00: 7. How LLMs are trained](00-how-llms-work.md#7-how-llms-are-trained) |
| Flow engineering | [15: How it works](15-self-correcting-rag.md#how-it-works) |
| Frameworks, when to use one | [01: Should you use a framework?](01-workflows-vs-agents.md#should-you-use-a-framework) |
| Freedom vs. control | [19: 2. Control vs. freedom](19-smolagents-and-llamaindex.md#2-control-vs-freedom) |
| Functional API (`@entrypoint`, `@task`) | [13: 6. The functional API: the same powers without a graph](13-langgraph-persistence-and-human-approval.md#6-the-functional-api-the-same-powers-without-a-graph) |
| Generative Agents, memory stream | [24: 2. Generative Agents: a simulated town](24-agent-case-studies-and-challenges.md#2-generative-agents-a-simulated-town) |
| Generative AI vs. traditional AI | [00: Where LLMs fit: generative AI](00-how-llms-work.md#where-llms-fit-generative-ai) |
| GPT-Engineer | [24: GPT-Engineer](24-agent-case-studies-and-challenges.md#gpt-engineer) |
| Graph-first vs. code-first | [11: Another view: graph-first vs. code-first](11-langchain-vs-langgraph.md#another-view-graph-first-vs-code-first) |
| Guardrail types | [21: 3. Types of guardrails](21-guardrails-and-human-oversight.md#3-types-of-guardrails) |
| Guardrails, layered | [21: 4. Layer them](21-guardrails-and-human-oversight.md#4-layer-them) |
| Handoff, triage, agents as tools | [18: 3. Agents as tools, or handoffs](18-multi-agent-systems.md#3-agents-as-tools-or-handoffs) |
| HuggingGPT | [04: HuggingGPT: an LLM that manages other AI models](04-agent-tool-use.md#hugginggpt-an-llm-that-manages-other-ai-models) |
| Human approval, `interrupt()` | [13: 2. Human-in-the-loop: pause and ask](13-langgraph-persistence-and-human-approval.md#2-human-in-the-loop-pause-and-ask) |
| Human intervention triggers | [21: 6. Human intervention](21-guardrails-and-human-oversight.md#6-human-intervention) |
| Input schema for tools | [06: Input schemas: make correct calls easy](06-writing-effective-tools.md#input-schemas-make-correct-calls-easy) |
| Intent classifier | [09: Understand the intent first](09-planning.md#understand-the-intent-first) |
| Jailbreak, prompt injection | [21: 2. Two attacks you should know](21-guardrails-and-human-oversight.md#2-two-attacks-you-should-know) |
| LangChain building blocks | [11: 1. Quick recap: what LangChain is](11-langchain-vs-langgraph.md#1-quick-recap-what-langchain-is) |
| LangGraph: `StateGraph`, nodes, edges | [12: 1. Graph, nodes and edges](12-langgraph-control-flow.md#1-graph-nodes-and-edges) |
| LangSmith | [11: 9. Challenge 6: observability → full traces with LangSmith](11-langchain-vs-langgraph.md#9-challenge-6-observability--full-traces-with-langsmith) |
| Large language model (LLM) | [00: 1. What is a Large Language Model (LLM)?](00-how-llms-work.md#1-what-is-a-large-language-model-llm) |
| LATS | [10: LATS: search a tree of attempts](10-reflection.md#lats-search-a-tree-of-attempts) |
| LlamaIndex: agents and tools | [19: B2. Tools and agents](19-smolagents-and-llamaindex.md#b2-tools-and-agents) |
| LlamaIndex: RAG stages, query engine | [19: B1. RAG in five stages](19-smolagents-and-llamaindex.md#b1-rag-in-five-stages) |
| LlamaIndex: workflows, events | [19: B3. Workflows: steps that react to events](19-smolagents-and-llamaindex.md#b3-workflows-steps-that-react-to-events) |
| LLM call, prompt | [01: 1. The LLM call](01-workflows-vs-agents.md#1-the-llm-call) |
| LLM+P, PDDL | [09: LLM+P: borrowing a classical planner](09-planning.md#llmp-borrowing-a-classical-planner) |
| LLM-as-a-judge | [20: LLM-as-a-judge, and calibrating it](20-agent-failure-modes-and-evaluation.md#llm-as-a-judge-and-calibrating-it) |
| Map-reduce, `Send` | [14: 7. Map-reduce with `Send`: tasks you can't count in advance](14-langgraph-state-and-messages.md#7-map-reduce-with-send-tasks-you-cant-count-in-advance) |
| MCP (tools as text) | [04: Under the hood: tools are just text in the prompt (Hugging Face course)](04-agent-tool-use.md#under-the-hood-tools-are-just-text-in-the-prompt-hugging-face-course) |
| MemGPT | [07: Letting the agent manage its own memory](07-agent-memory.md#letting-the-agent-manage-its-own-memory) |
| Memory, human types | [07: 2. Types of human memory](07-agent-memory.md#2-types-of-human-memory) |
| Memory, mapped to agents | [07: 3. Mapping human memory to an LLM agent](07-agent-memory.md#3-mapping-human-memory-to-an-llm-agent) |
| Memory, profile or collection | [16: 3. The shape: profile or collection](16-long-term-memory-agent.md#3-the-shape-profile-or-collection) |
| Memory, saving in the hot path | [16: 2. When to save: in the hot path](16-long-term-memory-agent.md#2-when-to-save-in-the-hot-path) |
| Messages: system, user, assistant | [00: 8. Messages: what a "chat" really is](00-how-llms-work.md#8-messages-what-a-chat-really-is) |
| MRKL | [04: MRKL: a router plus expert modules](04-agent-tool-use.md#mrkl-a-router-plus-expert-modules) |
| Namespacing tools | [06: Tool names: use namespaces](06-writing-effective-tools.md#tool-names-use-namespaces) |
| Observation | [03: Observations: feedback from the environment](03-agent-loop.md#observations-feedback-from-the-environment) |
| Olympiad agent, episodic memory | [24: 6. Olympiad agent: three ways to get better at hard problems](24-agent-case-studies-and-challenges.md#6-olympiad-agent-three-ways-to-get-better-at-hard-problems) |
| Open challenges of agents | [24: 7. The three open challenges](24-agent-case-studies-and-challenges.md#7-the-three-open-challenges) |
| Optimistic execution, tripwire | [21: Running guardrails at the same time as the agent](21-guardrails-and-human-oversight.md#running-guardrails-at-the-same-time-as-the-agent) |
| Orchestrator-workers | [08: 4. Orchestrator-workers](08-workflow-patterns.md#4-orchestrator-workers) |
| Parallel branches, fan-in | [12: Example 2. Parallel: several steps at once](12-langgraph-control-flow.md#example-2-parallel-several-steps-at-once) |
| Parallelization: sectioning, voting | [08: 3. Parallelization](08-workflow-patterns.md#3-parallelization) |
| Plan validation | [09: Separate planning from execution](09-planning.md#separate-planning-from-execution) |
| Plan-and-execute, ReWOO, LLMCompiler | [09: Plan-and-execute designs: fewer LLM calls than ReAct](09-planning.md#plan-and-execute-designs-fewer-llm-calls-than-react) |
| Planning failures | [20: 1. Planning failures](20-agent-failure-modes-and-evaluation.md#1-planning-failures) |
| Planning granularity | [09: Planning granularity: how detailed should the plan be?](09-planning.md#planning-granularity-how-detailed-should-the-plan-be) |
| Poka-yoke | [06: Rule 3: test, then poka-yoke](06-writing-effective-tools.md#rule-3-test-then-poka-yoke) |
| Prompt chaining, gate | [08: 1. Prompt chaining](08-workflow-patterns.md#1-prompt-chaining) |
| RAG, first look | [01: 3. From generative AI to agentic AI: one problem, four solutions](01-workflows-vs-agents.md#3-from-generative-ai-to-agentic-ai-one-problem-four-solutions) |
| ReAct | [03: ReAct: the research behind the cycle](03-agent-loop.md#react-the-research-behind-the-cycle) |
| Reducer | [12: 4. Reducers: replace or add?](12-langgraph-control-flow.md#4-reducers-replace-or-add) |
| Reducer, custom | [14: 3. Your own reducers](14-langgraph-state-and-messages.md#3-your-own-reducers) |
| Reflection vs. error correction | [10: What self-reflection is](10-reflection.md#what-self-reflection-is) |
| Reflexion | [10: Reflexion: learn from failed attempts](10-reflection.md#reflexion-learn-from-failed-attempts) |
| `RemoveMessage`, message filtering | [14: 4. Editing the message list](14-langgraph-state-and-messages.md#4-editing-the-message-list) |
| Response format for tools | [06: Responses: return meaning, not raw data](06-writing-effective-tools.md#responses-return-meaning-not-raw-data) |
| Routing | [08: 2. Routing](08-workflow-patterns.md#2-routing) |
| Running summary of a chat | [14: Example 1. A chatbot that summarizes its own history](14-langgraph-state-and-messages.md#example-1-a-chatbot-that-summarizes-its-own-history) |
| Safe and sensitive tools | [22: Version 3: safe and sensitive tools](22-customer-support-agent.md#version-3-safe-and-sensitive-tools) |
| Sandbox, where to run agents | [23: 3. Three ways to run it](23-designing-agentic-loops.md#3-three-ways-to-run-it) |
| Sandbox, YOLO mode | [23: 2. YOLO mode: fast but dangerous](23-designing-agentic-loops.md#2-yolo-mode-fast-but-dangerous) |
| Semantic search over memories | [13: 5. Semantic search: find the right memories](13-langgraph-persistence-and-human-approval.md#5-semantic-search-find-the-right-memories) |
| smolagents: `CodeAgent` steps | [19: A2. What happens in each step](19-smolagents-and-llamaindex.md#a2-what-happens-in-each-step) |
| smolagents: imports and limits | [19: A4. Running the agent safely](19-smolagents-and-llamaindex.md#a4-running-the-agent-safely) |
| smolagents: managed agents, answer checks | [19: A5. Two agents: a manager and a helper](19-smolagents-and-llamaindex.md#a5-two-agents-a-manager-and-a-helper) |
| Special tokens, EOS | [00: 4. Special tokens and EOS](00-how-llms-work.md#4-special-tokens-and-eos) |
| SQLite and Postgres checkpointers | [13: 1. Checkpointer and threads: memory for one conversation](13-langgraph-persistence-and-human-approval.md#1-checkpointer-and-threads-memory-for-one-conversation) |
| State schema: `TypedDict`, dataclass, Pydantic | [14: 1. Three ways to define the state](14-langgraph-state-and-messages.md#1-three-ways-to-define-the-state) |
| State: private, input, output | [14: 2. Who can see what: private, input and output schemas](14-langgraph-state-and-messages.md#2-who-can-see-what-private-input-and-output-schemas) |
| Stop-and-parse | [05: The stop-and-parse approach](05-build-your-first-agent.md#the-stop-and-parse-approach) |
| Store, namespace | [13: 4. Store: memory across conversations](13-langgraph-persistence-and-human-approval.md#4-store-memory-across-conversations) |
| STORM, personas | [24: 5. STORM: writing a Wikipedia-style article](24-agent-case-studies-and-challenges.md#5-storm-writing-a-wikipedia-style-article) |
| Streaming modes | [13: 7. Streaming: show progress while it runs](13-langgraph-persistence-and-human-approval.md#7-streaming-show-progress-while-it-runs) |
| Streamlit, `st.session_state` | [17: 2. Streamlit runs your script again and again](17-chatbot-app-with-streaming-and-sqlite.md#2-streamlit-runs-your-script-again-and-again) |
| Structured output, Pydantic | [00: 10. Structured output: replies that code can use](00-how-llms-work.md#10-structured-output-replies-that-code-can-use) |
| Subgraph, state | [14: 6. Subgraph state: what crosses the border](14-langgraph-state-and-messages.md#6-subgraph-state-what-crosses-the-border) |
| Subgraph, why | [11: 8. Feature: nested workflows (subgraphs)](11-langchain-vs-langgraph.md#8-feature-nested-workflows-subgraphs) |
| Superstep | [12: 5. What happens when the graph runs](12-langgraph-control-flow.md#5-what-happens-when-the-graph-runs) |
| TALM, Toolformer | [25: 1. TALM and Toolformer: teaching a model to call APIs](25-training-models-for-agents.md#1-talm-and-toolformer-teaching-a-model-to-call-apis) |
| Task decomposition | [09: Task decomposition](09-planning.md#task-decomposition) |
| Thought types | [03: Thoughts: the agent's inner monologue](03-agent-loop.md#thoughts-the-agents-inner-monologue) |
| Thought → Action → Observation | [03: The Thought → Action → Observation cycle](03-agent-loop.md#the-thought--action--observation-cycle) |
| Time travel, fork, replay | [13: 3. Time travel: go back and take another path](13-langgraph-persistence-and-human-approval.md#3-time-travel-go-back-and-take-another-path) |
| Token, tokenization | [00: 3. Tokens: the units an LLM reads and writes](00-how-llms-work.md#3-tokens-the-units-an-llm-reads-and-writes) |
| Tool contract | [06: A tool is a new kind of contract](06-writing-effective-tools.md#a-tool-is-a-new-kind-of-contract) |
| Tool descriptions | [06: Tool descriptions: write for a new hire](06-writing-effective-tools.md#tool-descriptions-write-for-a-new-hire) |
| Tool failures | [20: 2. Tool failures](20-agent-failure-modes-and-evaluation.md#2-tool-failures) |
| Tool loop, `ToolNode` | [12: Example 5. Putting it together: a chatbot that uses tools](12-langgraph-control-flow.md#example-5-putting-it-together-a-chatbot-that-uses-tools) |
| Tool loop, customizing | [12: Customizing the tool loop: four small changes](12-langgraph-control-flow.md#customizing-the-tool-loop-four-small-changes) |
| Tool risk rating | [21: 5. Tool safeguards: rate the risk of every tool](21-guardrails-and-human-oversight.md#5-tool-safeguards-rate-the-risk-of-every-tool) |
| Tool, `@tool` decorator | [06: In LangGraph: your Python function is the interface](06-writing-effective-tools.md#in-langgraph-your-python-function-is-the-interface) |
| Tools, choosing which to build | [06: First, choose the right tools](06-writing-effective-tools.md#first-choose-the-right-tools) |
| Tools: knowledge, capability, write actions | [04: What tools do, and the main kinds](04-agent-tool-use.md#what-tools-do-and-the-main-kinds) |
| Trajectory evals | [20: Trajectory evals: grading the path, not just the answer](20-agent-failure-modes-and-evaluation.md#trajectory-evals-grading-the-path-not-just-the-answer) |
| Tree of Thoughts (ToT) | [09: Tree of Thoughts (ToT)](09-planning.md#tree-of-thoughts-tot) |
| Truncation and pagination | [06: Large responses: limit them, then guide the agent](06-writing-effective-tools.md#large-responses-limit-them-then-guide-the-agent) |
| Trustcall, JSON Patch | [16: 4. Updating without losing things](16-long-term-memory-agent.md#4-updating-without-losing-things) |
| Vision agents | [19: A6. Agents that see](19-smolagents-and-llamaindex.md#a6-agents-that-see) |
| Voyager skill library | [04: Can agents build new tools?](04-agent-tool-use.md#can-agents-build-new-tools) |
| WebVoyager, set-of-mark | [24: 4. WebVoyager: an agent that browses by sight](24-agent-case-studies-and-challenges.md#4-webvoyager-an-agent-that-browses-by-sight) |
| Workflow vs. agent | [01: 2. Agentic system: the umbrella term](01-workflows-vs-agents.md#2-agentic-system-the-umbrella-term) |
| World model | [09: Can foundation models plan?](09-planning.md#can-foundation-models-plan) |

## Resources log

This is the master record. The keys match the footnotes in every chapter. A date added is the day the source first appeared in this repository.

| Key | Author | Title | Type | Link | Published | Added | Chapters |
|---|---|---|---|---|---|---|---|
| `anthropic-2024-agents` | Anthropic | Building effective agents | Blog article | [anthropic.com](https://www.anthropic.com/research/building-effective-agents) | 2024-12-19 | 2026-12-08 | [01](01-workflows-vs-agents.md), [03](03-agent-loop.md), [06](06-writing-effective-tools.md), [08](08-workflow-patterns.md), [11](11-langchain-vs-langgraph.md) |
| `anthropic-2025-tools` | Anthropic | Writing effective tools for AI agents | Blog article | [anthropic.com](https://www.anthropic.com/research/writing-tools-for-agents) | 2025-09-11 | 2026-12-15 | [06](06-writing-effective-tools.md) |
| `campusx-2025-agentic` | CampusX | What is Agentic AI? \| Agentic AI using LangGraph \| Video 2 \| CampusX | Video | [youtu.be](https://youtu.be/GWnSsjT4V68) | 2025-06-27 | 2026-12-08 | [01](01-workflows-vs-agents.md), [02](02-agent-architecture.md), [07](07-agent-memory.md), [09](09-planning.md) |
| `campusx-2025-chatbot` | CampusX | chatbot-in-langgraph | Code repository | [github.com](https://github.com/campusx-official/chatbot-in-langgraph) | 2025-11-22 (commit 9deeae8) | 2026-12-16 | [17](17-chatbot-app-with-streaming-and-sqlite.md) |
| `campusx-2025-concepts` | CampusX | LangGraph Core Concepts \| Agentic AI using LangGraph \| Video 4 \| CampusX | Video | [youtu.be](https://youtu.be/D5KhiCDM9XQ) | 2025-07-09 | 2026-12-16 | [12](12-langgraph-control-flow.md) |
| `campusx-2025-conditional` | CampusX | Conditional Workflows in LangGraph \| Agentic AI using LangGraph \| Video 7 \| CampusX | Video | [youtu.be](https://youtu.be/I-dvZqTz-Wc) | 2025-07-16 | 2026-12-16 | [12](12-langgraph-control-flow.md) |
| `campusx-2025-genai` | CampusX | Generative AI vs Agentic AI \| Agentic AI using LangGraph \| Video 1 \| CampusX | Video | [youtu.be](https://youtu.be/xdA0pGDiUPE) | 2025-06-24 | 2026-12-08 | [00](00-how-llms-work.md), [01](01-workflows-vs-agents.md) |
| `campusx-2025-hitl` | CampusX | Human in the loop (HITL) using LangGraph \| CampusX | Video | [youtu.be](https://youtu.be/xxqZzVZ4gE0) | 2025-12-12 | 2026-12-16 | [13](13-langgraph-persistence-and-human-approval.md) |
| `campusx-2025-iterative` | CampusX | Iterative Workflows in LangGraph \| Agentic AI using LangGraph \| Video 8 \| CampusX | Video | [youtu.be](https://youtu.be/7CbSqrovcsE) | 2025-07-21 | 2026-12-16 | [12](12-langgraph-control-flow.md) |
| `campusx-2025-langgraph` | CampusX | LangChain Vs LangGraph \| Agentic AI using LangGraph \| Video 3 \| CampusX | Video | [youtu.be](https://youtu.be/31qyMKNB2RA) | 2025-07-04 | 2026-12-08 | [11](11-langchain-vs-langgraph.md) |
| `campusx-2025-parallel` | CampusX | Parallel Workflows in LangGraph \| Agentic AI using LangGraph \| Video 6 \| CampusX | Video | [youtu.be](https://youtu.be/O6ryuSpqdOw) | 2025-07-14 | 2026-12-16 | [12](12-langgraph-control-flow.md) |
| `campusx-2025-persistence` | CampusX | Persistence in LangGraph \| Time Travel in LangGraph \| CampusX | Video | [youtu.be](https://youtu.be/_IPP7_Bi8uA) | 2025-07-30 | 2026-12-16 | [13](13-langgraph-persistence-and-human-approval.md) |
| `campusx-2025-sequential` | CampusX | Sequential Workflows in LangGraph \| Agentic AI using LangGraph \| Video 5 \| CampusX | Video | [youtu.be](https://youtu.be/bAWujyAl1Kk) | 2025-07-11 | 2026-12-16 | [12](12-langgraph-control-flow.md) |
| `campusx-2025-sqlite` | CampusX | LangGraph + SQLite \| Chatbot with Database Integration \| CampusX | Video | [youtu.be](https://youtu.be/c6a47iX5JkU) | 2025-08-08 | 2026-12-16 | [13](13-langgraph-persistence-and-human-approval.md), [17](17-chatbot-app-with-streaming-and-sqlite.md) |
| `campusx-2025-streaming` | CampusX | Streaming in LangGraph \| CampusX | Video | [youtu.be](https://youtu.be/D1PcZaeQ2eg) | 2025-08-03 | 2026-12-16 | [13](13-langgraph-persistence-and-human-approval.md), [17](17-chatbot-app-with-streaming-and-sqlite.md) |
| `campusx-2025-tools` | CampusX | Tools in LangGraph \| Agentic AI using LangGraph \| CampusX | Video | [youtu.be](https://youtu.be/_UuUigoM9MA) | 2025-08-24 | 2026-12-16 | [06](06-writing-effective-tools.md), [12](12-langgraph-control-flow.md), [17](17-chatbot-app-with-streaming-and-sqlite.md) |
| `campusx-2025-tutorials` | CampusX | langgraph-tutorials | Code repository | [github.com](https://github.com/campusx-official/langgraph-tutorials) | 2025-12-16 (commit d700de2) | 2026-12-16 | [06](06-writing-effective-tools.md), [12](12-langgraph-control-flow.md), [13](13-langgraph-persistence-and-human-approval.md) |
| `campusx-2026-longterm` | CampusX | Long Term Memory in LangGraph | Video | [youtu.be](https://youtu.be/KrXBcokM3Tc) | 2026-01-07 | 2026-12-16 | [07](07-agent-memory.md), [13](13-langgraph-persistence-and-human-approval.md), [16](16-long-term-memory-agent.md) |
| `campusx-2026-memory` | CampusX | memory-in-llms | Code repository | [github.com](https://github.com/campusx-official/memory-in-llms) | 2026-01-07 (commit d280e22) | 2026-12-16 | [07](07-agent-memory.md), [13](13-langgraph-persistence-and-human-approval.md), [14](14-langgraph-state-and-messages.md), [16](16-long-term-memory-agent.md) |
| `campusx-2026-shortterm` | CampusX | How To Implement Short Term Memory Using LangGraph | Video | [youtu.be](https://youtu.be/FSBkTI1QuvY) | 2026-01-03 | 2026-12-16 | [13](13-langgraph-persistence-and-human-approval.md), [14](14-langgraph-state-and-messages.md) |
| `huggingface-nd-unit1` | Hugging Face | Agents Course, Unit 1: Introduction to Agents | Online course | [huggingface.co](https://huggingface.co/learn/agents-course/unit1/introduction) | n.d. | 2026-12-08 | [00](00-how-llms-work.md), [01](01-workflows-vs-agents.md), [03](03-agent-loop.md), [04](04-agent-tool-use.md), [05](05-build-your-first-agent.md), [09](09-planning.md) |
| `huggingface-nd-unit2` | Hugging Face | Agents Course, Unit 2: Frameworks for AI Agents | Online course | [huggingface.co](https://huggingface.co/learn/agents-course/unit2/introduction) | n.d. | 2026-12-16 | [05](05-build-your-first-agent.md), [15](15-self-correcting-rag.md), [19](19-smolagents-and-llamaindex.md) |
| `huyen-2025-agents` | Chip Huyen | Agents | Blog article | [huyenchip.com](https://huyenchip.com/2025/01/07/agents.html) | 2025-01-07 | 2026-12-08 | [01](01-workflows-vs-agents.md), [02](02-agent-architecture.md), [03](03-agent-loop.md), [04](04-agent-tool-use.md), [08](08-workflow-patterns.md), [09](09-planning.md), [10](10-reflection.md), [20](20-agent-failure-modes-and-evaluation.md) |
| `langchain-2024-auth` | LangChain | Adding Custom Authentication to LangGraph | Video | [youtu.be](https://youtu.be/g7s_6t5Jm4I) | 2024-12-19 | 2026-12-16 | [21](21-guardrails-and-human-oversight.md) |
| `langchain-2024-chatexecutor` | LangChain | LangGraph: Chat Agent Executor | Video | [youtu.be](https://youtu.be/Un-88uJKdiU) | 2024-01-17 | 2026-12-16 | [12](12-langgraph-control-flow.md) |
| `langchain-2024-crag` | LangChain | Self-reflective RAG with LangGraph: Self-RAG and CRAG | Video | [youtu.be](https://youtu.be/pbAd8O1Lvm4) | 2024-02-07 | 2026-12-16 | [15](15-self-correcting-rag.md) |
| `langchain-2024-direct` | LangChain | LangGraph: Dynamically Returning a Tool Output Directly | Video | [youtu.be](https://youtu.be/rabXcLaAlqE) | 2024-01-17 | 2026-12-16 | [12](12-langgraph-control-flow.md) |
| `langchain-2024-executor` | LangChain | LangGraph: Agent Executor | Video | [youtu.be](https://youtu.be/9dXp5q3OFdQ) | 2024-01-17 | 2026-12-16 | [12](12-langgraph-control-flow.md) |
| `langchain-2024-force` | LangChain | LangGraph: Force-Calling a Tool | Video | [youtu.be](https://youtu.be/o5Hw9V5ntxw) | 2024-01-17 | 2026-12-16 | [12](12-langgraph-control-flow.md) |
| `langchain-2024-format` | LangChain | LangGraph: Respond in a Specific Format | Video | [youtu.be](https://youtu.be/P1aDaYkZzNg) | 2024-01-17 | 2026-12-16 | [12](12-langgraph-control-flow.md) |
| `langchain-2024-hitl` | LangChain | LangGraph: Human-in-the-Loop | Video | [youtu.be](https://youtu.be/9H4gwJGgvfg) | 2024-01-17 | 2026-12-16 | [13](13-langgraph-persistence-and-human-approval.md) |
| `langchain-2024-intro` | LangChain | LangGraph: Intro | Video | [youtu.be](https://youtu.be/5h-JBkySK34) | 2024-01-17 | 2026-12-16 | [12](12-langgraph-control-flow.md) |
| `langchain-2024-memgpt` | LangChain | Build a MemGPT Discord Agent in LangGraph Cloud | Video | [youtu.be](https://youtu.be/ORAecR4hXsQ) | 2024-07-03 | 2026-12-16 | [07](07-agent-memory.md) |
| `langchain-2024-memoryagents` | LangChain | Smarter LangGraph Memory Agents with Semantic Search | Video | [youtu.be](https://youtu.be/-BKqJim5o-0) | 2024-12-04 | 2026-12-16 | [07](07-agent-memory.md), [13](13-langgraph-persistence-and-human-approval.md) |
| `langchain-2024-multiagent` | LangChain | LangGraph: Multi-Agent Workflows | Video | [youtu.be](https://youtu.be/hvAPnpSfSGo) | 2024-01-23 | 2026-12-16 | [18](18-multi-agent-systems.md) |
| `langchain-2024-olympiad` | LangChain | Build Computing Olympiad Agents with LangGraph | Video | [youtu.be](https://youtu.be/UqYzzjTmKj8) | 2024-04-25 | 2026-12-16 | [07](07-agent-memory.md), [13](13-langgraph-persistence-and-human-approval.md), [24](24-agent-case-studies-and-challenges.md) |
| `langchain-2024-persistence` | LangChain | LangGraph: Persistence | Video | [youtu.be](https://youtu.be/YE6A5d8kNp4) | 2024-02-05 | 2026-12-16 | [13](13-langgraph-persistence-and-human-approval.md) |
| `langchain-2024-planning` | LangChain | LangGraph: Planning Agents | Video | [youtu.be](https://youtu.be/uRya4zRrRx4) | 2024-02-13 | 2026-12-16 | [09](09-planning.md) |
| `langchain-2024-reflection` | LangChain | Reflection Agents | Video | [youtu.be](https://youtu.be/v5ymBTXNqtk) | 2024-02-21 | 2026-12-16 | [10](10-reflection.md) |
| `langchain-2024-semantic` | LangChain | Smarter Memory with Semantic Search in LangGraph | Video | [youtu.be](https://youtu.be/HfJ4h380J_U) | 2024-12-05 | 2026-12-16 | [07](07-agent-memory.md), [13](13-langgraph-persistence-and-human-approval.md) |
| `langchain-2024-steps` | LangChain | LangGraph: Managing Agent Steps | Video | [youtu.be](https://youtu.be/xJ6ipunO16E) | 2024-01-17 | 2026-12-16 | [12](12-langgraph-control-flow.md) |
| `langchain-2024-storm` | LangChain | Building STORM from scratch with LangGraph | Video | [youtu.be](https://youtu.be/1uUORSZwTz4) | 2024-03-14 | 2026-12-16 | [24](24-agent-case-studies-and-challenges.md) |
| `langchain-2024-support` | LangChain | Build a Customer Support Bot \| LangGraph | Video | [youtu.be](https://youtu.be/b3XsvoFWp4c) | 2024-05-06 | 2026-12-16 | [22](22-customer-support-agent.md) |
| `langchain-2024-webvoyager` | LangChain | WebVoyager | Video | [youtu.be](https://youtu.be/ylrew7qb8sQ) | 2024-02-06 | 2026-12-16 | [24](24-agent-case-studies-and-challenges.md) |
| `langchain-2025-functional` | LangChain | LangGraph Functional API Overview | Video | [youtu.be](https://youtu.be/NXhyWJozM8A) | 2025-01-29 | 2026-12-16 | [13](13-langgraph-persistence-and-human-approval.md) |
| `langchain-2026-academy` | LangChain | langchain-academy | Code repository | [github.com](https://github.com/langchain-ai/langchain-academy) | 2026-11-24 (commit c91e13b) | 2026-12-16 | [12](12-langgraph-control-flow.md), [13](13-langgraph-persistence-and-human-approval.md), [14](14-langgraph-state-and-messages.md), [16](16-long-term-memory-agent.md) |
| `langchain-nd-overview` | LangChain | LangGraph overview | Docs page | [docs.langchain.com](https://docs.langchain.com/oss/python/langgraph/overview) | n.d. | 2026-12-16 | [11](11-langchain-vs-langgraph.md) |
| `openai-nd-agents` | OpenAI | A Practical Guide to Building Agents | PDF guide | [cdn.openai.com](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) | n.d. | 2026-12-15 | [01](01-workflows-vs-agents.md), [02](02-agent-architecture.md), [03](03-agent-loop.md), [04](04-agent-tool-use.md), [06](06-writing-effective-tools.md), [11](11-langchain-vs-langgraph.md), [18](18-multi-agent-systems.md), [21](21-guardrails-and-human-oversight.md) |
| `ou-2026-agents` | Jess Ou | What is an AI agent? | Blog article | [langchain.com](https://www.langchain.com/blog/what-is-an-agent) | 2026-07-31 | 2026-12-08 | [01](01-workflows-vs-agents.md), [02](02-agent-architecture.md), [20](20-agent-failure-modes-and-evaluation.md) |
| `schmid-2025-patterns` | Philipp Schmid | Zero to One: Learning Agentic Patterns | Blog article | [philschmid.de](https://www.philschmid.de/agentic-pattern) | 2025-05-05 | 2026-12-15 | [00](00-how-llms-work.md), [01](01-workflows-vs-agents.md), [04](04-agent-tool-use.md), [08](08-workflow-patterns.md), [18](18-multi-agent-systems.md) |
| `weng-2023-agents` | Lilian Weng | LLM Powered Autonomous Agents | Blog article | [lilianweng.github.io](https://lilianweng.github.io/posts/2023-06-23-agent/) | 2023-06-23 | 2026-12-08 | [01](01-workflows-vs-agents.md), [02](02-agent-architecture.md), [03](03-agent-loop.md), [04](04-agent-tool-use.md), [06](06-writing-effective-tools.md), [07](07-agent-memory.md), [09](09-planning.md), [10](10-reflection.md), [24](24-agent-case-studies-and-challenges.md), [25](25-training-models-for-agents.md) |
| `willison-2025-loops` | Simon Willison | Designing agentic loops | Blog article | [simonwillison.net](https://simonwillison.net/2025/Sep/30/designing-agentic-loops/) | 2025-09-30 | 2026-12-15 | [23](23-designing-agentic-loops.md) |

**How the sources were read:**

- CampusX videos are in Hindi. They were read through their YouTube captions, together with the code in the CampusX repositories.
- LangChain Academy's notebooks were read. Its videos were not watched.
- In the Hugging Face course, the quizzes were skipped (Unit 1) or only skimmed (Unit 2).
- Two videos in the LangChain playlist (positions 16 and 20) are private, so they are not covered.
## Gaps

Study these in order. No chapter covers them in depth yet.

1. **Prompt engineering.** The book uses prompts everywhere but has no chapter on writing and testing them.
2. **Model Context Protocol (MCP).** [Chapter 04](04-agent-tool-use.md) mentions it only briefly.
3. **A fuller RAG chapter.** Chunking, hybrid search and Self-RAG are missing. LangChain's CRAG video names Self-RAG but doesn't explain it ([15](15-self-correcting-rag.md)).
4. **Context engineering.** The open problem of limited context in [24](24-agent-case-studies-and-challenges.md) dates from 2023. A newer source should show how agents handle it now.
5. **Multi-agent architectures in depth.** This includes agent-to-agent protocols and shared state. [Chapter 18](18-multi-agent-systems.md) gives the main designs, and [22](22-customer-support-agent.md) builds one.
6. **Observability in practice.** [Chapter 20](20-agent-failure-modes-and-evaluation.md) explains traces, but nothing sets up a tracing tool.
7. **Hands-on evals.** Build a small offline eval set and a calibrated LLM judge.
8. **Deployment, cost and latency.** [Chapter 16](16-long-term-memory-agent.md) describes LangGraph's server, but nothing was deployed or measured.
9. **Fine-tuning for function calling.** Bonus Unit 1 of the Hugging Face course covers it. It would add practice to [25](25-training-models-for-agents.md).
10. **Long-running agents.** Part 6 of the book has no chapter on them yet.

**Practice before you move on:**

- Add your own tools to the `smolagents` agent in [05](05-build-your-first-agent.md).
- Replace the stand-ins in [15](15-self-correcting-rag.md) with a real vector database and web search.
- Run the LlamaIndex code in [19](19-smolagents-and-llamaindex.md) with your own files. It wasn't run for this book.
- Run Anthropic's [tool evaluation cookbook](https://platform.claude.com/cookbook/tool-evaluation-tool-evaluation) on tools you wrote with [06](06-writing-effective-tools.md).
- Run a coding agent in a container on a small problem with tests ([23](23-designing-agentic-loops.md)).
