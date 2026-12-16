# Agentic AI — Course Guide

## Course overview

Agentic AI is about building systems where large language models (LLMs) do multi-step work: they call tools, follow workflows or decide their own next steps as autonomous agents. These notes start from what generative AI and agents are, and build up to designing reliable patterns and tools, evaluating agents in production, and building them with frameworks such as LangGraph, smolagents and LlamaIndex.

## Learning path

| # | File | Summary |
|---|---|---|
| 0 | [00-how-llms-work.md](00-how-llms-work.md) | Prerequisite: generative vs. traditional AI and where GenAI is used; what an LLM is, Transformers and attention, tokens, special tokens, next-token prediction, decoding, training, messages and chat templates |
| 1 | [01-workflows-vs-agents.md](01-workflows-vs-agents.md) | What an agent is (Alfred, brain/body), GenAI → agentic AI in four stages (LLM → RAG → tools → agent), the six traits of agentic AI and how to control autonomy, workflows vs. agents, autonomy/agency levels, the augmented LLM, when you actually need an agent, and frameworks |
| 2 | [02-workflow-patterns.md](02-workflow-patterns.md) | The five core patterns: prompt chaining, routing, parallelization, orchestrator-workers (planning) and evaluator-optimizer (reflection), plus structured output and the multi-agent pattern (coordinator vs. swarm; shared vs. private work) |
| 3 | [03-autonomous-agents-and-tool-design.md](03-autonomous-agents-and-tool-design.md) | Autonomous agents (the tools-in-a-loop design), when to use them, real-world uses, and designing tools (ACI) |
| 4 | [04-agent-architecture-and-planning.md](04-agent-architecture-and-planning.md) | Agent components (brain + planning, memory, tools; model/tools/memory/loop; brain/orchestrator/tools/memory/supervisor), environment + actions, the planning process (candidate plans → evaluate → select), reasoning while planning and executing, adaptability, whether LLMs can plan, plan generation, granularity, control flows, CoT/ToT/LLM+P, plan-and-execute/ReWOO/LLMCompiler, ReAct, Reflexion, LATS, CoH, AD |
| 5 | [05-agent-memory.md](05-agent-memory.md) | Human memory types mapped to agents, context awareness (what an agent must remember), embeddings, vector stores, MIPS and ANN algorithms (LSH, ANNOY, HNSW, FAISS, ScaNN), and agents that manage their own memory (MemGPT) |
| 6 | [06-agent-tool-use.md](06-agent-tool-use.md) | Kinds of tools (read/write, knowledge, capability, write actions), MRKL, Toolformer, function calling, HuggingGPT, API-Bank, choosing tools and skill libraries |
| 7 | [07-agent-case-studies-and-challenges.md](07-agent-case-studies-and-challenges.md) | ChemCrow, the Boiko et al. science agent and its risks, Generative Agents, AutoGPT, GPT-Engineer, WebVoyager (browsing by sight), STORM (article writing), the Olympiad coding agent, and three open challenges |
| 8 | [08-agent-failure-modes-and-evaluation.md](08-agent-failure-modes-and-evaluation.md) | Planning, tool and efficiency failures, planning metrics, and production evaluation: ADLC, online/offline evals, LLM-as-judge, trajectory evals |
| 9 | [09-build-your-first-agent.md](09-build-your-first-agent.md) | Hands-on: the Thought → Action → Observation loop, JSON vs. code agents, stop-and-parse, an agent from scratch, and a first `smolagents` agent |
| 10 | [10-langchain-vs-langgraph.md](10-langchain-vs-langgraph.md) | Why LangGraph exists: LangChain recap, an automated-hiring workflow, and six problems with building it in LangChain (control flow, state, event-driven execution, fault tolerance, HITL, observability) plus subgraphs; when to use which; and how LangGraph, LangChain, Deep Agents and LangSmith fit together today |
| 11 | [11-writing-effective-tools.md](11-writing-effective-tools.md) | Crafting tool names, schemas, descriptions, responses and error messages so agents use them reliably; choosing the right tools; `@tool` interfaces in Python; the prototype → evaluate → improve loop |
| 12 | [12-guardrails-and-human-oversight.md](12-guardrails-and-human-oversight.md) | Jailbreaks and prompt injection, seven types of guardrails, layering them, rating tool risk, tripwires, when to bring in a human, and keeping each user's data private (authentication and authorization) |
| 13 | [13-designing-agentic-loops.md](13-designing-agentic-loops.md) | Using coding agents well: clear goals, YOLO mode and its risks, sandboxes, shell tools and `AGENTS.md`, limited credentials, and which problems suit a loop |
| 14 | [14-langgraph-control-flow.md](14-langgraph-control-flow.md) | Hands-on LangGraph in Python: state, partial updates and reducers; building sequential, parallel, conditional and iterative graphs; a tool-using chatbot (`ToolNode`, `tools_condition`); and four ways to customize its loop |
| 15 | [15-langgraph-persistence-and-human-approval.md](15-langgraph-persistence-and-human-approval.md) | Hands-on: saving state with checkpointers (memory, SQLite, Postgres) and threads, recovering from a crash, pausing for human approval and feedback, replay and time travel, long-term memory with a store and semantic search, the functional API, and streaming |
| 16 | [16-customer-support-agent.md](16-customer-support-agent.md) | Project: a travel-support agent in four versions, from one loop to approval for risky tools to specialist workflows |
| 17 | [17-self-correcting-rag.md](17-self-correcting-rag.md) | Project: corrective RAG, which grades its documents and searches the web when they aren't good enough; plus agentic RAG, where search is a tool |
| 18 | [18-langgraph-state-and-messages.md](18-langgraph-state-and-messages.md) | LangGraph state in depth: schemas (`TypedDict`, dataclass, Pydantic), private/input/output state, custom reducers, editing, trimming, deleting and summarizing messages, subgraph state, and map-reduce with `Send` |
| 19 | [19-long-term-memory-agent.md](19-long-term-memory-agent.md) | Project: a to-do assistant that decides when to save a profile, tasks and instructions; a simpler bot that checks every message and avoids duplicates; profile vs. collection, Trustcall, assistants and double-texting |
| 20 | [20-smolagents-and-llamaindex.md](20-smolagents-and-llamaindex.md) | smolagents (code agents, tools, managed agents, vision) and LlamaIndex (RAG in five stages, agents, event-driven workflows), compared with LangGraph |
| 21 | [21-chatbot-app-with-streaming-and-sqlite.md](21-chatbot-app-with-streaming-and-sqlite.md) | Project: a Streamlit chat page for a LangGraph bot, with streamed answers, several conversations and chats that survive a restart |

> **Tip:** if you prefer learning by doing, you can do [09](09-build-your-first-agent.md) right after [01](01-workflows-vs-agents.md) and come back to 02–08 for the theory. [11](11-writing-effective-tools.md) doesn't need 09 or 10, so you can read it right after [08](08-agent-failure-modes-and-evaluation.md). [14](14-langgraph-control-flow.md) doesn't need 12 or 13, so you can go there straight after [11](11-writing-effective-tools.md). [17](17-self-correcting-rag.md) needs only [05](05-agent-memory.md) and [14](14-langgraph-control-flow.md). For LangGraph's state, memory, checkpointing and human approval, read [14](14-langgraph-control-flow.md) → [15](15-langgraph-persistence-and-human-approval.md) → [18](18-langgraph-state-and-messages.md) → [19](19-long-term-memory-agent.md). [20](20-smolagents-and-llamaindex.md) needs only [09](09-build-your-first-agent.md) and [10](10-langchain-vs-langgraph.md). [21](21-chatbot-app-with-streaming-and-sqlite.md) needs only [15](15-langgraph-persistence-and-human-approval.md), so it's a good first project right after it.

## Concept index

| Term | Explained in |
|---|---|
| LLM, parameters, Transformer, attention, encoder/decoder/seq2seq | [00](00-how-llms-work.md) |
| Token, tokenization, special tokens, EOS | [00](00-how-llms-work.md) |
| Autoregressive next-token prediction, greedy decoding, beam search, context length | [00](00-how-llms-work.md) |
| Pre-training vs. fine-tuning, base vs. instruct models | [00](00-how-llms-work.md) |
| Messages (system/user/assistant), chat templates, ChatML, Jinja2, `apply_chat_template` | [00](00-how-llms-work.md) |
| LLM call, prompt | [01](01-workflows-vs-agents.md) |
| Agent as brain + body, agency, VLM, actions vs. tools | [01](01-workflows-vs-agents.md) |
| Agency levels: simple processor, router, tool caller, multi-step agent, multi-agent | [01](01-workflows-vs-agents.md) |
| Agentic system | [01](01-workflows-vs-agents.md) |
| Workflow vs. agent | [01](01-workflows-vs-agents.md) |
| Agent as "LLM decides the control flow" (LangChain) | [01](01-workflows-vs-agents.md) |
| Levels of autonomy: code, LLM call, chain, router, state machine, autonomous | [01](01-workflows-vs-agents.md) |
| Non-determinism, blending code and LLM control | [01](01-workflows-vs-agents.md) |
| When to go multi-agent: context overflow, capability sprawl, team boundaries | [01](01-workflows-vs-agents.md) |
| Augmented LLM (retrieval, tools, memory) | [01](01-workflows-vs-agents.md) |
| Model Context Protocol (MCP), brief mention | [01](01-workflows-vs-agents.md) |
| Latency/cost vs. performance trade-off | [01](01-workflows-vs-agents.md) |
| In-context examples | [01](01-workflows-vs-agents.md) |
| Frameworks (Claude Agent SDK, Strands, Rivet, Vellum), abstraction layers | [01](01-workflows-vs-agents.md) |
| Prompt chaining, gate | [02](02-workflow-patterns.md) |
| Routing, separation of concerns | [02](02-workflow-patterns.md) |
| Parallelization: sectioning, voting | [02](02-workflow-patterns.md) |
| Guardrails, evals, false positives/negatives | [02](02-workflow-patterns.md) |
| Orchestrator-workers, synthesizer | [02](02-workflow-patterns.md) |
| Evaluator-optimizer | [02](02-workflow-patterns.md) |
| Combining patterns | [02](02-workflow-patterns.md) |
| Structured output, schema, Pydantic, `unknown` category | [02](02-workflow-patterns.md) |
| Reflection pattern (= evaluator-optimizer), planning pattern (= orchestrator-workers) | [02](02-workflow-patterns.md) |
| Multi-agent pattern: coordinator/manager, swarm, handoff | [02](02-workflow-patterns.md) |
| Query decomposition for RAG, map-reduce | [02](02-workflow-patterns.md) |
| Error logging, exception handling, retries in agents | [01](01-workflows-vs-agents.md) |
| Autonomous agent, agent loop | [03](03-autonomous-agents-and-tool-design.md) |
| Ground truth, checkpoints, stopping conditions | [03](03-autonomous-agents-and-tool-design.md) |
| Compounding errors, sandboxing | [03](03-autonomous-agents-and-tool-design.md), [04](04-agent-architecture-and-planning.md) |
| SWE-bench, computer use | [03](03-autonomous-agents-and-tool-design.md) |
| Tool use block | [03](03-autonomous-agents-and-tool-design.md) |
| ACI (agent-computer interface) vs. HCI | [03](03-autonomous-agents-and-tool-design.md) |
| Poka-yoke, absolute vs. relative paths | [03](03-autonomous-agents-and-tool-design.md) |
| Core principles: simplicity, transparency, ACI | [03](03-autonomous-agents-and-tool-design.md) |
| Agent components: planning, memory, tool use; model/tools/memory/loop | [04](04-agent-architecture-and-planning.md) |
| Environment + actions (classic AI agent definition), SWE-agent | [04](04-agent-architecture-and-planning.md) |
| Task (goal + constraints), plan | [04](04-agent-architecture-and-planning.md) |
| Decoupling planning from execution, plan validation, intent classifier | [04](04-agent-architecture-and-planning.md) |
| Human-in-the-loop in planning | [04](04-agent-architecture-and-planning.md) |
| Can LLMs plan? Autoregressive models, search, backtracking, world model | [04](04-agent-architecture-and-planning.md) |
| Foundation-model vs. RL planners | [04](04-agent-architecture-and-planning.md) |
| Plan generation prompt, hallucinated parameters | [04](04-agent-architecture-and-planning.md) |
| Planning granularity, hierarchical planning, natural-language plans + translator | [04](04-agent-architecture-and-planning.md) |
| Control flows: sequential, parallel, if, for loop | [04](04-agent-architecture-and-planning.md) |
| Task decomposition | [04](04-agent-architecture-and-planning.md) |
| Chain of Thought (CoT), Tree of Thoughts (ToT), BFS/DFS | [04](04-agent-architecture-and-planning.md) |
| LLM+P, PDDL, classical planner | [04](04-agent-architecture-and-planning.md) |
| Self-reflection, reflection vs. error correction, ReAct (Thought/Action/Observation) | [04](04-agent-architecture-and-planning.md) |
| Reflexion (evaluator + self-reflection), binary reward, trajectory, hallucination loop | [04](04-agent-architecture-and-planning.md) |
| Chain of Hindsight, fine-tuning | [04](04-agent-architecture-and-planning.md) |
| Algorithm Distillation, in-context RL, reinforcement learning | [04](04-agent-architecture-and-planning.md) |
| Sensory / short-term / long-term memory (episodic, semantic, procedural) | [05](05-agent-memory.md) |
| In-context learning, context window | [05](05-agent-memory.md) |
| Embedding, vector store, inner product, MIPS | [05](05-agent-memory.md) |
| ANN: LSH, ANNOY, HNSW, FAISS, ScaNN, recall@10 | [05](05-agent-memory.md) |
| Read-only vs. write actions, tool inventory | [06](06-agent-tool-use.md) |
| Knowledge augmentation, capability extension, web browsing, model staleness | [06](06-agent-tool-use.md) |
| Code interpreter, code injection, multimodal via tools, Chameleon | [06](06-agent-tool-use.md) |
| MRKL, neuro-symbolic | [06](06-agent-tool-use.md) |
| TALM, Toolformer | [06](06-agent-tool-use.md) |
| Function calling (required / none / auto), ChatGPT plugins | [06](06-agent-tool-use.md) |
| HuggingGPT (4 stages) | [06](06-agent-tool-use.md) |
| API-Bank (Levels 1–3) | [06](06-agent-tool-use.md) |
| Tool selection, ablation study, Gorilla, tool transitions, Voyager skill library | [06](06-agent-tool-use.md) |
| ChemCrow, LLM-as-judge limits | [07](07-agent-case-studies-and-challenges.md) |
| Agent misuse risk (Boiko et al.) | [07](07-agent-case-studies-and-challenges.md) |
| Generative Agents: memory stream, recency/importance/relevance, reflection, emergent behavior | [07](07-agent-case-studies-and-challenges.md) |
| AutoGPT system prompt, GPT-Engineer | [07](07-agent-case-studies-and-challenges.md) |
| Open challenges: finite context, long-term planning, natural-language interface reliability | [07](07-agent-case-studies-and-challenges.md) |
| Planning failures: invalid tool, invalid params, wrong values, goal failure, reflection errors | [08](08-agent-failure-modes-and-evaluation.md) |
| Tool failures: wrong output, translation errors, missing tools | [08](08-agent-failure-modes-and-evaluation.md) |
| Efficiency metrics, baselines | [08](08-agent-failure-modes-and-evaluation.md) |
| Trace, Agent Development Lifecycle (ADLC) | [08](08-agent-failure-modes-and-evaluation.md) |
| Online vs. offline evals, golden dataset, data flywheel | [08](08-agent-failure-modes-and-evaluation.md) |
| LLM-as-a-judge calibration | [08](08-agent-failure-modes-and-evaluation.md) |
| Trajectory evals | [08](08-agent-failure-modes-and-evaluation.md) |
| Production infrastructure: observability, sandboxes, access controls | [08](08-agent-failure-modes-and-evaluation.md) |
| CoT vs. ReAct, reasoning models (`<think>`) | [04](04-agent-architecture-and-planning.md) |
| Tools as text in the system prompt, `@tool` decorator, MCP | [06](06-agent-tool-use.md) |
| Thought → Action → Observation cycle, thought types | [09](09-build-your-first-agent.md) |
| JSON agents, code agents, function-calling agents | [09](09-build-your-first-agent.md) |
| Stop-and-parse, hallucinated observations, `stop=["Observation:"]` | [09](09-build-your-first-agent.md) |
| Observation types | [09](09-build-your-first-agent.md) |
| smolagents `CodeAgent`, `final_answer`, `max_steps`, Hugging Face Spaces | [09](09-build-your-first-agent.md) |
| Generative AI, modality, traditional AI (classification, regression) vs. GenAI (learning the data distribution) | [00](00-how-llms-work.md) |
| Reactive vs. proactive, GenAI vs. agentic AI, LLM → RAG → tool-augmented → agentic chatbot | [01](01-workflows-vs-agents.md) |
| Six traits: autonomy, goal-oriented, planning, reasoning, adaptability, context awareness | [01](01-workflows-vs-agents.md) |
| Controlling autonomy: permission scope, HITL, override controls, guardrails; goals with constraints | [01](01-workflows-vs-agents.md) |
| Five components: brain, orchestrator, tools, memory, supervisor | [04](04-agent-architecture-and-planning.md) |
| Planning as search (candidate plans, evaluation criteria), reasoning in planning/execution, adaptability triggers | [04](04-agent-architecture-and-planning.md) |
| Context awareness, short- vs. long-term memory (CampusX view), state tracking | [05](05-agent-memory.md) |
| LangChain building blocks (models, prompts, retrievers, chains), glue code | [10](10-langchain-vs-langgraph.md) |
| LangGraph: nodes, edges, conditional edges, `StateGraph`, state (`TypedDict`/Pydantic), stateless vs. stateful | [10](10-langchain-vs-langgraph.md) |
| Event-driven execution, checkpointer, fault tolerance (retry, recovery), HITL as first-class | [10](10-langchain-vs-langgraph.md) |
| Subgraphs (nested workflows), multi-agent systems, observability, LangSmith | [10](10-langchain-vs-langgraph.md) |
| Deterministic vs. non-deterministic contract, agent affordances | [11](11-writing-effective-tools.md) |
| Tool consolidation (task-based tools vs. wrapping API endpoints) | [11](11-writing-effective-tools.md) |
| Namespacing tools, prefix vs. suffix | [11](11-writing-effective-tools.md) |
| Input schema, strict data model, enum, unambiguous parameter names | [11](11-writing-effective-tools.md) |
| Writing tool descriptions ("new hire" rule), MCP tool annotations | [11](11-writing-effective-tools.md) |
| High-signal responses, UUIDs vs. names, `response_format` (concise/detailed) | [11](11-writing-effective-tools.md) |
| Pagination, range selection, filtering, truncation with guidance | [11](11-writing-effective-tools.md) |
| Actionable error messages (4-part pattern) | [11](11-writing-effective-tools.md) |
| Tool evals: strong vs. weak tasks, held-out test set, overfitting, transcript analysis | [11](11-writing-effective-tools.md) |
| Guardrail types: relevance, safety, PII, moderation, tool safeguards, rules, output validation | [12](12-guardrails-and-human-oversight.md) |
| Jailbreak, prompt injection, layered defense | [12](12-guardrails-and-human-oversight.md) |
| Tool risk rating, human intervention triggers, escalation | [12](12-guardrails-and-human-oversight.md) |
| Optimistic execution, tripwire | [12](12-guardrails-and-human-oversight.md) |
| Designing agentic loops, brute force, success criteria | [13](13-designing-agentic-loops.md) |
| YOLO mode, exfiltration, containers, GitHub Codespaces | [13](13-designing-agentic-loops.md) |
| `AGENTS.md`, shell commands vs. MCP | [13](13-designing-agentic-loops.md) |
| Scoped credentials, staging, budget limits | [13](13-designing-agentic-loops.md) |
| Signs a task suits an agent, when to split one agent into several | [01](01-workflows-vs-agents.md) |
| Agents as tools (manager), decentralized handoffs, triage | [02](02-workflow-patterns.md) |
| Run, exit conditions | [03](03-autonomous-agents-and-tool-design.md) |
| Writing agent instructions, prompt templates, choosing a model | [04](04-agent-architecture-and-planning.md) |
| Data / action / orchestration tools | [06](06-agent-tool-use.md) |
| Declarative (graph-first) vs. code-first frameworks | [10](10-langchain-vs-langgraph.md) |
| Building a graph: `add_node`, `add_edge`, `START`/`END`, `compile`, `invoke` | [14](14-langgraph-control-flow.md) |
| Partial state updates, reducers (`Annotated`, `operator.add`, `add_messages`), `InvalidUpdateError` | [14](14-langgraph-control-flow.md) |
| LangGraph execution model: message passing, supersteps, Pregel | [14](14-langgraph-control-flow.md) |
| Control flows in code: sequential, parallel (fan-out/fan-in), conditional (router function, path map), iterative (loop + limit) | [14](14-langgraph-control-flow.md) |
| `ToolNode`, `tools_condition`, `bind_tools`, the tool loop | [14](14-langgraph-control-flow.md) |
| Docstring and type hints as the tool interface, `Literal` for fixed options | [11](11-writing-effective-tools.md) |
| Plan-and-execute, re-planner, ReWOO, LLMCompiler, DAG, joiner | [04](04-agent-architecture-and-planning.md) |
| Grounded vs. basic reflection, LATS, tree search, exploration vs. exploitation | [04](04-agent-architecture-and-planning.md) |
| Multi-agent: collaboration (shared messages), supervisor, hierarchical teams | [02](02-workflow-patterns.md) |
| MemGPT, core vs. recall memories | [05](05-agent-memory.md) |
| WebVoyager, set-of-mark prompting | [07](07-agent-case-studies-and-challenges.md) |
| STORM, personas, research by interview | [07](07-agent-case-studies-and-challenges.md) |
| USA Computing Olympiad benchmark, retrieving solved examples (episodic memory) | [07](07-agent-case-studies-and-challenges.md) |
| Authentication vs. authorization, tokens, `Auth` handlers | [12](12-guardrails-and-human-oversight.md) |
| Customizing the tool loop: force a tool, return directly, fixed format, `trim_messages`; `AgentExecutor` | [14](14-langgraph-control-flow.md) |
| Checkpointer, checkpoint, thread, `thread_id`, `MessagesState` | [15](15-langgraph-persistence-and-human-approval.md) |
| `interrupt()`, `Command(resume=...)`, `interrupt_before` / `interrupt_after`, `update_state` | [15](15-langgraph-persistence-and-human-approval.md) |
| Time travel, forking, `get_state_history` | [15](15-langgraph-persistence-and-human-approval.md) |
| Store, namespace, semantic search over memories | [15](15-langgraph-persistence-and-human-approval.md) |
| Functional API: `@entrypoint`, `@task`, `previous` | [15](15-langgraph-persistence-and-human-approval.md) |
| Safe vs. sensitive tools, refusing a tool call, enforcing policy in code | [16](16-customer-support-agent.md) |
| Specialist workflows, dialog stack, `CompleteOrEscalate` | [16](16-customer-support-agent.md) |
| RAG, active RAG, CRAG, document grading, flow engineering, state machine | [17](17-self-correcting-rag.md) |
| Agentic RAG: query reformulation, decomposition, expansion, reranking, multi-step retrieval | [17](17-self-correcting-rag.md) |
| SQLite checkpointer (`SqliteSaver`), replay vs. fork, `as_node`, human-feedback node, `NodeInterrupt` (deprecated) | [15](15-langgraph-persistence-and-human-approval.md) |
| Streaming: `stream_mode` (`updates`, `values`, `messages`), tokens | [15](15-langgraph-persistence-and-human-approval.md) |
| State schema, channel, dataclass, Pydantic validation, private state, `input_schema` / `output_schema` | [18](18-langgraph-state-and-messages.md) |
| Custom reducer, `RemoveMessage`, filtering messages, running summary | [18](18-langgraph-state-and-messages.md) |
| Subgraph state, map-reduce in code, `Send` | [18](18-langgraph-state-and-messages.md) |
| Waiting for uneven parallel branches (`add_edge([...], ...)`) | [14](14-langgraph-control-flow.md) |
| Saving in the hot path, profile vs. collection, Trustcall, JSON Patch, procedural memory in code | [19](19-long-term-memory-agent.md) |
| Configuration, assistants, Agent Server, double-texting (reject, enqueue, interrupt, rollback) | [19](19-long-term-memory-agent.md) |
| Agent harness vs. framework vs. runtime, Deep Agents, LangSmith Engine, LangSmith Fleet | [10](10-langchain-vs-langgraph.md) |
| Choosing a framework, freedom vs. control | [20](20-smolagents-and-llamaindex.md) |
| smolagents in depth: `ToolCallingAgent`, `Tool` class, `managed_agents`, `final_answer_checks`, step callbacks, BM25 | [20](20-smolagents-and-llamaindex.md) |
| LlamaIndex: node, `QueryEngine`, response modes, `AgentWorkflow`, `Context`, events and `@step`, LlamaHub, LlamaParse | [20](20-smolagents-and-llamaindex.md) |
| `StateSnapshot`, crash recovery with `invoke(None, config)`, `PostgresSaver`, `PostgresStore`, Docker | [15](15-langgraph-persistence-and-human-approval.md) |
| HITL reasons (reliability, accountability) and patterns, fail-open vs. clear "yes", several pauses per turn | [15](15-langgraph-persistence-and-human-approval.md) |
| Stored vs. sent messages, cleanup node, resetting the summary by accident | [18](18-langgraph-state-and-messages.md) |
| "Always save" memory node, avoiding duplicate memories (`is_new`) | [19](19-long-term-memory-agent.md) |
| Streamlit, `st.session_state`, `st.write_stream`, frontend vs. backend, listing threads | [21](21-chatbot-app-with-streaming-and-sqlite.md) |

## Resources log

| Title | Type | Link | Used in |
|---|---|---|---|
| Building Effective AI Agents (Anthropic, Erik S. & Barry Zhang, Dec 2024) | Blog / engineering article | [anthropic.com](https://www.anthropic.com/research/building-effective-agents) | 01, 02, 03 |
| LLM Powered Autonomous Agents (Lilian Weng, Lil'Log, June 2023) | Blog / survey article | [lilianweng.github.io](https://lilianweng.github.io/posts/2023-06-23-agent/) | 04, 05, 06, 07 (plus cross-links in 01, 03) |
| Agents (Chip Huyen, Jan 2025; adapted from her book *AI Engineering*) | Blog / book chapter | [huyenchip.com](https://huyenchip.com/2025/01/07/agents.html) | 04, 06, 08 (plus callouts in 01, 02, 03) |
| What is an AI agent? (LangChain Blog, Jess Ou, July 2026) | Blog | [blog.langchain.com](https://blog.langchain.com/what-is-an-agent/) | 01, 04, 08 |
| Hugging Face Agents Course — Unit 1: Introduction to Agents (all lesson pages; quizzes skipped) | Online course unit | [huggingface.co](https://huggingface.co/learn/agents-course/unit1/introduction) | 00, 09 (plus merges into 01, 04, 06) |
| Generative AI vs Agentic AI — CampusX, *Agentic AI using LangGraph* Video 1 (June 2025, Hindi) | YouTube video | [youtu.be/xdA0pGDiUPE](https://youtu.be/xdA0pGDiUPE) | Merged into 00, 01 |
| What is Agentic AI? — CampusX, Video 2 (June 2025, Hindi) | YouTube video | [youtu.be/GWnSsjT4V68](https://youtu.be/GWnSsjT4V68) | Merged into 01, 04, 05 |
| LangChain Vs LangGraph — CampusX, Video 3 (July 2025, Hindi) | YouTube video | [youtu.be/31qyMKNB2RA](https://youtu.be/31qyMKNB2RA) | 10 |
| Writing effective tools for agents — with agents (Anthropic, Ken A and colleagues, Sep 2025) | Blog / engineering article | [anthropic.com](https://www.anthropic.com/research/writing-tools-for-agents) | 11 (plus cross-links in 03, 06) |
| Zero to One: Learning Agentic Patterns (Philipp Schmid, May 2025) | Blog | [philschmid.de](https://www.philschmid.de/agentic-pattern) | Merged into 02 (plus additions in 01, 06) |
| A Practical Guide to Building Agents (OpenAI) | PDF guide | [cdn.openai.com](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) | 12 (plus merges into 01, 02, 03, 04, 06, 10, 11) |
| Designing agentic loops (Simon Willison, Sep 2025) | Blog | [simonwillison.net](https://simonwillison.net/2025/Sep/30/designing-agentic-loops/) | 13 |
| LangGraph Core Concepts — CampusX, Video 4 (Hindi) | YouTube video + code | [youtu.be/D5KhiCDM9XQ](https://youtu.be/D5KhiCDM9XQ) | 14 |
| Sequential Workflows in LangGraph — CampusX, Video 5 (Hindi) | YouTube video + code | [youtu.be/bAWujyAl1Kk](https://youtu.be/bAWujyAl1Kk) | 14 |
| Parallel Workflows in LangGraph — CampusX, Video 6 (Hindi) | YouTube video + code | [youtu.be/O6ryuSpqdOw](https://youtu.be/O6ryuSpqdOw) | 14 |
| Conditional Workflows in LangGraph — CampusX, Video 7 (Hindi) | YouTube video + code | [youtu.be/I-dvZqTz-Wc](https://youtu.be/I-dvZqTz-Wc) | 14 |
| Iterative Workflows in LangGraph — CampusX, Video 8 (Hindi) | YouTube video + code | [youtu.be/7CbSqrovcsE](https://youtu.be/7CbSqrovcsE) | 14 |
| Tools in LangGraph — CampusX, same playlist (Hindi) | YouTube video + code | [youtu.be/_UuUigoM9MA](https://youtu.be/_UuUigoM9MA) | 14 (plus merge into 11) |
| LangGraph: Intro — LangChain, *LangGraph (Python)* playlist (Jan 2024) | YouTube video | [youtu.be/5h-JBkySK34](https://youtu.be/5h-JBkySK34) | Merged into 14 |
| LangGraph: Agent Executor — LangChain, *LangGraph (Python)* playlist (early 2024) | YouTube video | [youtu.be/9dXp5q3OFdQ](https://youtu.be/9dXp5q3OFdQ) | Merged into 14 |
| LangGraph: Chat Agent Executor — LangChain, *LangGraph (Python)* playlist (early 2024) | YouTube video | [youtu.be/Un-88uJKdiU](https://youtu.be/Un-88uJKdiU) | Merged into 14 |
| LangGraph: Human-in-the-Loop — LangChain, *LangGraph (Python)* playlist (early 2024) | YouTube video | [youtu.be/9H4gwJGgvfg](https://youtu.be/9H4gwJGgvfg) | 15 |
| LangGraph: Dynamically Returning a Tool Output Directly — LangChain, *LangGraph (Python)* playlist (early 2024) | YouTube video | [youtu.be/rabXcLaAlqE](https://youtu.be/rabXcLaAlqE) | Merged into 14 |
| LangGraph: Respond in a Specific Format — LangChain, *LangGraph (Python)* playlist (early 2024) | YouTube video | [youtu.be/P1aDaYkZzNg](https://youtu.be/P1aDaYkZzNg) | Merged into 14 |
| LangGraph: Managing Agent Steps — LangChain, *LangGraph (Python)* playlist (early 2024) | YouTube video | [youtu.be/xJ6ipunO16E](https://youtu.be/xJ6ipunO16E) | Merged into 14 |
| LangGraph: Force-Calling a Tool — LangChain, *LangGraph (Python)* playlist (early 2024) | YouTube video | [youtu.be/o5Hw9V5ntxw](https://youtu.be/o5Hw9V5ntxw) | Merged into 14 |
| LangGraph: Multi-Agent Workflows — LangChain, *LangGraph (Python)* playlist (Jan 2024) | YouTube video | [youtu.be/hvAPnpSfSGo](https://youtu.be/hvAPnpSfSGo) | Merged into 02 |
| LangGraph: Persistence — LangChain, *LangGraph (Python)* playlist (early 2024) | YouTube video | [youtu.be/YE6A5d8kNp4](https://youtu.be/YE6A5d8kNp4) | 15 |
| WebVoyager — LangChain, *LangGraph (Python)* playlist (Feb 2024) | YouTube video | [youtu.be/ylrew7qb8sQ](https://youtu.be/ylrew7qb8sQ) | Merged into 07 |
| LangGraph: Self-RAG and CRAG — LangChain, *LangGraph (Python)* playlist (Feb 2024) | YouTube video | [youtu.be/pbAd8O1Lvm4](https://youtu.be/pbAd8O1Lvm4) | 17 |
| LangGraph: Planning Agents — LangChain, *LangGraph (Python)* playlist (Feb 2024) | YouTube video | [youtu.be/uRya4zRrRx4](https://youtu.be/uRya4zRrRx4) | Merged into 04 |
| Reflection Agents — LangChain, *LangGraph (Python)* playlist (Feb 2024) | YouTube video | [youtu.be/v5ymBTXNqtk](https://youtu.be/v5ymBTXNqtk) | Merged into 04 |
| STORM: Wikipedia-style articles — LangChain, *LangGraph (Python)* playlist (Mar 2024) | YouTube video | [youtu.be/1uUORSZwTz4](https://youtu.be/1uUORSZwTz4) | Merged into 07 |
| Computing Olympiad Agents — LangChain, *LangGraph (Python)* playlist (Apr 2024) | YouTube video | [youtu.be/UqYzzjTmKj8](https://youtu.be/UqYzzjTmKj8) | Merged into 07 (plus 15) |
| Customer Support Bot — LangChain, *LangGraph (Python)* playlist (May 2024) | YouTube video | [youtu.be/b3XsvoFWp4c](https://youtu.be/b3XsvoFWp4c) | 16 (plus 15) |
| MemGPT Discord Agent in LangGraph Cloud — LangChain, *LangGraph (Python)* playlist (Jul 2024) | YouTube video | [youtu.be/ORAecR4hXsQ](https://youtu.be/ORAecR4hXsQ) | Merged into 05 |
| Smarter Memory with Semantic Search in LangGraph — LangChain, *LangGraph (Python)* playlist (Dec 2024) | YouTube video | [youtu.be/HfJ4h380J_U](https://youtu.be/HfJ4h380J_U) | 15 (plus 05) |
| Smarter LangGraph Memory Agents with Semantic Search — LangChain, *LangGraph (Python)* playlist (Dec 2024) | YouTube video | [youtu.be/-BKqJim5o-0](https://youtu.be/-BKqJim5o-0) | 15 (plus 05) |
| Custom Authentication — LangChain, *LangGraph (Python)* playlist (Dec 2024) | YouTube video | [youtu.be/g7s_6t5Jm4I](https://youtu.be/g7s_6t5Jm4I) | Merged into 12 |
| Functional API Overview — LangChain, *LangGraph (Python)* playlist (Jan 2025) | YouTube video | [youtu.be/NXhyWJozM8A](https://youtu.be/NXhyWJozM8A) | 15 |
| LangChain Academy: *Introduction to LangGraph* (version of Nov 2026; focus on Modules 2, 3 and 5: state, memory, checkpointing, human-in-the-loop). Notebooks read, videos not watched | Code repository | [github.com](https://github.com/langchain-ai/langchain-academy) | 18, 19 (plus merges into 14, 15) |
| LangGraph overview (LangChain docs, read Dec 2026) | Docs page | [docs.langchain.com](https://docs.langchain.com/oss/python/langgraph/overview) | Merged into 10 |
| Hugging Face Agents Course — Unit 2: Agentic Frameworks (all lesson pages; quizzes skimmed) | Online course unit | [huggingface.co](https://huggingface.co/learn/agents-course/unit2/introduction) | 20 (plus merge into 17) |
| Persistence in LangGraph / Time Travel — CampusX (Jul 2025, Hindi) † | YouTube video + code | [youtu.be/_IPP7_Bi8uA](https://youtu.be/_IPP7_Bi8uA) | Merged into 15 |
| Streaming in LangGraph — CampusX (Aug 2025, Hindi) † | YouTube video + code | [youtu.be/D1PcZaeQ2eg](https://youtu.be/D1PcZaeQ2eg) | 21 |
| LangGraph + SQLite: Chatbot with Database Integration — CampusX (Aug 2025, Hindi) † | YouTube video + code | [youtu.be/c6a47iX5JkU](https://youtu.be/c6a47iX5JkU) | 21 |
| Human in the loop (HITL) using LangGraph — CampusX (Dec 2025, Hindi) † | YouTube video + code | [youtu.be/xxqZzVZ4gE0](https://youtu.be/xxqZzVZ4gE0) | Merged into 15 |
| How To Implement Short Term Memory Using LangGraph — CampusX (Jan 2026, Hindi) † | YouTube video + code | [youtu.be/FSBkTI1QuvY](https://youtu.be/FSBkTI1QuvY) | Merged into 15, 18 |
| Long Term Memory in LangGraph — CampusX (Jan 2026, Hindi) † | YouTube video + code | [youtu.be/KrXBcokM3Tc](https://youtu.be/KrXBcokM3Tc) | Merged into 19 (plus 05, 15) |

> † **Code only, transcript still missing.** The captions couldn't be opened (December 2026). The notes use these videos' code, descriptions and chapter lists. Explanations that are only *spoken* are not covered. If you paste a transcript, the gaps can be filled.

> Two videos in the LangChain playlist (positions 16 and 20) are **private**, so they are not covered.

## What to learn next

- **Finish the hands-on lab:** turn the one-cycle agent in [09](09-build-your-first-agent.md) into a full loop (parse JSON → look up the tool → run it → repeat until `Final Answer:`), and add your own tools to the `smolagents` template.
- **Continue the Hugging Face Agents Course:** Bonus Unit 1 covers fine-tuning an LLM for function calling, and Bonus Unit 2 covers observability and evaluation.
- **Try the frameworks with your own files:** run the LlamaIndex code in [20](20-smolagents-and-llamaindex.md) (it wasn't run for these notes), then build the same small agent in smolagents.
- **Practice tool design:** finish the error-message exercise in [11](11-writing-effective-tools.md), add a tool of your own to the chatbot in [14](14-langgraph-control-flow.md), then run Anthropic's [tool evaluation cookbook](https://platform.claude.com/cookbook/tool-evaluation-tool-evaluation) on your own tools.
- **Continue the CampusX playlist:** persistence, streaming, SQLite, HITL, and short- and long-term memory are now covered from their code ([15](15-langgraph-persistence-and-human-approval.md), [18](18-langgraph-state-and-messages.md), [19](19-long-term-memory-agent.md), [21](21-chatbot-app-with-streaming-and-sqlite.md)). Next are LangSmith, MCP, RAG and subgraphs. **LangSmith and MCP** will be the newest parts.
- **Practice the four control flows:** do the exercises at the end of [14](14-langgraph-control-flow.md) (roadmap Days 3–4). Then turn the joke example in [18](18-langgraph-state-and-messages.md) into an **orchestrator-workers** agent ([02](02-workflow-patterns.md)) for a task of your own.
- **Memory in practice:** run the to-do assistant in [19](19-long-term-memory-agent.md) with a real model and a database-backed store, and add the separate work and home lists.
- **RAG in practice** (roadmap Days 8–9): replace the stand-ins in [17](17-self-correcting-rag.md) with a real vector database and web search. Then study **Self-RAG**, which the video names but doesn't explain.
- **MCP** in depth (roadmap Days 10–11). It was only mentioned briefly here.
- **Multi-agent architectures in depth:** [02](02-workflow-patterns.md) introduces the main designs and [16](16-customer-support-agent.md) builds one. Next, study sub-agents, routers and handoffs, and when to use each (LangChain's *Choosing the right multi-agent architecture*; roadmap Day 12).
- **Practice a safe loop:** run a coding agent in a container on a small problem with tests ([13](13-designing-agentic-loops.md)), and add a risk rating to each tool you build ([12](12-guardrails-and-human-oversight.md)).
- **Hands-on evals:** build a small offline eval set and a calibrated LLM judge ([08](08-agent-failure-modes-and-evaluation.md)). Observability tooling is on roadmap Day 13.
- **Updates since 2023:** context engineering (roadmap Day 13) covers how the "finite context" challenge from [07](07-agent-case-studies-and-challenges.md) is handled now.
