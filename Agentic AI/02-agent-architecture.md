# Agent Architecture: The Parts of an Agent

> **In one line:** An LLM agent is a "brain" (the LLM) with **planning**, **memory** and **tools** around it, plus the software and rules that keep it on track.
>
> **Level:** Beginner · **Read first:** [01](01-workflows-vs-agents.md)

## The problem

[01](01-workflows-vs-agents.md) described the *augmented LLM* (LLM + retrieval + tools + memory). Lilian Weng's article gives the classic, more detailed map of what's inside an autonomous agent.[^weng-2023-agents] (§Agent System Overview) Knowing the three parts helps you:

- Read research papers and agent frameworks, which mostly use this vocabulary.
- Find which part is failing when an agent goes wrong: bad plan, lost memory or broken tool call?

The article treats the LLM as a possible **"general problem solver"**, not just a text writer. Projects such as **AutoGPT**, **GPT-Engineer** and **BabyAGI** were early demos of this idea.[^weng-2023-agents]

## Core concepts

### The big picture: the LLM is the brain

- **Analogy:** A project manager (the brain) with a **to-do list and a habit of reviewing their own work** (planning), a **notepad and a filing cabinet** (memory), and a **phone and computer** for outside help (tools).

```mermaid
flowchart TB
    Agent((LLM<br/>the brain))
    Agent --- P[Planning]
    Agent --- M[Memory]
    Agent --- T[Tool use]
    P --- P1[Subgoal decomposition]
    P --- P2[Reflection & refinement]
    M --- M1[Short-term memory<br/>= in-context learning]
    M --- M2[Long-term memory<br/>= external vector store]
    T --- T1[Calculator, search, code runner,<br/>calendar, other APIs...]
    Agent -->|Action| Env[Environment]
```

Adapted from: [^weng-2023-agents] (§Agent System Overview)

| Component | What it does | Covered in |
|---|---|---|
| **Planning** | **Subgoals and decomposition:** split a big task into smaller, manageable steps. **Reflection and refinement:** criticize its own past actions, learn from mistakes and improve. | [09](09-planning.md), [10](10-reflection.md) |
| **Memory** | **Short-term:** what fits in the current prompt (**in-context learning**, meaning learning from information placed in the prompt). **Long-term:** keep and recall information over long periods, often using an external **vector store** with fast retrieval. | [07](07-agent-memory.md) |
| **Tool use** | Call outside APIs to get what the model's **weights** (its learned knowledge, fixed after training) don't have: current information, code execution, private data sources. | [04](04-agent-tool-use.md) |

Source: [^weng-2023-agents] (§Agent System Overview)

**A newer version of the same map (LangChain, 2026).** "An AI agent is a large language model **running in a loop**." At each turn it **reads the current state, picks an action, calls a tool, observes the result, updates its memory and decides whether to continue**.[^ou-2026-agents] (§Inside the agent loop) Running this loop is how the model comes to own the control flow.[^ou-2026-agents] (§Inside the agent loop) LangChain names **four** parts. It makes the **loop** its own part, where Weng's map has planning:

| Component | What it does | Examples |
|---|---|---|
| **Model** | Decides the next action given the current state | A frontier LLM with strong reasoning, tool calling and instruction following |
| **Tools** | Retrieve information and take actions in outside systems | APIs, databases, code execution, retrieval, **other agents**, MCP servers |
| **Memory** | Keeps context across turns and tasks | Conversation history, long-term state stores, **editable instruction files** |
| **Loop** | Runs perceive → reason → act → observe → update | **ReAct, Reflexion, plan-and-execute, orchestrator-worker** patterns ([03](03-agent-loop.md), [08](08-workflow-patterns.md), [09](09-planning.md), [10](10-reflection.md)) |

Source: [^ou-2026-agents] (§Inside the agent loop)

**A beginner's five-part version (CampusX, 2025).** This one is aimed at people *building* LLM agents. It splits the "loop" into the software that runs it (the **orchestrator**) and the human checkpoint (the **supervisor**):[^campusx-2025-agentic] (51:53)

| Component | What it does | Analogy | Hiring-agent example |
|---|---|---|---|
| **Brain** (the LLM) | Understands the goal, **plans** (breaks it into sub-goals), **reasons** while planning and executing, **selects tools**, and talks to the human in natural language. It does most of the heavy lifting. | The backbone | Turns "hire a backend engineer" into a step-by-step plan |
| **Orchestrator** | **Executes the plan**: **task sequencing** (what order), **conditional routing** (step 2's result decides between step 3 and step 4), **retry logic** (LinkedIn is down → try again later), **looping/iteration** and **delegation** (give this step to the LLM or to a human?). You build it with framework classes in **LangGraph**, **CrewAI** or **AutoGen**. | The nervous system, or the project manager | Runs "post → wait → check count → maybe revise" in the right order |
| **Tools** | How it **interacts with the outside world**: API calls, database changes, sending mail. A **RAG knowledge base** counts as a tool too, because it retrieves factual, domain-specific information to **ground** (base on real facts) the answers. | Hands and legs | LinkedIn API, resume parser, calendar, mail, HRMS, company docs |
| **Memory** | **Short-term:** this session's messages, tool calls and immediate decisions. **Long-term:** high-level goals, past interactions, user preferences, decisions across sessions. Also **state tracking**: what's done and what's left. | A notepad plus a diary | "JD posted, 8 applied" (short-term). "Company prefers remote hires" (long-term). |
| **Supervisor** | Puts **human-in-the-loop** into practice: asks for **approval** before high-risk actions, **enforces guardrails** and **escalates edge cases** | A manager who signs off on big decisions | Rule: "only IIT/NIT graduates". It flags an excellent non-IIT/NIT resume for a human to look at instead of silently rejecting it. |

Source: [^campusx-2025-agentic] (52:40–58:31)

**OpenAI's three-part version.** Its guide keeps it shortest: **model + tools + instructions**. The new part is **instructions**: clear written guidelines for how the agent should behave.[^openai-nd-agents] (p. 7) This example is adapted from the guide:[^openai-nd-agents] (p. 7)

```python
weather_agent = Agent(                        # OpenAI Agents SDK
    name="Weather agent",
    instructions="You are a helpful agent who can talk to users about the weather.",
    tools=[get_weather],
)
```

**Choosing the model** (OpenAI's guide). Not every step needs the smartest model. Sorting requests by type is easy. Deciding on a refund is hard.[^openai-nd-agents] (p. 8)

1. Set up **evals** to measure performance ([20](20-agent-failure-modes-and-evaluation.md)).
2. Build the first version with the **most capable model** everywhere, to reach your accuracy target.
3. **Swap in smaller models** where results stay good enough. This saves money and time.[^openai-nd-agents] (p. 8)

- **Analogy:** Cook a dish with the best ingredients first. Once you know how it should taste, find out which cheaper ones nobody notices.
- **Why this order?** If you start small and it fails, you can't tell whether the model or the design is the problem.[^openai-nd-agents] (p. 8)

**Writing good instructions** (OpenAI's guide):

| Practice | Why | Example |
|---|---|---|
| **Start from existing documents** | Support scripts and policies already describe the work | One help-center article → one routine (a set of steps) |
| **Break tasks into small steps** | Less room for confusion | "1. Ask for the order number. 2. Look up the order." |
| **Make each step a clear action** | Less guessing | "Call the orders API", not "check the order" |
| **Cover edge cases** | Real users give incomplete or surprising input | "If the user has no order number, ask for their email." |

Source: [^openai-nd-agents] (p. 11)

- **LLMs can write the first draft.** The guide suggests asking a strong model to turn a help document into a **clear numbered list of directions for an agent, with no ambiguity**.[^openai-nd-agents] (p. 12)
- **Use one template, not many prompts.** Write one base prompt with **variables** and fill them in for each case: `You are a call center agent. You are talking to {{user_first_name}}, a member for {{user_tenure}}.` A new use case then needs new values, not a new prompt.[^openai-nd-agents] (p. 15)

*Going deeper,* each part splits further. For example, the brain can contain a **planner** (proposes plans) and an **evaluator** (scores them). [09](09-planning.md) covers planning. [11](11-langchain-vs-langgraph.md) shows how LangGraph acts as the orchestrator.

### What defines an agent: its environment and its actions

Chip Huyen goes back to the classic AI textbook *Artificial Intelligence: A Modern Approach* (Russell & Norvig, 1995). It defines an agent as "anything that can be viewed as perceiving its environment through sensors and acting upon that environment through actuators": Russell & Norvig (1995), as cited in Huyen.[^huyen-2025-agents] (§Agent Overview) So an agent is described by two things:

| | Meaning | Examples |
|---|---|---|
| **Environment** | The world it works in, set by the use case | A game (Minecraft, Go, Dota); the internet (for a web scraper); roads (for a self-driving car) |
| **Actions** | What it can do there. **Tools expand this set.** | Search the web, run Python, generate images |

Source: [^huyen-2025-agents] (§Agent Overview)

The two limit each other:

- The **environment decides which tools make sense**. In chess, the only possible actions are legal chess moves.
- The **tools limit which environments the agent can work in**. A robot that can only swim is stuck in water.[^huyen-2025-agents] (§Agent Overview)
- **Analogy:** A plumber's environment is pipes and buildings. Their actions depend on their toolbox: without a wrench, they can't do much.
- **Technical example:** **SWE-agent** (a coding agent built on GPT-4). Its environment is a **computer with a terminal and file system**. Its actions are **navigate the repo, search files, view files and edit lines**.[^huyen-2025-agents] (§Agent Overview)

By this broad definition, many everyday AI apps are agents. **ChatGPT** is an agent (web search, Python, image generation). A **RAG system** (Retrieval-Augmented Generation: the model looks things up before answering) is an agent too, with retrievers and SQL executors as its tools.[^huyen-2025-agents] (§Agent Overview)

**Walkthrough: a simple agent with three actions** (response generation, SQL query generation, SQL query execution). Task: *"Project the sales revenue for Fruity Fedora over the next three months."*[^huyen-2025-agents] (§Agent Overview)

1. **Reason:** to predict future sales, I first need the last five years of sales.
2. Generate an SQL query for those numbers, then **execute** it.
3. **Reason about the output:** the numbers aren't enough (some values are missing). I also need past marketing campaigns.
4. Generate and execute queries for the marketing campaigns.
5. **Reason:** this is enough. Generate the projection.
6. **Reason:** the task is done.

Many-step tasks also cost **time and money**. A common complaint is that agents only burn through API credits. But if they really work on their own, they save human time, which can make the cost worth it.[^huyen-2025-agents] (§Agent Overview)

> **Bottom line (Huyen):** an agent's success depends on two things: **its tools** (see [04](04-agent-tool-use.md)) and **the strength of its AI planner** ([09](09-planning.md)).[^huyen-2025-agents] (§Agent Overview)

## Playbook checklist

- [ ] Draw your agent on this map: model, instructions, tools, memory, planning, loop, supervisor. A missing part should be a choice, not an accident.
- [ ] List its **environment** and its **actions**. Give it only tools that make sense there.
- [ ] Set up evals, build with the **most capable model**, then swap in smaller ones where quality holds.[^openai-nd-agents] (p. 8)
- [ ] Write instructions from your existing documents: small steps, clear actions, edge cases covered.[^openai-nd-agents] (p. 11)
- [ ] When it fails, name the failing part first: bad plan, lost memory or broken tool call.

## Sources

[^campusx-2025-agentic]: CampusX. "[What is Agentic AI? \| Agentic AI using LangGraph \| Video 2 \| CampusX](https://youtu.be/GWnSsjT4V68)." CampusX, 2025-06-27. Video.
[^huyen-2025-agents]: Chip Huyen. "[Agents](https://huyenchip.com/2025/01/07/agents.html)." huyenchip.com, 2025-01-07. Accessed 2026-12-22.
[^openai-nd-agents]: OpenAI. "[A Practical Guide to Building Agents](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)." OpenAI, n.d. Accessed 2026-12-22.
[^ou-2026-agents]: Jess Ou. "[What is an AI agent?](https://www.langchain.com/blog/what-is-an-agent)." LangChain Blog, 2026-07-31. Accessed 2026-12-22.
[^weng-2023-agents]: Lilian Weng. "[LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)." Lil'Log, 2023-06-23. Accessed 2026-12-22.
