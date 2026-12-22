# The Five Core Workflow Patterns

> **In one line:** Five reusable ways to connect LLM calls with code: **chain** them, **route** between them, run them **in parallel**, let one **orchestrate** others, or have one **evaluate** another's work.
>
> **Level:** Intermediate · **Read first:** [01](01-workflows-vs-agents.md), [00](00-how-llms-work.md)

## The problem

Once a single LLM call isn't enough, you have to connect several. Without known patterns, teams invent tangled designs that are hard to debug. Five patterns cover most needs. If you know them, you can:
- Spot which pattern a real problem needs.
- Build it in a few lines of code, with no heavy framework.
- Combine patterns when one isn't enough.

They are ordered roughly from **simplest and most fixed** to **most flexible**. [Chapter 18](18-multi-agent-systems.md) covers the **multi-agent pattern**, where several agents share the work.[^anthropic-2024-agents] (§Building blocks workflows and agents)

## Core concepts

### The patterns at a glance

| # | Pattern | Core idea | Use when… | Trade-off |
|---|---|---|---|---|
| 1 | **Prompt chaining** | Steps run in a fixed sequence. Each step uses the previous output. | The task splits cleanly into fixed subtasks | Slower, but more accurate |
| 2 | **Routing** | Classify the input, then send it to a specialized handler | Inputs fall into distinct categories | Classification must be accurate |
| 3 | **Parallelization** | Run several calls at once and combine the results | Subtasks are independent, or you want several opinions | More calls, so more cost |
| 4 | **Orchestrator-workers** | One LLM plans subtasks on the fly and delegates them to workers | You can't predict the subtasks in advance | More complex, less predictable |
| 5 | **Evaluator-optimizer** | One LLM writes, another critiques, in a loop | Clear criteria exist, and feedback really improves the output | Several rounds, so slower |

Source: [^anthropic-2024-agents] (§Building blocks workflows and agents)

> In every code example, `llm(prompt)` stands in for one augmented LLM call that returns text. The code is simplified to show the shape of each pattern.

### 1. Prompt chaining

**What it is:** Break a task into a **sequence of steps**. Each LLM call works on the output of the call before it. Between steps you can add a **gate**: a check in normal code that confirms things are on track before going on.[^anthropic-2024-agents] (§Workflow: Prompt chaining)

- **Analogy:** An assembly line. One station builds the frame, the next adds wheels, and an inspector checks the frame before the wheels go on.

```mermaid
flowchart LR
    In([Input]) --> C1[LLM call 1] --> G{Gate:<br/>passes check?}
    G -->|Pass| C2[LLM call 2] --> C3[LLM call 3] --> Out([Output])
    G -->|Fail| X([Exit / handle error])
```

Adapted from: [^anthropic-2024-agents] (§Workflow: Prompt chaining)

**When to use it:** The task can be split cleanly into **fixed subtasks**. You **trade latency for accuracy**: each call gets an easier, more focused job, so it makes fewer mistakes.[^anthropic-2024-agents] (§Workflow: Prompt chaining)

**Examples from Anthropic:**[^anthropic-2024-agents] (§Workflow: Prompt chaining)
- Write marketing copy, **then** translate it into another language.
- Write a document **outline**, check that it meets certain criteria (the gate), **then** write the full document from the outline.

**More uses (Schmid):** data processing in stages (extract → transform → summarize), and writing newsletters from a chosen set of sources. He also notes the check between steps can be **another LLM call** rather than plain code.[^schmid-2025-patterns] (§Workflow: Prompt Chaining)

```python
outline = llm(f"Write an outline for an article about: {topic}")

# Gate: a plain code check, not an LLM call
if len(outline.splitlines()) < 3:
    raise ValueError("Outline too short; stopping the chain.")

article = llm(f"Write the full article following this outline:\n{outline}")
```

### 2. Routing

**What it is:** **Classify** the input first, then send it to a **specialized** follow-up task: its own prompt, tools or model. This is **separation of concerns**: each handler does one job well.[^anthropic-2024-agents] (§Workflow: Routing)

Why not use one big prompt for everything? Because tuning a prompt for one kind of input can make it **worse** at other kinds. Routing avoids that.[^anthropic-2024-agents] (§Workflow: Routing)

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

Adapted from: [^anthropic-2024-agents] (§Workflow: Routing)

**When to use it:** Complex tasks with **distinct categories** that are better handled separately, where the classification can be done **accurately**. The classifier can be an LLM or a traditional classifier (a regular machine-learning model trained to sort inputs).[^anthropic-2024-agents] (§Workflow: Routing)

**Examples from Anthropic:**[^anthropic-2024-agents] (§Workflow: Routing)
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

> **Routing as a handoff:** Schmid also calls this pattern *handoff*, because the chosen handler **takes over** the task and finishes it.[^schmid-2025-patterns] (§Workflow: Routing)

### 3. Parallelization

**What it is:** Several LLM calls work on a task **at the same time**. Then your code **aggregates** (combines) their outputs. There are two variations:[^anthropic-2024-agents] (§Workflow: Parallelization)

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

Adapted from: [^anthropic-2024-agents] (§Workflow: Parallelization)

**When to use it:**[^anthropic-2024-agents] (§Workflow: Parallelization)
- The subtasks can run in parallel, so it's **faster**.
- You want **multiple perspectives or attempts** for higher confidence.
- A task has **many separate considerations**. LLMs usually do better when **each consideration gets its own call**, because each call gives that one thing its full attention.

**Sectioning examples from Anthropic:**[^anthropic-2024-agents] (§Workflow: Parallelization)
- **Guardrails:** one model instance answers the user while a separate one screens the request for inappropriate content. (A **guardrail** is a safety check that blocks bad inputs or outputs.) This tends to work better than asking one call to do both jobs.
- **Automated evals:** each LLM call scores a **different aspect** of the model's performance on a prompt. (**Evals** are automated tests that measure how well an AI system performs.)

**Voting examples from Anthropic:**[^anthropic-2024-agents] (§Workflow: Parallelization)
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

**More uses (Schmid):**[^schmid-2025-patterns] (§Workflow: Parallelization)
- **RAG with query decomposition:** split a complex question into smaller ones, search for each **in parallel**, then combine the findings. ([01](01-workflows-vs-agents.md) explains **RAG**.)
- **Long documents:** summarize each section in parallel, then combine the summaries. This is a **map-reduce** shape: do the same job on every piece (*map*), then merge the results (*reduce*).
- **Different personas:** ask the same question from several viewpoints and combine the answers.

**The aggregator can be an LLM.** Plain code is enough to count votes. To merge *text*, use one more LLM call. Schmid's example writes an adventurous, a funny and a mysterious story idea at the same time, then asks an LLM to blend them into one paragraph.[^schmid-2025-patterns] (§Workflow: Parallelization)

### 4. Orchestrator-workers

**What it is:** A central LLM, the **orchestrator**, looks at the task, **decides on the fly** how to break it down, hands each piece to a **worker** LLM, and then **synthesizes** (combines) their results into one answer.[^anthropic-2024-agents] (§Workflow: Orchestrator-workers)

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

Adapted from: [^anthropic-2024-agents] (§Workflow: Orchestrator-workers)

**When to use it:** Complex tasks where you **can't predict the subtasks** in advance. Coding is the main example. Which files need changing, and how, depends on the specific request.[^anthropic-2024-agents] (§Workflow: Orchestrator-workers)

**How it differs from parallelization:** The diagrams look alike, but the key difference is **flexibility**:[^anthropic-2024-agents] (§Workflow: Orchestrator-workers)

| | Parallelization | Orchestrator-workers |
|---|---|---|
| Who defines the subtasks? | **You**, in code, ahead of time | **The orchestrator LLM**, for each input |
| Number of subtasks | Fixed | Varies with the task |

To run a changing number of workers at once in LangGraph, see `Send` in [14](14-langgraph-state-and-messages.md), section 7.

**Examples from Anthropic:**[^anthropic-2024-agents] (§Workflow: Orchestrator-workers)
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

**Also called the planning pattern.** Schmid uses this name because the orchestrator writes a **plan** first. He adds three details:[^schmid-2025-patterns] (§Planning Pattern)
- **Workers can be agents.** In his diagram each worker runs its own **ReAct** loop (think → act → observe, see [03](03-agent-loop.md)), often with tools. Workers can run in parallel when their subtasks don't depend on each other.
- **The last step can also reflect.** It asks "has the goal been reached?" and can trigger **re-planning** if not.
- **A structured plan** is easier for code to follow. Each step names the type of worker it needs. This example is adapted from Schmid:[^schmid-2025-patterns] (§Planning Pattern)

```python
from pydantic import BaseModel

class Task(BaseModel):
    task_id: int
    description: str
    assigned_to: str        # worker type, e.g. "Researcher" or "Writer"

class Plan(BaseModel):
    goal: str
    steps: list[Task]
```

**How it differs from routing:** a router picks **one next step**. A planner writes a **plan with several steps**.[^schmid-2025-patterns] (§Planning Pattern)

**More uses (Schmid):** research reports (search → extract → analyze → write), building a feature (plan → code → test → document), and requests such as "Plan a 3-day trip to Paris, book flights and a hotel within my budget."[^schmid-2025-patterns] (§Planning Pattern)

### 5. Evaluator-optimizer

**What it is:** One LLM call **generates** a response. Another LLM call **evaluates** it and gives feedback. The generator then improves its answer, and the loop repeats until the evaluator accepts it.[^anthropic-2024-agents] (§Workflow: Evaluator-optimizer)

- **Analogy:** A writer and an editor. The writer drafts, the editor marks it up, the writer revises, and this repeats until the piece is ready. Anthropic compares the pattern to how a human writer polishes a document.[^anthropic-2024-agents] (§Workflow: Evaluator-optimizer)

```mermaid
flowchart LR
    In([Input]) --> G[Generator LLM]
    G -->|solution| E[Evaluator LLM]
    E -->|Rejected + feedback| G
    E -->|Accepted| Out([Output])
```

Adapted from: [^anthropic-2024-agents] (§Workflow: Evaluator-optimizer)

**When to use it:** You have **clear evaluation criteria** and **iterative refinement adds measurable value**. Two signs it is a good fit:[^anthropic-2024-agents] (§Workflow: Evaluator-optimizer)
1. The LLM's answers **clearly get better when a human gives feedback**.
2. The LLM itself **can give that kind of feedback**.

**Examples from Anthropic:**[^anthropic-2024-agents] (§Workflow: Evaluator-optimizer)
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

**Also called the reflection pattern.** Schmid uses this name for the same loop. He notes the evaluator can be a **second LLM** or the **same LLM with a different prompt**.[^schmid-2025-patterns] (§Reflection Pattern) For more on self-reflection, see [10](10-reflection.md).

**Two practical tips from his example:**[^schmid-2025-patterns] (§Reflection Pattern)
- Have the evaluator return a **structured verdict**, such as `PASS` or `FAIL` plus `feedback` and `reasoning`. It's safer than searching for a word in free text: the check above would also match "I can't ACCEPT this".
- Ask **specific questions**. His poem evaluator asks "Does it rhyme well? Is it exactly four lines? Is it creative?", not just "Is it good?"

**More uses (Schmid):**[^schmid-2025-patterns] (§Reflection Pattern)
- **Code:** write it, **run it**, and use the errors or test results as feedback.
- **Plans:** write a plan, check whether it is realistic, then improve it.
- **Search:** check that every required detail was found before answering.

### Combining and customizing the patterns

These patterns are **not strict rules**. They are common shapes that you can adjust and **combine**. For example, a router could send hard tickets into a prompt chain, or an orchestrator's workers could each run an evaluator-optimizer loop. A multi-agent system might use routing inside it to assign tasks.[^anthropic-2024-agents] (§Combining and customizing these patterns) [^schmid-2025-patterns] (§Combining and Customizing These Patterns)

> **Schmid's grouping:** he sorts seven patterns into two groups. **Workflow patterns:** prompt chaining, routing, parallelization. **Agentic patterns:** reflection (= evaluator-optimizer), tool use ([04](04-agent-tool-use.md)), planning (= orchestrator-workers) and multi-agent. Anthropic counts evaluator-optimizer and orchestrator-workers as *workflows*. The patterns are the same; only the labels differ.[^schmid-2025-patterns] (§Pattern Overview)

> **Same ideas, other names:** Chip Huyen describes these building blocks as **control flows** in a plan ([09](09-planning.md)): **sequential** (like prompt chaining), **parallel** (like parallelization), **if statement** (she notes Anthropic calls this *routing*) and **for loop** (repeat until a condition holds, like the evaluator-optimizer loop). The difference in agents is that **the model decides** the flow at run time.[^huyen-2025-agents] (§Complex plans)

> **Build them:** [12](12-langgraph-control-flow.md) codes prompt chaining, routing, parallelization and evaluator-optimizer as LangGraph graphs.

Anthropic's rule: **measure performance and iterate.** Add complexity only when it **clearly improves outcomes**.[^anthropic-2024-agents] (§Combining and customizing these patterns) Schmid agrees: define metrics, measure, find the bottlenecks and failure points, improve, and **don't over-engineer**.[^schmid-2025-patterns] (§Combining and Customizing These Patterns)

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Subtasks don't fit some inputs | You fixed the subtasks in code, but they change per input | Use orchestrator-workers, so the LLM decides them |
| The improve loop runs, but the output doesn't get better | The evaluator has no clear criteria | Write specific questions and a `PASS`/`FAIL` verdict[^schmid-2025-patterns] (§Reflection Pattern) |
| Good handlers, bad answers | Inputs go to the wrong handler | Measure the router on its own. Add an `unknown` category. |
| Slower, with no gain in quality | You chained steps that one call could do | Merge the steps, and keep a chain only when it improves accuracy |
| The loop never ends | No stopping condition | Cap the number of rounds |
| The code misreads the model's reply | It searches for a word in free text | Use structured output ([00](00-how-llms-work.md), section 10) |
| A multi-step request gets only one step done | You used a router where a planner was needed | Have a planner write all the steps[^schmid-2025-patterns] (§Planning Pattern) |

## Playbook checklist

- [ ] Fixed steps → **chain**. Add a gate after any step that can go wrong.
- [ ] Distinct categories → **route**. Send easy ones to a cheaper model.
- [ ] Independent parts → **section**. Need confidence → **vote**.
- [ ] Subtasks unknown in advance → **orchestrator-workers**.
- [ ] Clear criteria, and feedback helps → **evaluator-optimizer**.
- [ ] Cap every loop, and use **structured output** wherever code reads a reply.
- [ ] Measure first. Combine patterns only when the numbers improve.

## Sources

> **Note:** Schmid's full code uses the Gemini API. Some of its model names, such as `gemini-2.5-flash-preview-04-17`, are previews from that time, so check for current ones. The Anthropic article also links to a [cookbook](https://platform.claude.com/cookbook/patterns-agents-basic-workflows) with sample implementations, which was not read for this book.

[^anthropic-2024-agents]: Anthropic. "[Building effective agents](https://www.anthropic.com/research/building-effective-agents)." Anthropic, 2024-12-19. Accessed 2026-12-22.
[^huyen-2025-agents]: Chip Huyen. "[Agents](https://huyenchip.com/2025/01/07/agents.html)." huyenchip.com, 2025-01-07. Accessed 2026-12-22.
[^schmid-2025-patterns]: Philipp Schmid. "[Zero to One: Learning Agentic Patterns](https://www.philschmid.de/agentic-pattern)." philschmid.de, 2025-05-05. Accessed 2026-12-22.
