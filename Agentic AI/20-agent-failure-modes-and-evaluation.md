# Agent Failure Modes and Evaluation

> **In one line:** To evaluate an agent, **list the ways it can fail** (bad plans, broken tools, wasted effort) and **measure how often each failure happens**. In production, keep doing it in a loop, using real traces as tests.

*Before this note:* [09 — Architecture and Planning](09-planning.md) and [04 — Tool Use](04-agent-tool-use.md). An agent succeeds through its **planner** and its **tools**, so it fails through them too.

## Why it matters

> "Evaluation is about detecting failures." — Chip Huyen[^huyen-2025-agents] (§Agent Failure Modes and Evaluation)

The more complex an agent's task, the **more places it can go wrong**. Agents have the usual AI problems (such as hallucination), plus **new failures of their own** from **planning, tool execution and efficiency**. Some are easy to catch. Others, like an agent wrongly sure it finished, are subtle.[^huyen-2025-agents] (§Agent Failure Modes and Evaluation)

Few agents get far beyond experiments. **McKinsey's November 2025 State of AI survey**, as cited by LangChain, found this: **62%** of respondents were experimenting with agents, but **no more than 10%** in any business function had scaled them.[^ou-2026-agents] (§Running agents reliably in production) **Gartner** predicts **more than 40% of agentic AI projects will be canceled by the end of 2027**, because of rising costs, unclear business value or weak risk controls, as cited in the same article.[^ou-2026-agents] (§Running agents reliably in production)

- **Analogy:** A car inspection doesn't ask "is the car good?" It checks a list: brakes, lights, tires, emissions. Agent evaluation works the same way, failure mode by failure mode.

## Core concepts

The three families of agent failure:

```mermaid
flowchart TD
    F[Agent failures] --> P[Planning failures]
    F --> T[Tool failures]
    F --> E[Efficiency problems]
    P --> P1[Tool-use failures<br/>invalid tool · invalid params · wrong values]
    P --> P2[Goal failures<br/>wrong goal · broken constraints · too late]
    P --> P3[Reflection errors<br/>falsely believes it's done]
    T --> T1[Tool gives wrong output]
    T --> T2[Translation errors]
    T --> T3[Missing tools]
    E --> E1[Too many steps · too costly · too slow]
```

Adapted from: [^huyen-2025-agents] (§Agent Failure Modes and Evaluation)

### 1. Planning failures

#### a) Tool-use failures (the most common)

The plan uses tools incorrectly. Examples use the unit-conversion tool `lbs_to_kg(lbs)`:

| Error | Example |
|---|---|
| **Invalid tool** | The plan calls `bing_search`, which **isn't in the tool inventory** |
| **Valid tool, invalid parameters** | Calls `lbs_to_kg` with **two** parameters, but it takes only one (`lbs`) |
| **Valid tool, incorrect parameter values** | Calls `lbs_to_kg(lbs=100)` when it should be `lbs=120` |

Source: [^huyen-2025-agents] (§Planning failures)

The third kind is the hardest to catch: the call *runs*, but gives the wrong answer.

#### b) Goal failures

The agent **doesn't achieve the goal**. Either the plan doesn't solve the task, or it solves it but **breaks the constraints**.[^huyen-2025-agents] (§Planning failures)

- **Example:** "Plan a two-week trip from San Francisco to India with a $5,000 budget."
  - ❌ It plans a trip to **Vietnam** (wrong goal).
  - ❌ It plans a trip to India that **costs far more than $5,000** (broken constraint).

**Time is an often-forgotten constraint.** Sometimes speed doesn't matter: you hand off the task and check later. But often **a late answer is useless**. A grant proposal finished **after the deadline** doesn't help.[^huyen-2025-agents] (§Planning failures)

#### c) Reflection errors

The agent is **convinced it finished when it didn't**.

- **Example:** asked to assign **50 people to 30 hotel rooms**, the agent assigns only **40** and insists the task is done.[^huyen-2025-agents] (§Planning failures)

This is why you can't fully trust an agent's own "done" signal (see reflection in [10](10-reflection.md)).

### 2. Tool failures

Here the **right tool was used**, but **something about the tool itself went wrong**:

| Failure | Example |
|---|---|
| **Tool gives wrong output** | An image captioner describes the image wrongly. An SQL generator writes a wrong query. |
| **Translation errors** | The agent plans in high-level natural language, and the **translator** that turns steps into commands gets one wrong ([09](09-planning.md), planning granularity) |
| **Missing tools** | The agent keeps failing in one area because it **lacks a tool** it needs |

Source: [^huyen-2025-agents] (§Tool failures)

**How to handle them:**[^huyen-2025-agents] (§Tool failures)
- Tool failures depend on the tool, so **test each tool on its own**.
- **Always print every tool call and its output** so you can inspect them.
- If you use a translator, **build a benchmark for it**.
- For missing tools: **work with human domain experts** and watch **which tools they would use**.

### 3. Efficiency problems

An agent can make a **valid plan with the right tools and still be inefficient**. Track:[^huyen-2025-agents] (§Efficiency)
- **Steps:** how many steps does it take, on average, to finish a task?
- **Cost:** how much does it cost, on average, per task?
- **Time per action:** which actions are especially slow or expensive?

**Compare against a baseline**: another agent, or a human doing the same job. But remember that humans and AI work very differently. **Visiting 100 web pages** is slow for a human, who reads one page at a time, but **trivial for an AI agent** that can visit them all at once. What's efficient for one may not be for the other.[^huyen-2025-agents] (§Efficiency)

## How it works: evaluating planning step by step

Huyen suggests this method.[^huyen-2025-agents] (§Planning failures)

1. **Build a planning dataset.** Each example is a pair: **(task, tool inventory)**.
2. For each task, have the agent **generate K plans**.
3. **Compute metrics:**

| Metric | Question it answers |
|---|---|
| **Valid plan rate** | Of all generated plans, how many are valid? |
| **Attempts to a valid plan** | For a given task, how many plans until a valid one? |
| **Valid tool-call rate** | Of all tool calls, how many are valid? |
| **Invalid tool rate** | How often are tools called that don't exist? |
| **Invalid parameter rate** | How often are real tools called with the wrong parameters? |
| **Wrong value rate** | How often are real tools called with incorrect parameter values? |

Source: [^huyen-2025-agents] (§Planning failures)

4. **Look for patterns.** Which types of task fail more, and why? Which tools cause the most mistakes?
5. **Fix:** improve hard-to-use tools with **better prompting, more examples or fine-tuning**. If nothing works, **swap the tool for an easier one**.

```python
# Sketch: measure tool-use failures over a planning dataset
stats = {"plans": 0, "valid_plans": 0, "calls": 0,
         "invalid_tool": 0, "invalid_params": 0}

for task, tools in dataset:                     # (task, tool inventory) pairs
    for plan in agent.generate_plans(task, tools, k=K):
        stats["plans"] += 1
        ok = True
        for call in plan:
            stats["calls"] += 1
            if call.name not in tools:
                stats["invalid_tool"] += 1; ok = False
            elif not tools[call.name].accepts(call.params):
                stats["invalid_params"] += 1; ok = False
        stats["valid_plans"] += ok

print("valid plan rate:", stats["valid_plans"] / stats["plans"])
# Wrong *values* need a reference answer or human check: the call still "runs".
```

## Evaluating agents in production (LangChain)

The sections above show **what** can fail. LangChain's article shows **how teams keep catching and fixing failures** once an agent is live.[^ou-2026-agents] A key term first:

- **Trace:** a full record of one agent run: every model call, tool call, input and output, step by step. *(Analogy: a plane's black-box flight recorder.)*

### The Agent Development Lifecycle (ADLC)

LangChain's ADLC is a loop of four stages, **build → test → deploy → monitor**, with **govern** (rules and controls) around the whole thing. The key link: **production traces and monitoring feedback become test cases for the next build**, so changes are evaluated *before* they're deployed.[^ou-2026-agents] (§Improving agents via the Agent Development Lifecycle)

```mermaid
flowchart LR
    B[Build] --> T[Test]
    T --> D[Deploy]
    D --> M[Monitor]
    M -->|traces & feedback<br/>become new test cases| B

Adapted from: [^ou-2026-agents] (§Improving agents via the Agent Development Lifecycle)
```

### Online vs. offline evals

| | **Online evals** | **Offline evals** |
|---|---|---|
| Run on | A **sample of live production traces** | **Curated datasets** (hand-picked test cases) |
| What they are | **Benchmarks, not ground truth** | **Ground-truth tests** |
| Answer questions like | "Did our helpfulness score dip overnight?" "Is a tool failing more than before?" | "Did this prompt change / model swap / new architecture actually help?" |
| When | Continuously, after deploying | Before deploying a change |

Source: [^ou-2026-agents] (§Online evals and offline evals)

**You need both**: online evals **find problems in production**, and offline evals **prove a fix works before you ship it**.[^ou-2026-agents] (§Online evals and offline evals)

- **Analogy:** Online evals are a restaurant's customer comment cards (real, noisy, ongoing). Offline evals are the head chef's tasting test before a new dish goes on the menu.

### LLM-as-a-judge, and calibrating it

An **LLM-as-a-judge** is a model that **scores another agent's output** against human-defined criteria such as **helpfulness**, **faithfulness** (does it stick to the facts in its sources?) or **task completion**. It can review traces **at a scale humans can't**.[^ou-2026-agents] (§LLM-as-a-judge)

But "a judge is only as aligned as the criteria you give it." Without **calibration**, you get "scores that look rigorous and mean nothing". How LangChain calibrates:[^ou-2026-agents] (§LLM-as-a-judge)

1. **Hand-label** a set of real traces.
2. **Run the judge** on the same traces.
3. **Find where it disagrees** with the humans.
4. **Improve the judge's prompt** and repeat until the grades line up.

```python
# Calibration loop sketch
human = {t.id: human_label(t) for t in sample_traces}        # step 1
while True:
    judge_scores = {t.id: judge(t, criteria) for t in sample_traces}   # step 2
    disagreements = [i for i in human if human[i] != judge_scores[i]]  # step 3
    if len(disagreements) / len(human) < 0.05:   # made-up threshold: "close enough"
        break
    criteria = refine_prompt(criteria, disagreements)         # step 4
```

LangChain's **Align Evals** feature turns this into a repeatable workflow.[^ou-2026-agents] (§LLM-as-a-judge) *(This links back to ChemCrow in [24](24-agent-case-studies-and-challenges.md): an uncalibrated LLM judge rated two systems equal while experts saw a big gap.)*

### Enriched traces: a data flywheel

A **flywheel** is a loop where each turn makes the next one easier. Add **corrected traces, negative user feedback and reviewer edits** to your eval dataset, and **each new agent version is tested on a stronger set**.[^ou-2026-agents] (§Enriched traces create a flywheel)

> **Note:** If you only evaluate on **synthetic** (made-up) data, your agent will only be good at **imagined problems**, which "rarely resemble complex real world issues".[^ou-2026-agents] (§Enriched traces create a flywheel)

### Human oversight as a quality source

LangChain describes three ways people improve quality:[^ou-2026-agents] (§Human oversight and agent quality)

- For **sensitive or irreversible actions**, use **human-in-the-loop** controls: the agent **pauses** so a person can **approve, edit, reject or clarify**.
- These approvals, edits and cancellations are **feedback for the next version**.
- When a domain expert reviews a trace in an **annotation queue** (a to-do list of traces waiting for human review) and **rewrites the response** to what the agent *should* have said, that becomes a **golden dataset** row: a trusted, correct example for future tests.

### Trajectory evals: grading the path, not just the answer

A **trajectory** is the sequence of decisions an agent made. A **trajectory eval** checks those decisions, not only the final output. Did it call **the right sub-agent, in the right order, with the right tools**?[^ou-2026-agents] (§Trajectory evals)

This matters most in **multi-agent systems**, where you may not know in advance which sub-agent will handle a task. **Checking only the final answer can hide** mistakes in sub-agent selection, tool use, step order or **unnecessary calls**.[^ou-2026-agents] (§Trajectory evals)

- **Analogy:** A math teacher who checks the working, not just the final number. The right answer reached by luck still hides a broken method.

```text
Expected trajectory:  router → billing_agent → get_payments() → answer
Actual trajectory:    router → tech_agent → search_docs() → billing_agent → get_payments() → answer
Final answer: ✅ correct   Trajectory: ❌ wrong first sub-agent + an unnecessary call
```

### Infrastructure for running agents reliably

Moving from prototype to production needs **infrastructure around the model**:

| Need | Why |
|---|---|
| **Observability** (tracing) | Inspect what each run actually did |
| **Evals and datasets** | Measure whether changes help |
| **Sandboxes** | Run agent-written code in **isolated** environments |
| **Access controls** | Limit what the agent is allowed to do, with authentication when it serves many users |

Source: [^ou-2026-agents] (§Running agents reliably in production)

LangChain's closing advice: **pick the simplest level of autonomy your problem needs** ([01](01-workflows-vs-agents.md)), **capture traces from day one**, and **build eval coverage before your first user touches the agent**.[^ou-2026-agents] (§Running agents reliably in production)

> **Note:** this article comes from LangChain, which sells tools for these needs (LangSmith for tracing and evals, Sandboxes, Deployment). The practices are general and don't need any particular vendor.

## Common mistakes & misconceptions

- **Only checking the final answer.** You also need to know *why* it failed: plan, tool or efficiency? Otherwise you can't fix it.
- **Trusting the agent's "task complete".** Reflection errors mean agents can be wrong about being done (40 of 50 guests assigned).
- **Forgetting time as a constraint.** A correct answer after the deadline is still a failure.
- **Testing the agent only as a whole.** Test **each tool on its own**, and benchmark any translator.
- **Judging AI efficiency by human standards.** Parallel page visits are cheap for an AI but impossible for a person.
- **Trusting an uncalibrated LLM judge.** Its scores can look rigorous and mean nothing. Calibrate against human labels.
- **Testing only on synthetic data.** Real traces, user complaints and expert edits make far better test cases.
- **Choosing online *or* offline evals.** You need both: one finds problems in production, the other proves fixes before shipping.

## Key takeaways

- Evaluating an agent = **finding its failure modes and measuring how often each happens**.
- **Planning failures:** invalid tool, invalid parameters, **wrong parameter values**; **goal failures** (wrong goal, broken constraints, too late); **reflection errors** (falsely "done").
- **Tool failures:** wrong tool output, **translation errors**, **missing tools**. Test each tool separately and log every call.
- **Efficiency:** steps, cost and time per task, compared to a baseline (agent or human).
- Use a **(task, tool inventory) dataset**, generate **K plans** per task and track validity metrics.
- Fix hard tools with prompting, examples or fine-tuning, or **replace them**.
- In production, loop **build → test → deploy → monitor**, turning live **traces** into tests. Use **online evals** (live samples) plus **offline evals** (curated ground truth), **calibrated LLM judges** and **trajectory evals** for the path an agent took.

## Sources

[^huyen-2025-agents]: Chip Huyen. "[Agents](https://huyenchip.com/2025/01/07/agents.html)." huyenchip.com, 2025-01-07. Accessed 2026-12-22.
[^ou-2026-agents]: Jess Ou. "[What is an AI agent?](https://www.langchain.com/blog/what-is-an-agent)." LangChain Blog, 2026-07-31. Accessed 2026-12-22.
