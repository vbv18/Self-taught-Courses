# Planning: Break Work Into Steps

> **In one line:** Planning splits a goal into steps, compares options and picks a path. Check the plan before you run it.
>
> **Level:** Intermediate · **Read first:** [03](03-agent-loop.md), [04](04-agent-tool-use.md)

## The problem

You *could* plan and execute in one prompt ("think step by step, then do it"). But what if the model makes a 1,000-step plan that doesn't even reach the goal? Without oversight, it could run for hours and waste money.[^huyen-2025-agents] (§Planning overview)

## Core concepts

### What planning is

A **task** has a **goal** and **constraints**. For example: *"Plan a two-week trip from San Francisco to India with a $5,000 budget."* The goal is the two-week trip. The constraint is the budget.[^huyen-2025-agents] (§Planning overview)

A **plan** is a roadmap of the steps needed to finish a task. Good planning means **understanding the task, considering different options and choosing the most promising one**.[^huyen-2025-agents] (§Planning overview)

**Not all correct plans are equally good.** Query: *"How many companies without revenue have raised at least $1 billion?"*

- Option 1: find all companies without revenue, then filter by amount raised.
- Option 2: find all companies that raised ≥ $1 billion, then filter by revenue. ✅ **More efficient**, because there are far fewer companies that raised $1B than companies without revenue.[^huyen-2025-agents] (§Planning overview)

#### Separate planning from execution

The fix for unchecked plans is to **decouple planning from execution**: first generate a plan, **validate** it, and only then execute it.[^huyen-2025-agents] (§Planning overview)

- **Validate with heuristics** (simple rules):
  - Remove plans with **invalid actions**. For example, the plan needs Google Search but the agent has no Google Search tool.
  - Remove plans with **more than X steps**.
- **Validate with AI judges:** ask a model whether the plan looks reasonable or how to improve it.
- If the plan is bad, generate a new one. If it's good, execute it. Tool steps are run through **function calling** ([04](04-agent-tool-use.md)), and their **outputs are evaluated** too.
- A plan doesn't have to cover the whole task. It can be a **small plan for one subtask**.[^huyen-2025-agents] (§Planning overview)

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

Adapted from: [^huyen-2025-agents] (§Planning overview)

- **Analogy:** An architect draws plans, a building inspector approves them, and only then does the construction crew start.
- **"Most agents are multi-agent":** with a generator, a validator and an executor, you can see each part as its own agent. So most real agent systems are **multi-agent systems**.[^huyen-2025-agents] (§Planning overview)
- **Speed-up:** generate **several plans in parallel** and let the evaluator pick the best. This is another **latency vs. cost** trade-off.[^huyen-2025-agents] (§Planning overview)

#### Understand the intent first

An **intent classifier** figures out what the user is really trying to do. This can be a separate prompt or a trained classification model, and it can count as another agent in the system. Knowing the intent helps pick the right tools:[^huyen-2025-agents] (§Planning overview)

- A billing question → a tool that retrieves recent payments.
- "How do I reset my password?" → documentation retrieval.

**Tip:** let the classifier label out-of-scope requests as **IRRELEVANT**, so the agent politely declines instead of wasting compute (FLOPs: the number of computer calculations) on impossible tasks.[^huyen-2025-agents] (§Planning overview)

#### Humans in the loop

Humans can help at **any stage**:[^huyen-2025-agents] (§Planning overview)

- A human expert can **provide, validate or partly execute** a plan. For example, they can give a high-level plan for the agent to expand.
- For **risky operations** (updating a database, merging code), the system can **ask for explicit human approval** first, or leave those steps to humans. To do this, you must **define how much automation is allowed for each action**.

#### The four processes in solving a task

1. **Plan generation:** make a plan, a sequence of manageable actions. This is **task decomposition**.
2. **Reflection and error correction:** evaluate the plan. If it's bad, make a new one.
3. **Execution:** carry out the plan's actions, often by calling functions.
4. **Reflection and error correction:** check the results. Has the goal been reached? Fix mistakes, and re-plan if needed.

Reflection is **optional, but it greatly improves performance**. You've already seen simple versions: "think step by step" asks for decomposition, and "verify your answer is correct" asks for reflection.[^huyen-2025-agents] (§Planning overview)

#### Planning as a search: candidate plans → evaluate → select

CampusX describes the same idea in three steps. Its framing: an agent works in **two stages, planning then execution**, and repeats them **in a loop**. If step 4 of the plan turns out to be impossible midway, it goes back, re-plans and executes the new plan, until the goal is reached.[^campusx-2025-agentic] (29:05)

**Planning is a search problem.** There's a **start state** ("we need a backend engineer") and a **goal state** ("we hired one"), and many possible paths between them. The agent must find the best path for *this* company.[^campusx-2025-agentic] (31:45)

1. **Generate several candidate plans.**[^campusx-2025-agentic] (32:37)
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

Source: [^campusx-2025-agentic] (32:37–35:45)

3. **Select the best plan**, either by asking a **human in the loop** ("I made two plans, which do you prefer?") or with a **pre-programmed policy**.[^campusx-2025-agentic] (33:57–35:45)

#### Reasoning: needed while planning *and* while executing

**Reasoning** is the thinking process by which an agent **interprets information, draws conclusions and makes decisions**.[^campusx-2025-agentic] (35:45)

- **Analogy (from the video):** your phone gets stolen. You **interpret** what happened ("my phone is gone"). You **draw a conclusion** ("the thief could misuse my number"). You **make a decision** ("call the carrier and block the SIM"). An agent does the same with feedback from its environment.[^campusx-2025-agentic] (36:54)

| Stage | Where reasoning is needed | Hiring example |
|---|---|---|
| **Planning** | **Goal decomposition:** which steps achieve the goal? | "Hire an engineer" → JD, post, screen, ... |
| | **Tool selection:** which tool fits each step? | "Find the salary for 2–4 years of experience" → use web search |
| | **Resource estimation:** time, dependencies, risks | |
| **Execution** | **Decision-making:** choosing among options | Three candidates match. Interview two or all three? |
| | **When to involve a human** | Unsure about the salary. Search, or ask the human? |
| | **Error handling** | LinkedIn is down. Wait and retry, notify the human, or post elsewhere? |

Source: [^campusx-2025-agentic] (35:45–41:46)

#### Adaptability: when does an agent need to change course?

**Adaptability** is changing plans, strategies or actions in response to **unexpected conditions**, while staying aligned with the goal. When an agent gets stuck, it finds an **alternate path**. Three common triggers:[^campusx-2025-agentic] (41:46)

| Trigger | Example | Adaptation |
|---|---|---|
| **Tool failure** | The calendar API is down | Message the recruiter directly and ask when they're free |
| **External feedback from the environment** | LinkedIn reports very few applicants | Broaden the JD to full-stack and run ads |
| **The goal changes midway** | "Forget the full-time hire, find a freelancer" | Re-plan from the new goal |

Source: [^campusx-2025-agentic] (41:46–45:56)

Here **environment** means the world the agent operates in (see [02](02-agent-architecture.md)). For a chess agent it's the board. For a self-driving car it's the car, the road and the pedestrians. For the hiring agent it's the applicants, LinkedIn and the human recruiter.

### Can foundation models plan?

A **foundation model** is a large, general-purpose model (such as an LLM) that many apps are built on. Whether these models can really plan is **an open question**.[^huyen-2025-agents] (§Foundation models as planners)

- **The skeptics:** many researchers say models built on **autoregressive** language models cannot plan. *Autoregressive* means they generate text one token at a time, each based on the tokens before. Yann LeCun (Meta's Chief AI Scientist when Huyen wrote) said in 2023 that autoregressive LLMs can't plan, as cited in Huyen.[^huyen-2025-agents] (§Foundation models as planners)
- **Huyen's view:** there is a lot of anecdotal evidence that LLMs plan poorly. But it's unclear whether we just **don't use them the right way**, or whether they **fundamentally can't**.[^huyen-2025-agents] (§Foundation models as planners)

If planning is a search (see above), the planner must predict each path's outcome (**reward**) and pick the most promising one. Sometimes no path exists. Search often needs **backtracking**: you take action A, find yourself in a bad state, go back and try action B.[^huyen-2025-agents] (§Foundation models as planners)

| Argument | Counter-argument |
|---|---|
| "An autoregressive model only generates **forward**, so it can't backtrack." | After trying action A, the model can **notice it's not working and revise to action B**. That is effectively backtracking. It can also start over. |
| "LLMs are poor planners." | Maybe they **lack the tools to plan**. To plan, you need to know the actions *and* each action's **outcome state**. |

Source: [^huyen-2025-agents] (§Foundation models as planners)

- **Analogy for outcome states:** walking up a mountain, your actions are left, right, back or forward. If "right" means falling off a cliff, you won't pick it. But only if you can predict that outcome.[^huyen-2025-agents] (§Foundation models as planners)
- So a list of actions alone (as Chain of Thought produces) **isn't enough**. The paper *Reasoning with Language Model is Planning with World Model* (Hao et al., 2023) argues an LLM knows enough about the world to **predict each action's outcome** and use those predictions to make coherent plans, as cited in Huyen.[^huyen-2025-agents] (§Foundation models as planners)
- **Even if AI can't plan alone**, it can be **part of a planner**, for example combined with a **search tool** and a **state-tracking system**.[^huyen-2025-agents] (§Foundation models as planners)

**Foundation-model planners vs. reinforcement-learning planners:**

| | RL agent | Foundation-model (FM) agent |
|---|---|---|
| Described by | Environment + possible actions | Environment + possible actions |
| The planner | **Trained by an RL algorithm** | **The model itself** is the planner |
| How to improve it | More RL training (lots of time and resources) | **Prompting or fine-tuning** (usually less time and resources) |

Source: [^huyen-2025-agents] (§Foundation models as planners)

Huyen expects FM agents and RL agents to **merge** in the long run, since nothing stops an FM agent from using RL algorithms.[^huyen-2025-agents] (§Foundation models as planners)

### Task decomposition

**Task decomposition** means breaking a big task into smaller steps.[^weng-2023-agents] (§Task Decomposition) Some terms first:

- **Prompting technique:** a way of wording the prompt to get better behavior, without changing the model.
- **Reasoning step / "thought":** a piece of the model's working-out, written as text.

#### Chain of Thought (CoT)

The model is told to **"think step by step"**. It writes its reasoning out step by step instead of jumping straight to the answer. This uses more **test-time computation** (more thinking while answering) and turns a hard task into simpler ones. It also shows how the model is thinking.[^weng-2023-agents] (§Task Decomposition)

- **Analogy:** A teacher who says "show your work" on a math test.
- **Example:**

```text
Prompt:  A shop has 23 apples. It sells 9 and gets a delivery of 15.
         How many apples now? Let's think step by step.
Model:   Start with 23. After selling 9: 23 - 9 = 14.
         After the delivery: 14 + 15 = 29. Answer: 29.
```

**CoT vs. ReAct at a glance** (Hugging Face Agents Course):

| | Chain of Thought | ReAct |
|---|---|---|
| Step-by-step reasoning | ✅ | ✅ |
| Uses external tools | ❌ Reasons internally only | ✅ Actions + observations |
| Best for | Logic, math, internal tasks | Looking things up, changing multi-step tasks |

Source: [^huggingface-nd-unit1] ("Thought: Internal Reasoning and the ReAct Approach")

```text
CoT:    Question: What is 15% of 200?
        Thought: 10% of 200 is 20, and 5% is 10, so 15% is 30.
        Answer: 30
```

> **Reasoning models:** newer models such as **DeepSeek-R1** and **OpenAI o1** were **fine-tuned to think before answering**. They use special tokens such as `<think>` … `</think>` to separate the reasoning from the final answer. CoT and ReAct are **prompting** strategies. This is a **training-level** technique: the model learned to think from examples. *(Also, for models fine-tuned for function calling, the explicit "Thought" step is optional.)*[^huggingface-nd-unit1] ("Thought: Internal Reasoning and the ReAct Approach")

#### Tree of Thoughts (ToT)

ToT extends CoT. At each step it explores **several possible next thoughts**, which forms a **tree** of reasoning paths. It then searches the tree:[^weng-2023-agents] (§Task Decomposition)

- **BFS (breadth-first search):** look at all options one level at a time.
- **DFS (depth-first search):** follow one path deep, and back up if it fails.

Each step (a "state") is judged by a **classifier via a prompt** (asking the LLM "is this promising?") or by **majority vote**.[^weng-2023-agents] (§Task Decomposition)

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

Source: [^weng-2023-agents] (§Task Decomposition)

#### LLM+P: borrowing a classical planner

For **long-horizon** planning (plans with many steps), LLM+P hands the planning to an outside **classical planner**. This is a traditional, non-AI program that searches for an exact plan. The two talk through **PDDL (Planning Domain Definition Language)**, a formal language for describing planning problems.[^weng-2023-agents] (§Task Decomposition)

1. The LLM translates the problem into a **"Problem PDDL"**.
2. The classical planner uses an existing **"Domain PDDL"** (the rules of the world) to make a plan.
3. The LLM translates the plan back into natural language.

- **Analogy:** You describe your trip to a travel agent (the LLM). They type it into the airline booking system (the planner), then explain the itinerary back to you in plain words.
- **Limit:** you need a ready-made domain PDDL and a suitable planner. That's **common in some robotics setups but not in many other fields**.[^weng-2023-agents] (§Task Decomposition)

```mermaid
flowchart LR
    U([Problem in words]) --> L1[LLM] -->|Problem PDDL| CP[Classical planner]
    D[(Domain PDDL)] --> CP
    CP -->|PDDL plan| L2[LLM] --> Out([Plan in words])
```

Adapted from: [^weng-2023-agents] (§Task Decomposition)

#### Plan generation in practice: a prompt example

The simplest way to make a model generate plans is **prompt engineering**. Huyen's example is a shop assistant for a store called Kitty Vogue, with access to product tools. The prompt is for illustration only. Real production prompts are more complex.[^huyen-2025-agents] (§Plan generation)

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
- `generate_query` takes the task history plus the latest tool output and builds the query for the response generator. Each step's tool output is **added to the history**.[^huyen-2025-agents] (§Plan generation)

For *"What's the price of the best-selling product last week?"*, a plan might be: `get_time()` → `fetch_top_products()` → `fetch_product_info()` → `generate_query()` → `generate_response()`.[^huyen-2025-agents] (§Plan generation)

> **Note:** The source isn't consistent here: the prompt lists `get_today_date()`, but the example plan uses `get_time()`. They mean the same thing: get the current date.

**What about the parameters?** They are hard to predict in advance, because they often **come from earlier tool outputs**. If `get_time()` returns `"2030-09-13"`, the agent can work out the next call:[^huyen-2025-agents] (§Plan generation)

```python
fetch_top_products(start_date="2030-09-07", end_date="2030-09-13", num_products=1)
```

Often there isn't enough information. For *"What's the average price of best-selling products?"*: how many products? Last week, last month or all time? So **models often have to guess, and guesses can be wrong**. Both the actions and the parameters can be **hallucinated**: the model may call a function that doesn't exist, or a real function with wrong parameters.[^huyen-2025-agents] (§Plan generation)

**Tips for better planning:**[^huyen-2025-agents] (§Plan generation)

- Write a better **system prompt with more examples**.
- Give **better descriptions of tools and their parameters**.
- **Simplify the functions themselves**, for example by splitting one complex function into two simpler ones.
- Use a **stronger model**. Stronger models are generally better planners.
- **Fine-tune** a model for plan generation.

#### Planning granularity: how detailed should the plan be?

**Granularity** is the level of detail. A yearly plan can be broken down quarter by quarter (high level), month by month, or week by week (detailed).[^huyen-2025-agents] (§Planning granularity)

| | Detailed plan | High-level plan |
|---|---|---|
| To generate | **Harder** | Easier |
| To execute | **Easier** | Harder |

Source: [^huyen-2025-agents] (§Planning granularity)

**Hierarchical planning** gets around this trade-off. First make a high-level plan (quarter by quarter). Then, for each part, use the same or another planner to make a detailed plan (month by month).[^huyen-2025-agents] (§Planning granularity)

**Function names vs. natural language in plans:**[^huyen-2025-agents] (§Planning granularity)

- Plans with **exact function names** (`get_time()`) are very detailed, but **fragile**. If a tool is renamed (`get_time` → `get_current_time`), you must update the prompt and examples, and re-fine-tune the model if you trained one. It also makes the planner harder to **reuse** across apps with different tools.
- Plans in **more natural language** hold up when tools change:

```text
1. get current date
2. retrieve the best-selling product last week
3. retrieve product information
4. generate query
5. generate response
```

Models trained mostly on natural language are also **better at this and less likely to hallucinate**. The downside is that you need a **translator** to turn each step into an executable command. Chameleon (Lu et al., 2023) calls this a **program generator**. Translating is **much easier than planning**, so a weaker, cheaper model can do it with low hallucination risk.[^huyen-2025-agents] (§Planning granularity)

- **Analogy:** A manager writes "book a venue for Friday". An assistant turns that into the exact booking-website clicks.

#### Complex plans: control flows

The order in which a plan's actions run is its **control flow**. So far all plans were **sequential**. There are more types:[^huyen-2025-agents] (§Complex plans)

| Control flow | Meaning | Example from Huyen |
|---|---|---|
| **Sequential** | B runs after A is done, often because B depends on A | Run an SQL query only after it has been translated from natural language |
| **Parallel** | A and B run at the same time | "Best-selling products under $100": get the top 100 products, then fetch each product's price in parallel |
| **If statement** | Run B or C depending on the previous output | Check NVIDIA's earnings report, then decide to buy or sell NVIDIA stock. *(Anthropic calls this **routing**; see [08](08-workflow-patterns.md).)* |
| **For loop** | Repeat A until a condition is met | Keep generating random numbers until you get a prime |

Source: [^huyen-2025-agents] (§Complex plans)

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

Adapted from: [^huyen-2025-agents] (§Complex plans)

To build all four in Python, see [12](12-langgraph-control-flow.md).

In normal software, control-flow conditions are **exact**. In AI agents, **the AI model decides the control flow**. Non-sequential plans are **harder to generate and to translate** into commands.[^huyen-2025-agents] (§Complex plans)

**Tip:** when evaluating an agent framework, check **which control flows it supports**. For example, can it browse ten websites **at the same time**? Parallel execution can greatly reduce the wait users notice.[^huyen-2025-agents] (§Complex plans)

#### Plan-and-execute designs: fewer LLM calls than ReAct

ReAct ([03](03-agent-loop.md)) asks the LLM before **every** tool call. A LangChain video names the costs: it's slow, it resends the long prompt each time, and the model thinks only **one step ahead**.[^langchain-2024-planning] (1:59–2:32) Three designs fix this by planning first. Each improves on the one before.

| Design | New idea | Remaining weakness |
|---|---|---|
| **Plan-and-execute** | A planner writes all steps, an executor does them one by one, and a **re-planner** decides: finish, or write new steps? | Steps are plain text, so one step can't directly use another's result. Steps run in sequence. |
| **ReWOO** (Reasoning WithOut Observation) | The plan has **variables**: step 2 can say "use the result of step 1" | Still one step at a time |
| **LLMCompiler** | The plan also lists **dependencies**, so independent steps run **in parallel**, even before the plan is fully written | The most complex to build |

Source: [^langchain-2024-planning] (3:19; 10:34; 20:16)

- **Analogy (cooking):** ReAct asks the chef what to do after every move. Plan-and-execute writes the recipe first. ReWOO's recipe says "add *the sauce from step 1*". LLMCompiler sees that the rice and the sauce don't depend on each other and cooks both at once.

**ReWOO example** (shortened and reworded from the video).[^langchain-2024-planning] (10:34–11:27) Task: *"What is the hometown of the 2024 Australian Open winner?"*

```text
Plan: Find the winner.               #E1 = Search[2024 Australian Open winner]
Plan: Pull the name out of results.  #E2 = LLM[Who won, given #E1?]
Plan: Find their hometown.           #E3 = Search[hometown of #E2]
Plan: Pull out the hometown.         #E4 = LLM[What is the hometown, given #E3?]
```

Code replaces `#E1` with the real result, so the **planner isn't asked again**. The small `LLM[...]` steps can use a cheaper model.[^langchain-2024-planning] (11:27–13:59) A final **solver** call writes the answer.

**LLMCompiler example.** A **DAG** (directed acyclic graph: steps with arrows between them and no loops) shows what depends on what. A step starts as soon as everything it needs is ready:[^langchain-2024-planning] (20:16)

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

This sketch works in rounds. The real design is faster: it starts each step the moment its inputs exist, while the planner is still writing. Afterwards a **joiner** (an LLM) decides whether to answer or re-plan.[^langchain-2024-planning] (21:20)

**Lessons from the demos:**

- Plan-and-execute hit its step limit, because the re-planner kept researching extra details. Ask for an efficient plan **and** set a limit.[^langchain-2024-planning] (6:29)
- ReWOO answered "Italy" instead of a town. Good design doesn't fix a weak model or poor search results.[^langchain-2024-planning] (18:15)
- **Too many tools distract the model.** Remove the ones you rarely need.[^langchain-2024-planning] (15:20)

## How it works

The planning methods compared:

| Method | Type | Key idea | Needs training? |
|---|---|---|---|
| Chain of Thought | Decomposition | "Think step by step" | No (prompt only) |
| Tree of Thoughts | Decomposition | Explore and search many reasoning paths | No |
| LLM+P | Decomposition | Hand the plan to a classical planner via PDDL | No, but needs PDDL + a planner |
| ReAct ([03](03-agent-loop.md)) | One step at a time | Thought → Action → Observation loop | No |
| Plan → validate → execute | Process | Check a plan (heuristics / AI judge) before running it | No |
| Hierarchical planning | Decomposition | High-level plan first, then detailed sub-plans | No |
| Natural-language plan + translator | Decomposition | Plan in plain words, then a cheaper model turns steps into commands | No |
| Plan-and-execute | Process | Plan all steps, execute, re-plan if needed | No |
| ReWOO | Process | Plan with variables (`#E1`), so the planner isn't asked again | No |
| LLMCompiler | Process | Track dependencies and run independent steps in parallel | No |

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| A long run ends far from the goal | The plan was never checked before it ran | Validate it first: invalid actions, too many steps, or an AI judge[^huyen-2025-agents] (§Planning overview) |
| The plan calls a tool that doesn't exist, or passes wrong values | Actions and parameters can be hallucinated[^huyen-2025-agents] (§Plan generation) | Reject unknown actions, improve tool descriptions, use a stronger model |
| Every plan breaks after a tool is renamed | Exact function names are fixed in the prompt | Write plans in plain words and translate each step to a call[^huyen-2025-agents] (§Planning granularity) |
| The re-planner keeps adding work until the step limit | Nothing asks it to be efficient[^langchain-2024-planning] (6:29) | Ask for an efficient plan **and** set a limit |
| The agent is slow and thinks only one step ahead | ReAct asks the LLM before every tool call[^langchain-2024-planning] (1:59–2:32) | Use plan-and-execute, ReWOO or LLMCompiler |
| LLM+P can't be applied | There is no formal description of your domain | Use simple prompting or task-specific instructions[^weng-2023-agents] (§Task Decomposition) |
| The plan is fine, but the goal was misread | Intent was never checked | Add an intent classifier, with an `IRRELEVANT` label[^huyen-2025-agents] (§Planning overview) |

## Playbook checklist

- [ ] Write down the **goal** and the **constraints**.
- [ ] Check the user's **intent** before planning.
- [ ] Pick the cheapest method that works: a prompt, human-written steps, then a separate planner.
- [ ] **Validate** the plan before you run it: known tools, step limit, budget, risk.
- [ ] Set the **automation level** of each action, and ask a human before risky ones.
- [ ] Mark independent steps and run them **in parallel**.
- [ ] Decide what triggers a **re-plan**: tool failure, new feedback or a changed goal.
- [ ] Set a limit on steps and re-plans.

## Sources

> **Note:** The research papers behind this chapter (Chain of Thought, Tree of Thoughts, LLM+P, Reasoning via Planning, ReWOO, LLMCompiler) were not read directly. Details come from Weng, Huyen and LangChain. Weng's article is from June 2023, so its results describe research at that time. The Python sketches are ours.

[^campusx-2025-agentic]: CampusX. "[What is Agentic AI? \| Agentic AI using LangGraph \| Video 2 \| CampusX](https://youtu.be/GWnSsjT4V68)." CampusX, 2025-06-27. Video.
[^huggingface-nd-unit1]: Hugging Face. "[Agents Course, Unit 1: Introduction to Agents](https://huggingface.co/learn/agents-course/unit1/introduction)." Hugging Face, n.d. Accessed 2026-12-22.
[^huyen-2025-agents]: Chip Huyen. "[Agents](https://huyenchip.com/2025/01/07/agents.html)." huyenchip.com, 2025-01-07. Accessed 2026-12-22.
[^langchain-2024-planning]: LangChain. "[LangGraph: Planning Agents](https://youtu.be/uRya4zRrRx4)." LangChain, 2024-02-13. Video.
[^weng-2023-agents]: Lilian Weng. "[LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)." Lil'Log, 2023-06-23. Accessed 2026-12-22.
