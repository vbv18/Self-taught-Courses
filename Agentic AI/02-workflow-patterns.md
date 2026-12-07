# The Five Core Workflow Patterns

> **In one line:** Five reusable ways to connect LLM calls with code: **chain** them, **route** between them, run them **in parallel**, let one **orchestrate** others, or have one **evaluate** another's work.

*Before this note:* [01 — Workflows vs. Agents](01-workflows-vs-agents.md). You should know what a workflow and an augmented LLM are.

## Why it matters

These five patterns cover most of what teams use in production. If you know them, you can:
- Spot which pattern a real problem needs.
- Build it in a few lines of code, with no heavy framework.
- Combine patterns when one isn't enough.

They are ordered roughly from **simplest and most fixed** to **most flexible**.

## Core concepts: the patterns at a glance

| # | Pattern | Core idea | Use when… | Trade-off |
|---|---|---|---|---|
| 1 | **Prompt chaining** | Steps run in a fixed sequence. Each step uses the previous output. | The task splits cleanly into fixed subtasks | Slower, but more accurate |
| 2 | **Routing** | Classify the input, then send it to a specialized handler | Inputs fall into distinct categories | Classification must be accurate |
| 3 | **Parallelization** | Run several calls at once and combine the results | Subtasks are independent, or you want several opinions | More calls, so more cost |
| 4 | **Orchestrator-workers** | One LLM plans subtasks on the fly and delegates them to workers | You can't predict the subtasks in advance | More complex, less predictable |
| 5 | **Evaluator-optimizer** | One LLM writes, another critiques, in a loop | Clear criteria exist, and feedback really improves the output | Several rounds, so slower |

> In every code example, `llm(prompt)` stands in for one augmented LLM call that returns text. The code is simplified to show the shape of each pattern.

---

## 1. Prompt chaining

**What it is:** Break a task into a **sequence of steps**. Each LLM call works on the output of the call before it. Between steps you can add a **gate**: a check in normal code that confirms things are on track before going on.

- **Analogy:** An assembly line. One station builds the frame, the next adds wheels, and an inspector checks the frame before the wheels go on.

```mermaid
flowchart LR
    In([Input]) --> C1[LLM call 1] --> G{Gate:<br/>passes check?}
    G -->|Pass| C2[LLM call 2] --> C3[LLM call 3] --> Out([Output])
    G -->|Fail| X([Exit / handle error])
```

**When to use it:** The task can be split cleanly into **fixed subtasks**. You **trade latency for accuracy**: each call gets an easier, more focused job, so it makes fewer mistakes.

**Examples from the article:**
- Write marketing copy, **then** translate it into another language.
- Write a document **outline**, check that it meets certain criteria (the gate), **then** write the full document from the outline.

```python
outline = llm(f"Write an outline for an article about: {topic}")

# Gate: a plain code check, not an LLM call
if len(outline.splitlines()) < 3:
    raise ValueError("Outline too short; stopping the chain.")

article = llm(f"Write the full article following this outline:\n{outline}")
```

---

## 2. Routing

**What it is:** **Classify** the input first, then send it to a **specialized** follow-up task: its own prompt, tools or model. This is **separation of concerns**: each handler does one job well.

Why not use one big prompt for everything? Because tuning a prompt for one kind of input can make it **worse** at other kinds. Routing avoids that.

- **Analogy:** A hospital front desk. The receptionist doesn't treat you. They send you to cardiology, orthopedics or the pharmacy.

```mermaid
flowchart LR
    In([Input]) --> R[LLM router<br/>classifies input]
    R -->|type A| A[Specialized call A]
    R -->|type B| B[Specialized call B]
    R -->|type C| C[Specialized call C]
    A --> Out([Output])
    B --> Out
    C --> Out
```

**When to use it:** Complex tasks with **distinct categories** that are better handled separately, where the classification can be done **accurately**. The classifier can be an LLM or a traditional classifier (a regular machine-learning model trained to sort inputs).

**Examples from the article:**
- **Customer service:** send general questions, refund requests and technical-support questions to different processes, prompts and tools.
- **Cost control:** send easy, common questions to a smaller, cheaper model (the article names Claude Haiku 4.5) and hard or unusual questions to a more capable model (Claude Sonnet 4.5).

```python
route = llm(f"Classify this ticket as 'general', 'refund', or 'technical'. "
            f"Reply with one word.\n{ticket}").strip()

handlers = {
    "general":   lambda t: llm(f"Answer this general question: {t}"),
    "refund":    lambda t: llm(f"Follow refund policy to answer: {t}"),
    "technical": lambda t: llm(f"Troubleshoot step by step: {t}"),
}
reply = handlers.get(route, handlers["general"])(ticket)
```

---

## 3. Parallelization

**What it is:** Several LLM calls work on a task **at the same time**. Then your code **aggregates** (combines) their outputs. There are two variations:

| Variation | What happens | Goal |
|---|---|---|
| **Sectioning** | Split the task into **different, independent** subtasks and run them side by side | Speed, and focused attention on each part |
| **Voting** | Run the **same** task several times to get different answers, then combine them | Higher confidence |

- **Analogy for sectioning:** A group project where each person writes a different chapter at the same time.
- **Analogy for voting:** Asking three doctors for a second and third opinion, then going with the majority.

```mermaid
flowchart LR
    In([Input]) --> L1[LLM call 1]
    In --> L2[LLM call 2]
    In --> L3[LLM call 3]
    L1 --> Agg[Aggregator<br/>plain code]
    L2 --> Agg
    L3 --> Agg
    Agg --> Out([Output])
```

**When to use it:**
- The subtasks can run in parallel, so it's **faster**.
- You want **multiple perspectives or attempts** for higher confidence.
- A task has **many separate considerations**. LLMs usually do better when **each consideration gets its own call**, because each call gives that one thing its full attention.

**Sectioning examples from the article:**
- **Guardrails:** one model instance answers the user while a separate one screens the request for inappropriate content. (A **guardrail** is a safety check that blocks bad inputs or outputs.) This tends to work better than asking one call to do both jobs.
- **Automated evals:** each LLM call scores a **different aspect** of the model's performance on a prompt. (**Evals** are automated tests that measure how well an AI system performs.)

**Voting examples from the article:**
- **Code vulnerability review:** several different prompts each review the code and flag it if they find a problem.
- **Content moderation:** several prompts judge whether content is inappropriate. Each looks at a different aspect, or they use different **vote thresholds** (how many "yes" votes are needed to flag). This lets you balance **false positives** (flagging safe content) against **false negatives** (missing bad content).

```python
from concurrent.futures import ThreadPoolExecutor

# Voting: run the same check 3 times, flag if at least 2 say "UNSAFE"
prompts = [f"Is this code vulnerable? Answer SAFE or UNSAFE.\n{code}"] * 3
with ThreadPoolExecutor() as pool:
    votes = list(pool.map(llm, prompts))

flagged = sum("UNSAFE" in v for v in votes) >= 2   # the vote threshold
```

---

## 4. Orchestrator-workers

**What it is:** A central LLM, the **orchestrator**, looks at the task, **decides on the fly** how to break it down, hands each piece to a **worker** LLM, and then **synthesizes** (combines) their results into one answer.

- **Analogy:** A general contractor renovating a house. They look at the job, decide what's needed ("this one needs an electrician and a plumber, that one only a painter"), hire those people and check that the whole thing fits together.

```mermaid
flowchart LR
    In([Input]) --> O[Orchestrator LLM<br/>plans subtasks]
    O -.->|subtask 1| W1[Worker LLM]
    O -.->|subtask 2| W2[Worker LLM]
    O -.->|subtask N| W3[Worker LLM]
    W1 --> S[Synthesizer]
    W2 --> S
    W3 --> S
    S --> Out([Output])
```

**When to use it:** Complex tasks where you **can't predict the subtasks** in advance. Coding is the main example. Which files need changing, and how, depends on the specific request.

**How it differs from parallelization:** The diagrams look alike, but the key difference is **flexibility**:

| | Parallelization | Orchestrator-workers |
|---|---|---|
| Who defines the subtasks? | **You**, in code, ahead of time | **The orchestrator LLM**, for each input |
| Number of subtasks | Fixed | Varies with the task |

**Examples from the article:**
- Coding products that make complex changes to **several files** at once.
- Search tasks that gather and analyze information from **several sources** to find what's relevant.

```python
import json

# The orchestrator decides the subtasks; there is no fixed list in code
plan = llm(f"Break this task into independent subtasks. "
           f"Return a JSON list of strings.\nTask: {task}")
subtasks = json.loads(plan)

results = [llm(f"Do this subtask:\n{s}\n(Overall task: {task})") for s in subtasks]

final = llm("Combine these results into one answer:\n" + "\n---\n".join(results))
```

---

## 5. Evaluator-optimizer

**What it is:** One LLM call **generates** a response. Another LLM call **evaluates** it and gives feedback. The generator then improves its answer, and the loop repeats until the evaluator accepts it.

- **Analogy:** A writer and an editor. The writer drafts, the editor marks it up, the writer revises, and this repeats until the piece is ready. The article compares the pattern to how a human writer polishes a document.

```mermaid
flowchart LR
    In([Input]) --> G[Generator LLM]
    G -->|solution| E[Evaluator LLM]
    E -->|Rejected + feedback| G
    E -->|Accepted| Out([Output])
```

**When to use it:** You have **clear evaluation criteria** and **iterative refinement adds measurable value**. Two signs it is a good fit:
1. The LLM's answers **clearly get better when a human gives feedback**.
2. The LLM itself **can give that kind of feedback**.

**Examples from the article:**
- **Literary translation:** the translator LLM may miss small details of meaning or tone. An evaluator LLM can point these out.
- **Complex search:** several rounds of searching and analysis, where the evaluator decides whether **another search is needed**.

```python
draft = llm(f"Translate into French, keeping the tone:\n{text}")

for _ in range(3):   # stopping condition: at most 3 rounds
    review = llm(f"Critique this translation for nuance and tone. "
                 f"Reply 'ACCEPT' if it is good.\nOriginal: {text}\nDraft: {draft}")
    if "ACCEPT" in review:
        break
    draft = llm(f"Improve the translation using this feedback:\n{review}\n"
                f"Original: {text}\nDraft: {draft}")
```

---

## Combining and customizing the patterns

These patterns are **not strict rules**. They are common shapes that you can adjust and **combine**. For example, a router could send hard tickets into a prompt chain, or an orchestrator's workers could each run an evaluator-optimizer loop.

> **Same ideas, other names:** Chip Huyen describes these building blocks as **control flows** in a plan ([04](04-agent-architecture-and-planning.md)): **sequential** (like prompt chaining), **parallel** (like parallelization), **if statement** (she notes Anthropic calls this *routing*) and **for loop** (repeat until a condition holds, like the evaluator-optimizer loop). The difference in agents is that **the model decides** the flow at run time.

The rule from the article: **measure performance and iterate.** Add complexity only when it **clearly improves outcomes**.

## Common mistakes & misconceptions

- **Mixing up parallelization and orchestrator-workers.** Ask: *who decides the subtasks?* If it's your code, it's parallelization. If the LLM decides for each input, it's orchestrator-workers.
- **Using evaluator-optimizer without clear criteria.** If the evaluator can't say what "better" means, the loop just burns time and money.
- **Routing with weak classification.** If inputs often go to the wrong handler, the specialized prompts don't help.
- **Chaining when one call would do.** Each extra step adds latency. Chain only when it really improves accuracy.
- **Leaving out a stopping condition** in loops. Always cap the number of rounds.

## Key takeaways

- **Prompt chaining:** fixed sequence of steps, with optional gates. Trades speed for accuracy.
- **Routing:** classify, then send to a specialized handler. Keeps prompts focused, and can send easy tasks to cheaper models.
- **Parallelization:** **sectioning** (different subtasks at once) or **voting** (same task many times).
- **Orchestrator-workers:** an LLM **plans the subtasks on the fly**. Use it when you can't predict them.
- **Evaluator-optimizer:** generate → critique → revise loop. Needs clear criteria.
- The patterns are **combinable building blocks**. Measure, and add complexity only when it helps.

## Sources

- [Building Effective AI Agents — Anthropic (Erik S. & Barry Zhang, Dec 19, 2024)](https://www.anthropic.com/research/building-effective-agents)
- The article links to the [Anthropic cookbook](https://platform.claude.com/cookbook/patterns-agents-basic-workflows) for sample implementations of these patterns. *(Not read for these notes.)*
