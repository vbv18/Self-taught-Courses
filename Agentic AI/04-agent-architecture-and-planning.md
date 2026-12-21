# Agent Architecture and Planning

> **In one line:** An LLM agent is a "brain" (the LLM) with three parts around it: **planning** (breaking work into steps and learning from mistakes), **memory** (short- and long-term) and **tool use** (calling outside APIs). This note gives the overview and then goes deep on planning.

*Before this note:* [01 — Workflows vs. Agents](01-workflows-vs-agents.md) and [03 — Autonomous Agents and Tool Design](03-autonomous-agents-and-tool-design.md).
*Next:* [05 — Agent Memory](05-agent-memory.md), [06 — Tool Use](06-agent-tool-use.md), [07 — Case Studies and Challenges](07-agent-case-studies-and-challenges.md).

## Why it matters

Note 01 described the *augmented LLM* (LLM + retrieval + tools + memory). Lilian Weng's article gives the classic, more detailed map of what's inside an autonomous agent. Knowing the three parts helps you:

- Read research papers and agent frameworks, which mostly use this vocabulary.
- Find which part is failing when an agent goes wrong: bad plan, lost memory or broken tool call?

The article treats the LLM as a possible **"general problem solver"**, not just a text writer. Projects such as **AutoGPT**, **GPT-Engineer** and **BabyAGI** were early demos of this idea.

## Core concepts

### 1. The big picture: the LLM is the brain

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

| Component | What it does | Covered in |
|---|---|---|
| **Planning** | **Subgoals and decomposition:** split a big task into smaller, manageable steps. **Reflection and refinement:** criticize its own past actions, learn from mistakes and improve. | This note |
| **Memory** | **Short-term:** what fits in the current prompt (**in-context learning**, meaning learning from information placed in the prompt). **Long-term:** keep and recall information over long periods, often using an external **vector store** with fast retrieval. | [05](05-agent-memory.md) |
| **Tool use** | Call outside APIs to get what the model's **weights** (its learned knowledge, fixed after training) don't have: current information, code execution, private data sources. | [06](06-agent-tool-use.md) |

**A newer version of the same map (LangChain, 2026).** "An AI agent is a large language model **running in a loop**." At each turn it **reads the current state, picks an action, calls a tool, observes the result, updates its memory and decides whether to continue**. Running this loop is how the model comes to own the control flow. LangChain names **four** parts. It makes the **loop** its own part, where Weng's map has planning:

| Component | What it does | Examples |
|---|---|---|
| **Model** | Decides the next action given the current state | A frontier LLM with strong reasoning, tool calling and instruction following |
| **Tools** | Retrieve information and take actions in outside systems | APIs, databases, code execution, retrieval, **other agents**, MCP servers |
| **Memory** | Keeps context across turns and tasks | Conversation history, long-term state stores, **editable instruction files** |
| **Loop** | Runs perceive → reason → act → observe → update | **ReAct, Reflexion, plan-and-execute, orchestrator-worker** patterns (this note and [02](02-workflow-patterns.md)) |

**A beginner's five-part version (CampusX, 2025).** This one is aimed at people *building* LLM agents. It splits the "loop" into the software that runs it (the **orchestrator**) and the human checkpoint (the **supervisor**):

| Component | What it does | Analogy | Hiring-agent example |
|---|---|---|---|
| **Brain** (the LLM) | Understands the goal, **plans** (breaks it into sub-goals), **reasons** while planning and executing, **selects tools**, and talks to the human in natural language. It does most of the heavy lifting. | The backbone | Turns "hire a backend engineer" into a step-by-step plan |
| **Orchestrator** | **Executes the plan**: **task sequencing** (what order), **conditional routing** (step 2's result decides between step 3 and step 4), **retry logic** (LinkedIn is down → try again later), **looping/iteration** and **delegation** (give this step to the LLM or to a human?). You build it with framework classes in **LangGraph**, **CrewAI** or **AutoGen**. | The nervous system, or the project manager | Runs "post → wait → check count → maybe revise" in the right order |
| **Tools** | How it **interacts with the outside world**: API calls, database changes, sending mail. A **RAG knowledge base** counts as a tool too, because it retrieves factual, domain-specific information to **ground** (base on real facts) the answers. | Hands and legs | LinkedIn API, resume parser, calendar, mail, HRMS, company docs |
| **Memory** | **Short-term:** this session's messages, tool calls and immediate decisions. **Long-term:** high-level goals, past interactions, user preferences, decisions across sessions. Also **state tracking**: what's done and what's left. | A notepad plus a diary | "JD posted, 8 applied" (short-term). "Company prefers remote hires" (long-term). |
| **Supervisor** | Puts **human-in-the-loop** into practice: asks for **approval** before high-risk actions, **enforces guardrails** and **escalates edge cases** | A manager who signs off on big decisions | Rule: "only IIT/NIT graduates". It flags an excellent non-IIT/NIT resume for a human to look at instead of silently rejecting it. |

**OpenAI's three-part version.** Its guide keeps it shortest: **model + tools + instructions**. The new part is **instructions**: clear written guidelines for how the agent should behave.

```python
weather_agent = Agent(                        # OpenAI Agents SDK
    name="Weather agent",
    instructions="You are a helpful agent who can talk to users about the weather.",
    tools=[get_weather],
)
```

**Choosing the model** (OpenAI's guide). Not every step needs the smartest model. Sorting requests by type is easy. Deciding on a refund is hard.

1. Set up **evals** to measure performance ([08](08-agent-failure-modes-and-evaluation.md)).
2. Build the first version with the **most capable model** everywhere, to reach your accuracy target.
3. **Swap in smaller models** where results stay good enough. This saves money and time.

- **Analogy:** Cook a dish with the best ingredients first. Once you know how it should taste, find out which cheaper ones nobody notices.
- **Why this order?** If you start small and it fails, you can't tell whether the model or the design is the problem.

**Writing good instructions** (OpenAI's guide):

| Practice | Why | Example |
|---|---|---|
| **Start from existing documents** | Support scripts and policies already describe the work | One help-center article → one routine (a set of steps) |
| **Break tasks into small steps** | Less room for confusion | "1. Ask for the order number. 2. Look up the order." |
| **Make each step a clear action** | Less guessing | "Call the orders API", not "check the order" |
| **Cover edge cases** | Real users give incomplete or surprising input | "If the user has no order number, ask for their email." |

- **LLMs can write the first draft.** The guide suggests asking a strong model to turn a help document into a **clear numbered list of directions for an agent, with no ambiguity**.
- **Use one template, not many prompts.** Write one base prompt with **variables** and fill them in for each case: `You are a call center agent. You are talking to {{user_first_name}}, a member for {{user_tenure}}.` A new use case then needs new values, not a new prompt.

*Going deeper,* each part splits further. For example, the brain can contain a **planner** (proposes plans) and an **evaluator** (scores them). The next sections cover planning and reasoning. [10](10-langchain-vs-langgraph.md) shows how LangGraph acts as the orchestrator.

### 2. What defines an agent: its environment and its actions

Chip Huyen goes back to the classic AI textbook *Artificial Intelligence: A Modern Approach* (Russell & Norvig, 1995). It defines an agent as "anything that can be viewed as perceiving its environment through sensors and acting upon that environment through actuators." So an agent is described by two things:

| | Meaning | Examples |
|---|---|---|
| **Environment** | The world it works in, set by the use case | A game (Minecraft, Go, Dota); the internet (for a web scraper); roads (for a self-driving car) |
| **Actions** | What it can do there. **Tools expand this set.** | Search the web, run Python, generate images |

The two limit each other:

- The **environment decides which tools make sense**. In chess, the only possible actions are legal chess moves.
- The **tools limit which environments the agent can work in**. A robot that can only swim is stuck in water.
- **Analogy:** A plumber's environment is pipes and buildings. Their actions depend on their toolbox: without a wrench, they can't do much.
- **Technical example:** **SWE-agent** (a coding agent built on GPT-4). Its environment is a **computer with a terminal and file system**. Its actions are **navigate the repo, search files, view files and edit lines**.

By this broad definition, many everyday AI apps are agents. **ChatGPT** is an agent (web search, Python, image generation). A **RAG system** (Retrieval-Augmented Generation: the model looks things up before answering) is an agent too, with retrievers and SQL executors as its tools.

**Walkthrough: a simple agent with three actions** (response generation, SQL query generation, SQL query execution). Task: *"Project the sales revenue for Fruity Fedora over the next three months."*

1. **Reason:** to predict future sales, I first need the last five years of sales.
2. Generate an SQL query for those numbers, then **execute** it.
3. **Reason about the output:** the numbers aren't enough (some values are missing). I also need past marketing campaigns.
4. Generate and execute queries for the marketing campaigns.
5. **Reason:** this is enough. Generate the projection.
6. **Reason:** the task is done.

**Why agents need stronger models than simple apps:**

- **Compound mistakes:** each step can go wrong, and the errors multiply. At **95% accuracy per step**, 10 steps succeed only about **60%** of the time, and 100 steps only about **0.6%**.
- **Higher stakes:** with tools, agents can do more impactful things, so failures can be more serious.

```python
print(0.95 ** 10)    # ≈ 0.60 -> 60% chance all 10 steps go right
print(0.95 ** 100)   # ≈ 0.006 -> 0.6% chance all 100 steps go right
```

Many-step tasks also cost **time and money**. A common complaint is that agents "burn through API credits". But if they really work on their own, they save human time, which can make the cost worth it.

> **Bottom line (Huyen):** an agent's success depends on two things: **its tools** (see [06](06-agent-tool-use.md)) and **the strength of its AI planner** (the rest of this note).

### 3. Planning: what it is and how the process works

A **task** has a **goal** and **constraints**. For example: *"Plan a two-week trip from San Francisco to India with a $5,000 budget."* The goal is the two-week trip. The constraint is the budget.

A **plan** is a roadmap of the steps needed to finish a task. Good planning means **understanding the task, considering different options and choosing the most promising one**.

**Not all correct plans are equally good.** Query: *"How many companies without revenue have raised at least $1 billion?"*

- Option 1: find all companies without revenue, then filter by amount raised.
- Option 2: find all companies that raised ≥ $1 billion, then filter by revenue. ✅ **More efficient**, because there are far fewer companies that raised $1B than companies without revenue.

#### Separate planning from execution

You *could* plan and execute in one prompt ("think step by step, then do it"). But what if the model makes a 1,000-step plan that doesn't even reach the goal? Without oversight, it could run for hours and waste money.

The fix is to **decouple planning from execution**: first generate a plan, **validate** it, and only then execute it.

- **Validate with heuristics** (simple rules):
  - Remove plans with **invalid actions**. For example, the plan needs Google Search but the agent has no Google Search tool.
  - Remove plans with **more than X steps**.
- **Validate with AI judges:** ask a model whether the plan looks reasonable or how to improve it.
- If the plan is bad, generate a new one. If it's good, execute it. Tool steps are run through **function calling** ([06](06-agent-tool-use.md)), and their **outputs are evaluated** too.
- A plan doesn't have to cover the whole task. It can be a **small plan for one subtask**.

```mermaid
flowchart LR
    T([Task]) --> G[Plan generator]
    G --> V{Plan validator<br/>heuristics or AI judge}
    V -->|Bad plan| G
    V -->|Good plan| E[Executor<br/>function calls]
    E --> R{Evaluate outcome:<br/>goal reached?}
    R -->|No| G
    R -->|Yes| Done([Answer])
```

- **Analogy:** An architect draws plans, a building inspector approves them, and only then does the construction crew start.
- **"Most agents are multi-agent":** with a generator, a validator and an executor, you can see each part as its own agent. So most real agent systems are **multi-agent systems**.
- **Speed-up:** generate **several plans in parallel** and let the evaluator pick the best. This is another **latency vs. cost** trade-off.

#### Understand the intent first

An **intent classifier** figures out what the user is really trying to do. This can be a separate prompt or a trained classification model, and it can count as another agent in the system. Knowing the intent helps pick the right tools:

- A billing question → a tool that retrieves recent payments.
- "How do I reset my password?" → documentation retrieval.

**Tip:** let the classifier label out-of-scope requests as **IRRELEVANT**, so the agent politely declines instead of wasting compute (FLOPs: the number of computer calculations) on impossible tasks.

#### Humans in the loop

Humans can help at **any stage**:

- A human expert can **provide, validate or partly execute** a plan. For example, they can give a high-level plan for the agent to expand.
- For **risky operations** (updating a database, merging code), the system can **ask for explicit human approval** first, or leave those steps to humans. To do this, you must **define how much automation is allowed for each action**.

#### The four processes in solving a task

1. **Plan generation:** make a plan, a sequence of manageable actions. This is **task decomposition**.
2. **Reflection and error correction:** evaluate the plan. If it's bad, make a new one.
3. **Execution:** carry out the plan's actions, often by calling functions.
4. **Reflection and error correction:** check the results. Has the goal been reached? Fix mistakes, and re-plan if needed.

Reflection is **optional, but it greatly improves performance**. You've already seen simple versions: "think step by step" asks for decomposition, and "verify your answer is correct" asks for reflection.

#### Planning as a search: candidate plans → evaluate → select

CampusX describes the same idea in three steps. Its framing: an agent works in **two stages, planning then execution**, and repeats them **in a loop**. If step 4 of the plan turns out to be impossible midway, it goes back, re-plans and executes the new plan, until the goal is reached.

**Planning is a search problem.** There's a **start state** ("we need a backend engineer") and a **goal state** ("we hired one"), and many possible paths between them. The agent must find the best path for *this* company.

1. **Generate several candidate plans.**
   - *Plan A:* write a JD, post it on LinkedIn, GitHub Jobs and similar job sites, and promote it.
   - *Plan B:* skip job sites. Run an internal **referral** drive, or use a **hiring agency**.
2. **Evaluate them** against these criteria:

| Criterion | Question | Example |
|---|---|---|
| **Efficiency** | Which is faster? | |
| **Tool availability** | Do I have the tools each step needs? | A plan with a Google Search step is rejected if there's no search tool. (Huyen's "invalid actions" check above.) |
| **Cost** | Which fits the budget? | A tight budget rules out the agency route. |
| **Risk** | Which is more likely to fail? | |
| **Alignment with constraints** | Does it fit the goal's constraints? | Remote hiring: LinkedIn probably reaches more remote candidates than internal referrals. |

3. **Select the best plan**, either by asking a **human in the loop** ("I made two plans, which do you prefer?") or with a **pre-programmed policy**.

#### Reasoning: needed while planning *and* while executing

**Reasoning** is the thinking process by which an agent **interprets information, draws conclusions and makes decisions**.

- **Analogy (from the video):** your phone gets stolen. You **interpret** what happened ("my phone is gone"). You **draw a conclusion** ("the thief could misuse my number"). You **make a decision** ("call the carrier and block the SIM"). An agent does the same with feedback from its environment.

| Stage | Where reasoning is needed | Hiring example |
|---|---|---|
| **Planning** | **Goal decomposition:** which steps achieve the goal? | "Hire an engineer" → JD, post, screen, ... |
| | **Tool selection:** which tool fits each step? | "Find the salary for 2–4 years of experience" → use web search |
| | **Resource estimation:** time, dependencies, risks | |
| **Execution** | **Decision-making:** choosing among options | Three candidates match. Interview two or all three? |
| | **When to involve a human** | Unsure about the salary. Search, or ask the human? |
| | **Error handling** | LinkedIn is down. Wait and retry, notify the human, or post elsewhere? |

#### Adaptability: when does an agent need to change course?

**Adaptability** is changing plans, strategies or actions in response to **unexpected conditions**, while staying aligned with the goal. When an agent gets stuck, it finds an **alternate path**. Three common triggers:

| Trigger | Example | Adaptation |
|---|---|---|
| **Tool failure** | The calendar API is down | Message the recruiter directly and ask when they're free |
| **External feedback from the environment** | LinkedIn reports very few applicants | Broaden the JD to full-stack and run ads |
| **The goal changes midway** | "Forget the full-time hire, find a freelancer" | Re-plan from the new goal |

Here **environment** means the world the agent operates in (see section 2). For a chess agent it's the board. For a self-driving car it's the car, the road and the pedestrians. For the hiring agent it's the applicants, LinkedIn and the human recruiter.

### 4. Can foundation models plan?

A **foundation model** is a large, general-purpose model (such as an LLM) that many apps are built on. Whether these models can really plan is **an open question**.

- **The skeptics:** many researchers say models built on **autoregressive** language models cannot plan. *Autoregressive* means they generate text one token at a time, each based on the tokens before. Yann LeCun (Former Chief AI Scientist @Meta) said in 2023 that autoregressive LLMs can't plan.
- **Huyen's view:** there is a lot of anecdotal evidence that LLMs plan poorly. But it's unclear whether we just **don't use them the right way**, or whether they **fundamentally can't**.

**Planning is a search problem.** You search among paths to the goal, predict each path's outcome (**reward**), and pick the most promising one. Sometimes no path exists. Search often needs **backtracking**: you take action A, find yourself in a bad state, go back and try action B.

| Argument | Counter-argument |
|---|---|
| "An autoregressive model only generates **forward**, so it can't backtrack." | After trying action A, the model can **notice it's not working and revise to action B**. That is effectively backtracking. It can also start over. |
| "LLMs are poor planners." | Maybe they **lack the tools to plan**. To plan, you need to know the actions *and* each action's **outcome state**. |

- **Analogy for outcome states:** walking up a mountain, your actions are left, right, back or forward. If "right" means falling off a cliff, you won't pick it. But only if you can predict that outcome.
- So a list of actions alone (as Chain of Thought produces) **isn't enough**. The paper *Reasoning with Language Model is Planning with World Model* (Hao et al., 2023) argues an LLM knows enough about the world to **predict each action's outcome** and use those predictions to make coherent plans.
- **Even if AI can't plan alone**, it can be **part of a planner**, for example combined with a **search tool** and a **state-tracking system**.

**Foundation-model planners vs. reinforcement-learning planners:**

| | RL agent | Foundation-model (FM) agent |
|---|---|---|
| Described by | Environment + possible actions | Environment + possible actions |
| The planner | **Trained by an RL algorithm** | **The model itself** is the planner |
| How to improve it | More RL training (lots of time and resources) | **Prompting or fine-tuning** (usually less time and resources) |

Huyen expects FM agents and RL agents to **merge** in the long run, since nothing stops an FM agent from using RL algorithms.

### 5. Planning, part A: task decomposition

**Task decomposition** means breaking a big task into smaller steps. Some terms first:

- **Prompting technique:** a way of wording the prompt to get better behavior, without changing the model.
- **Reasoning step / "thought":** a piece of the model's working-out, written as text.

#### Chain of Thought (CoT)

The model is told to **"think step by step"**. It writes its reasoning out step by step instead of jumping straight to the answer. This uses more **test-time computation** (more thinking while answering) and turns a hard task into simpler ones. It also shows how the model is thinking.

- **Analogy:** A teacher who says "show your work" on a math test.
- **Example:**

```text
Prompt:  A shop has 23 apples. It sells 9 and gets a delivery of 15.
         How many apples now? Let's think step by step.
Model:   Start with 23. After selling 9: 23 - 9 = 14.
         After the delivery: 14 + 15 = 29. Answer: 29.
```

#### Tree of Thoughts (ToT)

ToT extends CoT. At each step it explores **several possible next thoughts**, which forms a **tree** of reasoning paths. It then searches the tree:

- **BFS (breadth-first search):** look at all options one level at a time.
- **DFS (depth-first search):** follow one path deep, and back up if it fails.

Each step (a "state") is judged by a **classifier via a prompt** (asking the LLM "is this promising?") or by **majority vote**.

- **Analogy:** A chess player who thinks through several possible moves, drops the bad ones and looks deeper at the promising ones.

```mermaid
flowchart TD
    Q[Problem] --> A1[Thought A]
    Q --> B1[Thought B]
    Q --> C1[Thought C ✗ pruned]
    A1 --> A2[Thought A.1 ✓]
    A1 --> A3[Thought A.2 ✗]
    B1 --> B2[Thought B.1 ✗]
    A2 --> Ans[Answer]
```

#### Three ways to do decomposition

| Way | Example |
|---|---|
| 1. **LLM with simple prompting** | `"Steps for XYZ.\n1."` or `"What are the subgoals for achieving XYZ?"` |
| 2. **Task-specific instructions** | `"Write a story outline."` before writing a novel |
| 3. **Human input** | A person writes the steps |

#### LLM+P: borrowing a classical planner

For **long-horizon** planning (plans with many steps), LLM+P hands the planning to an outside **classical planner**. This is a traditional, non-AI program that searches for an exact plan. The two talk through **PDDL (Planning Domain Definition Language)**, a formal language for describing planning problems.

1. The LLM translates the problem into a **"Problem PDDL"**.
2. The classical planner uses an existing **"Domain PDDL"** (the rules of the world) to make a plan.
3. The LLM translates the plan back into natural language.

- **Analogy:** You describe your trip to a travel agent (the LLM). They type it into the airline booking system (the planner), then explain the itinerary back to you in plain words.
- **Limit:** you need a ready-made domain PDDL and a suitable planner. That's **common in some robotics setups but not in many other fields**.

```mermaid
flowchart LR
    U([Problem in words]) --> L1[LLM] -->|Problem PDDL| CP[Classical planner]
    D[(Domain PDDL)] --> CP
    CP -->|PDDL plan| L2[LLM] --> Out([Plan in words])
```

#### Plan generation in practice: a prompt example

The simplest way to make a model generate plans is **prompt engineering**. Huyen's example is a shop assistant for a store called Kitty Vogue, with access to product tools. The prompt is for illustration only. Real production prompts are more complex.

```text
SYSTEM PROMPT:
Propose a plan to solve the task. You have access to 5 actions:
* get_today_date()
* fetch_top_products(start_date, end_date, num_products)
* fetch_product_info(product_name)
* generate_query(task_history, tool_output)
* generate_response(query)
The plan must be a sequence of valid actions.

Examples
Task: "Tell me about Fruity Fedora"
Plan: [fetch_product_info, generate_query, generate_response]
Task: "What was the best selling product last week?"
Plan: [fetch_top_products, generate_query, generate_response]

Task: {USER INPUT}
Plan:
```

- The plan here is just a **list of function names**. This is only one of many ways to structure the agent's control flow.
- `generate_query` takes the task history plus the latest tool output and builds the query for the response generator. Each step's tool output is **added to the history**.

For *"What's the price of the best-selling product last week?"*, a plan might be: `get_time()` → `fetch_top_products()` → `fetch_product_info()` → `generate_query()` → `generate_response()`.

> **Small inconsistency in the source:** the prompt lists `get_today_date()`, but the example plan uses `get_time()`. They mean the same thing: get the current date.

**What about the parameters?** They are hard to predict in advance, because they often **come from earlier tool outputs**. If `get_time()` returns `"2030-09-13"`, the agent can work out the next call:

```python
fetch_top_products(start_date="2030-09-07", end_date="2030-09-13", num_products=1)
```

Often there isn't enough information. For *"What's the average price of best-selling products?"*: how many products? Last week, last month or all time? So **models often have to guess, and guesses can be wrong**. Both the actions and the parameters can be **hallucinated**: the model may call a function that doesn't exist, or a real function with wrong parameters.

**Tips for better planning:**

- Write a better **system prompt with more examples**.
- Give **better descriptions of tools and their parameters**.
- **Simplify the functions themselves**, for example by splitting one complex function into two simpler ones.
- Use a **stronger model**. Stronger models are generally better planners.
- **Fine-tune** a model for plan generation.

#### Planning granularity: how detailed should the plan be?

**Granularity** is the level of detail. A yearly plan can be broken down quarter by quarter (high level), month by month, or week by week (detailed).

| | Detailed plan | High-level plan |
|---|---|---|
| To generate | **Harder** | Easier |
| To execute | **Easier** | Harder |

**Hierarchical planning** gets around this trade-off. First make a high-level plan (quarter by quarter). Then, for each part, use the same or another planner to make a detailed plan (month by month).

**Function names vs. natural language in plans:**

- Plans with **exact function names** (`get_time()`) are very detailed, but **fragile**. If a tool is renamed (`get_time` → `get_current_time`), you must update the prompt and examples, and re-fine-tune the model if you trained one. It also makes the planner harder to **reuse** across apps with different tools.
- Plans in **more natural language** hold up when tools change:

```text
1. get current date
2. retrieve the best-selling product last week
3. retrieve product information
4. generate query
5. generate response
```

Models trained mostly on natural language are also **better at this and less likely to hallucinate**. The downside is that you need a **translator** to turn each step into an executable command. Chameleon (Lu et al., 2023) calls this a **program generator**. Translating is **much easier than planning**, so a weaker, cheaper model can do it with low hallucination risk.

- **Analogy:** A manager writes "book a venue for Friday". An assistant turns that into the exact booking-website clicks.

#### Complex plans: control flows

The order in which a plan's actions run is its **control flow**. So far all plans were **sequential**. There are more types:

| Control flow | Meaning | Example from the article |
|---|---|---|
| **Sequential** | B runs after A is done, often because B depends on A | Run an SQL query only after it has been translated from natural language |
| **Parallel** | A and B run at the same time | "Best-selling products under $100": get the top 100 products, then fetch each product's price in parallel |
| **If statement** | Run B or C depending on the previous output | Check NVIDIA's earnings report, then decide to buy or sell NVIDIA stock. *(Anthropic calls this **routing**; see [02](02-workflow-patterns.md).)* |
| **For loop** | Repeat A until a condition is met | Keep generating random numbers until you get a prime |

```mermaid
flowchart LR
    subgraph Sequential
      A1[A] --> B1[B]
    end
    subgraph Parallel
      S2(( )) --> A2[A]
      S2 --> B2[B]
    end
    subgraph If
      A3[A] -->|cond| B3[B]
      A3 -->|else| C3[C]
    end
    subgraph For loop
      A4[A] -->|not done| A4
      A4 -->|done| E4[end]
    end
```

To build all four in Python, see [14](14-langgraph-control-flow.md).

In normal software, control-flow conditions are **exact**. In AI agents, **the AI model decides the control flow**. Non-sequential plans are **harder to generate and to translate** into commands.

**Tip:** when evaluating an agent framework, check **which control flows it supports**. For example, can it browse ten websites **at the same time**? Parallel execution can greatly reduce the wait users notice.

#### Plan-and-execute designs: fewer LLM calls than ReAct

ReAct (section 6) asks the LLM before **every** tool call. A LangChain video names the costs: it's slow, it resends the long prompt each time, and the model thinks only **one step ahead**. Three designs fix this by planning first. Each improves on the one before.

| Design | New idea | Remaining weakness |
|---|---|---|
| **Plan-and-execute** | A planner writes all steps, an executor does them one by one, and a **re-planner** decides: finish, or write new steps? | Steps are plain text, so one step can't directly use another's result. Steps run in sequence. |
| **ReWOO** (Reasoning WithOut Observation) | The plan has **variables**: step 2 can say "use the result of step 1" | Still one step at a time |
| **LLMCompiler** | The plan also lists **dependencies**, so independent steps run **in parallel**, even before the plan is fully written | The most complex to build |

- **Analogy (cooking):** ReAct asks the chef what to do after every move. Plan-and-execute writes the recipe first. ReWOO's recipe says "add *the sauce from step 1*". LLMCompiler sees that the rice and the sauce don't depend on each other and cooks both at once.

**ReWOO example.** Task: *"What is the hometown of the 2024 Australian Open winner?"*

```text
Plan: Find the winner.               #E1 = Search[2024 Australian Open winner]
Plan: Pull the name out of results.  #E2 = LLM[Who won, given #E1?]
Plan: Find their hometown.           #E3 = Search[hometown of #E2]
Plan: Pull out the hometown.         #E4 = LLM[What is the hometown, given #E3?]
```

Code replaces `#E1` with the real result, so the **planner isn't asked again**. The small `LLM[...]` steps can use a cheaper model. A final **solver** call writes the answer. *(The plan above is shortened and reworded from the video.)*

**LLMCompiler example.** A **DAG** (directed acyclic graph: steps with arrows between them and no loops) shows what depends on what. A step starts as soon as everything it needs is ready:

```python
from concurrent.futures import ThreadPoolExecutor

search = {"GDP of New York": 2.5, "GDP of Texas": 2.4}.get          # fake tool, made-up numbers
plan = {                                                             # id: (function, inputs, needs)
    1: (search, ["GDP of New York"], []),
    2: (search, ["GDP of Texas"], []),                               # independent of step 1
    3: (lambda a, b: a + b, ["$1", "$2"], [1, 2]),                   # needs both results
}
results = {}

def run(step):
    function, inputs, _ = plan[step]
    return function(*[results[int(x[1:])] if x.startswith("$") else x for x in inputs])

while len(results) < len(plan):
    ready = [step for step, (_, _, needs) in plan.items()
             if step not in results and all(n in results for n in needs)]
    if not ready:
        raise ValueError("The plan has a missing or circular dependency.")
    with ThreadPoolExecutor() as pool:                               # run all ready steps together
        results.update(zip(ready, list(pool.map(run, ready))))
print(results[3])    # 4.9: steps 1 and 2 ran in parallel, then step 3
```

This sketch works in rounds. The real design is faster: it starts each step the moment its inputs exist, while the planner is still writing. Afterwards a **joiner** (an LLM) decides whether to answer or re-plan.

**Lessons from the demos:**

- Plan-and-execute hit its step limit, because the re-planner kept researching extra details. Ask for an efficient plan **and** set a limit.
- ReWOO answered "Italy" instead of a town. Good design doesn't fix a weak model or poor search results.
- **Too many tools distract the model.** Remove the ones you rarely need.

### 6. Planning, part B: self-reflection

**Self-reflection** lets an agent **look back at what it did, spot mistakes and do better**. This matters in real tasks, where trial and error can't be avoided. As Huyen puts it, reflection isn't strictly needed for an agent to *run*, but it is needed for an agent to *succeed*.

**Reflection vs. error correction:** two mechanisms that work together. **Reflection** produces insights that **uncover errors**. **Error correction** fixes them.

**Where reflection helps:**

1. **After receiving the query:** is this request even feasible?
2. **After generating the plan:** does the plan make sense?
3. **After each execution step:** are we on the right track?
4. **After the whole plan has run:** is the task actually done?

**Who does the reflecting?**

- The **same agent**, using **self-critique prompts** ("check your work").
- A **separate component**, such as a **specialized scorer**: a model that gives each outcome a concrete score.
- Another **agent** in a multi-agent setup: one agent plans and acts, another evaluates after each step or every few steps.

#### ReAct: reasoning + acting

**ReAct** combines **reasoning** (writing thoughts in natural language) and **acting** (task-specific actions such as calling a Wikipedia search API) in one loop. The prompt follows a fixed template:

```text
Thought: ...
Action: ...
Observation: ...
... (repeated many times)
```

- **Thought:** the model reasons about what to do.
- **Action:** it calls a tool or acts in the environment.
- **Observation:** the result comes back and is added to the prompt.
- **Analogy:** A detective who thinks ("the butler had a motive"), acts ("check the butler's alibi") and observes ("the alibi holds"), then thinks again.
- **Worked example:**

```text
Question: What country is the Eiffel Tower in, and what is its capital?
Thought 1: I need to find where the Eiffel Tower is.
Action 1: search["Eiffel Tower"]
Observation 1: The Eiffel Tower is a wrought-iron tower in Paris, France...
Thought 2: It is in France. The capital of France is Paris.
Action 2: finish["France; capital is Paris"]
```

**Results:** the original ReAct paper tested this on **knowledge-intensive tasks** (HotpotQA, FEVER: question answering and fact checking) and **decision-making tasks** (AlfWorld, a text-based household game, and WebShop, a simulated online shop). In both, **ReAct beat an "Act-only" version** with the `Thought:` step removed. Writing the reasoning down makes a real difference.

> This is the same "tools in a loop" agent from [note 03](03-autonomous-agents-and-tool-design.md), with an explicit **Thought** step added.

Huyen points out that the ReAct authors used **"reasoning" to cover both planning and reflection**. At each step the agent **explains its thinking (planning)**, **acts**, then **analyzes the observation (reflection)**, until it decides the task is finished. Interleaving reasoning and action in this way is now **a common pattern for agents**. The loop ends with a final action such as `Act N: Finish [Response to query]`. One of the paper's test sets, **HotpotQA**, is a benchmark of **multi-hop questions**: answering needs facts from several sources chained together.

**CoT vs. ReAct at a glance** (Hugging Face Agents Course):

| | Chain of Thought | ReAct |
|---|---|---|
| Step-by-step reasoning | ✅ | ✅ |
| Uses external tools | ❌ Reasons internally only | ✅ Actions + observations |
| Best for | Logic, math, internal tasks | Looking things up, changing multi-step tasks |

```text
CoT:    Question: What is 15% of 200?
        Thought: 10% of 200 is 20, and 5% is 10, so 15% is 30.
        Answer: 30
```

> **Reasoning models:** newer models such as **DeepSeek-R1** and **OpenAI o1** were **fine-tuned to think before answering**. They use special tokens such as `<think>` … `</think>` to separate the reasoning from the final answer. CoT and ReAct are **prompting** strategies. This is a **training-level** technique: the model learned to think from examples. *(Also, for models fine-tuned for function calling, the explicit "Thought" step is optional.)*

To build a working ReAct loop yourself, with a real stop-and-parse step, see [09 — Build Your First Agent](09-build-your-first-agent.md).

#### Reflexion: learn from failed attempts

**Reflexion** gives the agent **dynamic memory** and **self-reflection** so it improves over several attempts ("trials"). Some terms:

- **Reinforcement learning (RL):** learning by trial and error from a **reward**, a score saying how well it did.
- **Binary reward:** the score is only "success" or "failure".
- **Trajectory:** the full record of one attempt (all thoughts, actions and observations).
- **Heuristic:** a simple rule of thumb for making a decision.

How it works:

1. The agent acts in the ReAct style.
2. After each action, a **heuristic** checks whether the attempt is going badly. If so, the agent may **stop and reset** to start a new trial.
3. The heuristic looks for two failure types:
   - **Inefficient planning:** the attempt takes **too long without success**.
   - **Hallucination:** a run of **identical actions that keep giving the same observation** (the agent is stuck in a loop). *Hallucination* usually means the model confidently making things up. Here it means acting on a false belief.
4. The LLM writes a **reflection** on the failure: what went wrong and what to do next time. It is taught how by **two-shot examples**, two sample pairs of (failed trajectory, ideal reflection) shown in the prompt.
5. **Up to three** reflections are kept in **working memory** and added to the prompt for the next trial.

```mermaid
flowchart LR
    T[Try task<br/>ReAct style] --> H{Heuristic:<br/>too slow or<br/>stuck looping?}
    H -->|No, success| Done([Done])
    H -->|Yes| R[LLM writes a reflection<br/>on what went wrong]
    R --> Mem[(Keep up to 3<br/>reflections)]
    Mem --> T
```

- **Analogy:** An athlete reviewing game footage after a loss and writing down "next time, defend the left side". The note goes with them into the next game.
- **Finding:** in the AlfWorld experiments, **hallucination was a more common failure than inefficient planning**.

**Reflexion's two modules (as described by Huyen):** reflection is split into an **evaluator** that judges the outcome and a **self-reflection module** that works out what went wrong. The authors use **"trajectory"** to mean a plan. After each evaluation and reflection, the agent proposes a **new trajectory**.

**Example (coding):**

1. The **evaluator** finds the generated code **fails ⅓ of the test cases**.
2. The **self-reflection module** concludes: "It failed because it didn't handle arrays where **all numbers are negative**."
3. The **actor** writes new code that handles all-negative arrays.

```python
for attempt in range(MAX_TRIES):
    code = llm(f"Write the function.\nLessons so far: {reflections}")
    result = run_tests(code)                       # evaluator
    if result.all_passed:
        break
    reflections.append(llm(f"These tests failed: {result.failures}. "
                           f"Why? What should change?"))   # self-reflection
```

#### Three reflection loops, from simple to powerful

LangChain's reflection video builds three versions. The main lesson: **reflection works best when it's grounded**, meaning based on real outside feedback and not only on the model's own opinion.

| Loop | Where the feedback comes from | Best for |
|---|---|---|
| **1. Basic reflection** | The LLM plays a teacher and criticizes the draft | Quick wins in writing. Gains are limited. |
| **2. Reflexion** (research version) | Self-critique **plus search results** | Researched answers with sources |
| **3. LATS** | Self-critique or real tests, used as a **score** to search many attempts | Hard tasks where quality matters more than speed |

**1. Basic reflection** is the evaluator-optimizer loop ([02](02-workflow-patterns.md)), coded in [14](14-langgraph-control-flow.md), Example 4. In the demo, the "teacher" asked for citations, so the essay added some. They were probably **made up**, because nothing in the loop could check them.

**2. Reflexion for research.** Instead of running tests, this version looks things up:

1. **Draft** an answer, plus a critique (what is **missing**, what is **unnecessary**) and a few **search queries**.
2. **Run** the searches in parallel.
3. **Revise** using the critique and results, with numbered **citations**.
4. Repeat steps 2 and 3 a fixed number of times.

#### LATS: search a tree of attempts

**LATS (Language Agent Tree Search)** doesn't improve a single draft. It grows a **tree** of attempts and spends more effort on promising branches.

- **Analogy:** Exploring a maze with friends. You try several paths, rate how promising each looks, and send more people down the best ones. Now and then you check a neglected path, in case the favorite is a dead end.

1. **Select** the most promising attempt so far.
2. **Expand:** generate several next steps from it (five in the demo).
3. **Reflect and score** each one. Unit tests or other real checks make better scores than opinion.
4. **Backpropagate:** pass the scores up to the parent attempts, so whole branches are rated.
5. Repeat until one is solved or the tree is too deep.

```mermaid
flowchart TD
    R[First attempt<br/>score 5] --> A[Attempt A<br/>score 3]
    R --> B[Attempt B<br/>score 8]
    R --> C[Attempt C<br/>score 4]
    B --> B1[B.1<br/>score 6]
    B --> B2[B.2<br/>score 10: solved]
```

**How does it choose a branch?** Always taking the best score could trap it in a path that only *looks* good. So it adds a bonus for branches it has rarely tried. This is the balance between **exploitation** (use what works) and **exploration** (try something new):

```python
import math

def branch_value(average_score, visits, parent_visits, c=1.0):       # c = how curious to be
    return average_score + c * math.sqrt(math.log(parent_visits) / visits)

print(round(branch_value(0.8, visits=10, parent_visits=12), 2))      # 1.3: good, well explored
print(round(branch_value(0.6, visits=1, parent_visits=12), 2))       # 2.18: weaker but new, so try it
```

LATS is like Tree of Thoughts (section 5), but its branches are **real actions with real results**.

**When reflection is too slow for users:** run it offline. The better answers it produces can become **training data** for fine-tuning a faster model.

#### The cost of reflection

Compared to plan generation, reflection is **fairly easy to build** and can give **surprisingly good improvements**. The downside is **latency and cost**:

- Thoughts, observations and sometimes actions **use many tokens**, which raises cost and makes users wait longer, especially for tasks with many steps.
- To make models follow the format, both ReAct and Reflexion put **many examples in their prompts**. That adds input-token cost and **uses up context space** that other information could have used.

#### Chain of Hindsight (CoH): learning from a ranked history

So far, everything has been done through prompting. CoH **trains** (fine-tunes) the model instead. **Fine-tuning** means extra training of an existing model on new examples.

- The model is shown a **sequence of its past outputs, each with feedback**, sorted from worst to best. It learns to **continue the trend** and produce an even better output.
- Each training example contains: a prompt `x`, several answers `y_i`, a **human rating** `r_i` for each, and written **hindsight feedback** `z_i` ("this one is better because…"). They are ordered by rating, so the best comes last.
- Training is **supervised fine-tuning** (learning from labeled examples). The loss (error to minimize) is computed only on the **final, best output**, so the model learns to produce the best answer after seeing the feedback.
- Two extra tricks:
  - **Regularization:** the model also keeps practicing on its original pre-training data, so it doesn't forget general skills.
  - **Masking 0–5% of past tokens at random**, so the model doesn't just copy the earlier answers.
- Training data came from WebGPT comparisons, summarization from human feedback, and a human-preference dataset.
- **Analogy:** A student shown three graded drafts of an essay (C, then B, then A, each with the teacher's comments) learns what makes the next one an A+.

```text
[Prompt x]
Answer 1 (rated 2/5): ...   Feedback: too vague.
Answer 2 (rated 4/5): ...   Feedback: better, but missing an example.
Answer 3 (best):      ...   <- the model learns to produce this
```

#### Algorithm Distillation (AD): learning to learn across episodes

AD applies the CoH idea to **reinforcement learning**. An **episode** is one full run of a task. Instead of one task's improving answers, the model sees the **learning history across many episodes**: how an RL agent got better over time.

- **Idea:** if you show a model the full **learning curve** of an RL algorithm, it can learn the *process of improving*, not just one good policy. A **policy** is the rule an agent uses to choose actions. This is done with **behavioral cloning** (copying the actions in the recorded data).
- **Setup:** train a separate RL "source policy" for each task. During training, sample a random task and a chunk of its multi-episode history.
- **Key finding:** you need **2–4 episodes of context** to learn a near-optimal **in-context RL** algorithm, meaning one that improves just from what's in its prompt.
- **Results:** AD was compared with:
  - **ED (expert distillation):** copying only the expert's final, already-good behavior.
  - **The source policy (UCB):** the original algorithm whose learning history was recorded.
  - **RL²:** a stronger method used as an upper bound, because it needs **online RL** (learning while interacting live).

  AD got **close to RL²** while using only **offline RL** (learning from recorded data). It also **learned much faster** than the other baselines.
- **Analogy:** CoH is like studying one essay's drafts. AD is like watching a whole season of a beginner's games to learn *how a player improves*, then improving the same way yourself.

## How it works: planning methods compared

| Method | Type | Key idea | Needs training? |
|---|---|---|---|
| Chain of Thought | Decomposition | "Think step by step" | No (prompt only) |
| Tree of Thoughts | Decomposition | Explore and search many reasoning paths | No |
| LLM+P | Decomposition | Hand the plan to a classical planner via PDDL | No, but needs PDDL + a planner |
| ReAct | Reflection | Thought → Action → Observation loop | No |
| Reflexion | Reflection | Reflect on failed trials, keep up to 3 lessons | No |
| Chain of Hindsight | Reflection | Learn from a ranked history of outputs + feedback | **Yes** (fine-tuning) |
| Algorithm Distillation | Reflection | Learn from multi-episode RL learning histories | **Yes** |
| Plan → validate → execute | Process | Check a plan (heuristics / AI judge) before running it | No |
| Hierarchical planning | Decomposition | High-level plan first, then detailed sub-plans | No |
| Natural-language plan + translator | Decomposition | Plan in plain words, then a cheaper model turns steps into commands | No |
| Plan-and-execute | Process | Plan all steps, execute, re-plan if needed | No |
| ReWOO | Process | Plan with variables (`#E1`), so the planner isn't asked again | No |
| LLMCompiler | Process | Track dependencies and run independent steps in parallel | No |
| LATS | Reflection + search | Grow a tree of attempts, score them, explore the best | No |

## Common mistakes & misconceptions

- **"Planning means the agent always makes a full plan first."** Decomposition can be a simple prompt, a human-written list or a separate planner. ReAct plans one step at a time.
- **Mixing up ReAct and Reflexion.** ReAct reasons *within* one attempt. Reflexion learns *across* attempts.
- **Thinking all self-improvement is prompting.** CoH and AD change the model's weights through training.
- **Expecting LLM+P everywhere.** It only works where a formal domain description exists, such as some robotics setups.
- **Executing plans without checking them.** A bad 1,000-step plan can burn hours and money. Validate first.
- **Hardcoding exact function names in plans** when tools change often. Natural-language plans plus a translator hold up better.
- **Ignoring compound errors.** 95% per step sounds good, but it's only about 60% over 10 steps.
- **Reflecting without outside feedback.** A model grading itself can polish a wrong answer. Use tests, search or other real checks.

## Key takeaways

- An LLM agent = **LLM brain + planning + memory + tool use**. Classically, an agent is defined by its **environment** and its **actions** (tools).
- A builder's five-part view (CampusX): **brain** (LLM) + **orchestrator** (sequencing, routing, retries, loops, delegation) + **tools** (including RAG) + **memory** + **supervisor** (HITL, guardrails, escalation).
- Planning is a **search**: generate candidate plans → evaluate (efficiency, tools, cost, risk, constraints) → select. Plan and execute **in a loop**, using **reasoning** in both stages, and **adapt** on tool failures, environment feedback or changed goals.
- **Compound errors** (0.95¹⁰ ≈ 60%) and **higher stakes** are why agents need strong models.
- **Decouple planning from execution:** generate → validate → execute → reflect. Add an intent classifier and humans where risk is high.
- **Task decomposition** splits big tasks: **CoT** (step by step), **ToT** (a searchable tree of thoughts), or **LLM+P** (an outside classical planner via PDDL). Decomposition can come from **simple prompts, task-specific instructions or humans**.
- Plans can be **hierarchical** and written as **function names or natural language** (plus a translator). They can use **sequential, parallel, if or loop** control flows.
- **ReAct** = Thought → Action → Observation. It beats acting without thinking. Reflection costs extra tokens and latency.
- **Plan-and-execute → ReWOO → LLMCompiler:** plan first, then pass results between steps, then run steps in parallel. All three aim for fewer LLM calls or less waiting than ReAct.
- **Ground your reflection** in tests or search. **LATS** goes further and searches a scored tree of attempts.
- **Reflexion** detects **inefficient planning** and **hallucination loops**, writes reflections and reuses up to 3 of them.
- **Chain of Hindsight** and **Algorithm Distillation** *train* models to improve, using ranked feedback or RL learning histories.

## Sources

- [LLM Powered Autonomous Agents — Lilian Weng, Lil'Log (June 23, 2023)](https://lilianweng.github.io/posts/2023-06-23-agent/)
- [What is an AI agent? — LangChain Blog (Jess Ou, July 31, 2026)](https://blog.langchain.com/what-is-an-agent/): the four loop components
- [Hugging Face Agents Course — Unit 1, "Thought: Internal Reasoning and the ReAct Approach"](https://huggingface.co/learn/agents-course/unit1/thoughts): CoT vs. ReAct, reasoning models
- [A Practical Guide to Building Agents — OpenAI (PDF)](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf): model + tools + instructions, choosing models, writing instructions
- [Agents — Chip Huyen (Jan 7, 2025)](https://huyenchip.com/2025/01/07/agents.html), adapted from her book *AI Engineering* (2025): agent overview, planning, plan generation, granularity, control flows, reflection
- [What is Agentic AI? — CampusX, "Agentic AI using LangGraph" Video 2 (YouTube, June 27, 2025)](https://youtu.be/GWnSsjT4V68): five components, planning as search, reasoning, adaptability
- From LangChain's [LangGraph (Python)](https://www.youtube.com/playlist?list=PLfaIDFEXuae16n2TWUkKq5PgJ0w6Pkwtg) playlist (YouTube, February 2024): [Planning Agents](https://youtu.be/uRya4zRrRx4) (plan-and-execute, ReWOO, LLMCompiler) and [Reflection Agents](https://youtu.be/v5ymBTXNqtk) (basic reflection, Reflexion, LATS). The Python sketches are mine. The papers were not read directly.
- Papers referenced by the Weng article for this note: Wei et al. 2022 (Chain of Thought); Yao et al. 2023 (Tree of Thoughts); Liu et al. 2023 (LLM+P); Yao et al. 2023 (ReAct); Shinn & Labash 2023 (Reflexion); Liu et al. 2023 (Chain of Hindsight); Laskin et al. 2023 (Algorithm Distillation). *(Not read directly. Details come from the article.)*

> **Note:** This article is from June 2023. The ideas (CoT, ReAct, reflection) are still basic to agents. The specific systems and results describe research at that time.
