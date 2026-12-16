# The Five Core Workflow Patterns

> **In one line:** Five reusable ways to connect LLM calls with code: **chain** them, **route** between them, run them **in parallel**, let one **orchestrate** others, or have one **evaluate** another's work.

*Before this note:* [01 — Workflows vs. Agents](01-workflows-vs-agents.md). You should know what a workflow and an augmented LLM are.

## Why it matters

These five patterns cover most of what teams use in production. If you know them, you can:
- Spot which pattern a real problem needs.
- Build it in a few lines of code, with no heavy framework.
- Combine patterns when one isn't enough.

They are ordered roughly from **simplest and most fixed** to **most flexible**. After the five, a [further section](#going-further-the-multi-agent-pattern) covers the **multi-agent pattern**, where several agents share the work.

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

**More uses (Schmid):** data processing in stages (extract → transform → summarize), and writing newsletters from a chosen set of sources. He also notes the check between steps can be **another LLM call** rather than plain code.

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

**Make the router's answer reliable: structured output.** The code above hopes the LLM replies with exactly one word. It might reply "I think it's a refund." **Structured output** is an API feature that makes the model answer in a fixed format you define, called a **schema**.

- **Analogy:** A form with tick boxes instead of a blank page.

```python
import enum
from pydantic import BaseModel      # Pydantic: a Python library for defining data formats

class Category(enum.Enum):          # enum: a fixed list of allowed values
    WEATHER = "weather"
    SCIENCE = "science"
    UNKNOWN = "unknown"             # a safe choice when nothing fits

class RoutingDecision(BaseModel):
    category: Category
    reasoning: str                  # why it chose this; useful when debugging
```

*(From Schmid's article.)* You pass `RoutingDecision` to the API as the response schema. Two ideas to copy:
- **Include an `unknown` category**, so unclear questions aren't forced into the wrong one. His example then asks the user to try again.
- **Ask for the reasoning**, so you can see why a query went the wrong way.

> **Routing as a handoff:** Schmid also calls this pattern *handoff*, because the chosen handler **takes over** the task and finishes it.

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

**More uses (Schmid):**
- **RAG with query decomposition:** split a complex question into smaller ones, search for each **in parallel**, then combine the findings. (**RAG** means finding relevant documents and giving them to the LLM.)
- **Long documents:** summarize each section in parallel, then combine the summaries. This is a **map-reduce** shape: do the same job on every piece (*map*), then merge the results (*reduce*).
- **Different personas:** ask the same question from several viewpoints and combine the answers.

**The aggregator can be an LLM.** Plain code is enough to count votes. To merge *text*, use one more LLM call. Schmid's example writes an adventurous, a funny and a mysterious story idea at the same time, then asks an LLM to blend them into one paragraph.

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

To run a changing number of workers at once in LangGraph, see `Send` in [18](18-langgraph-state-and-messages.md), section 7.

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

**Also called the planning pattern.** Schmid uses this name because the orchestrator writes a **plan** first. He adds three details:
- **Workers can be agents.** In his diagram each worker runs its own **ReAct** loop (think → act → observe, see [04](04-agent-architecture-and-planning.md)), often with tools. Workers can run in parallel when their subtasks don't depend on each other.
- **The last step can also reflect.** It asks "has the goal been reached?" and can trigger **re-planning** if not.
- **A structured plan** is easier for code to follow. Each step names the type of worker it needs:

```python
class Task(BaseModel):
    task_id: int
    description: str
    assigned_to: str        # worker type, e.g. "Researcher" or "Writer"

class Plan(BaseModel):
    goal: str
    steps: list[Task]
```

**How it differs from routing:** a router picks **one next step**. A planner writes a **plan with several steps**.

**More uses (Schmid):** research reports (search → extract → analyze → write), building a feature (plan → code → test → document), and requests such as "Plan a 3-day trip to Paris, book flights and a hotel within my budget."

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

**Also called the reflection pattern.** Schmid uses this name for the same loop. He notes the evaluator can be a **second LLM** or the **same LLM with a different prompt**. For more on self-reflection, see [04](04-agent-architecture-and-planning.md), section 6.

**Two practical tips from his example:**
- Have the evaluator return a **structured verdict**, such as `PASS` or `FAIL` plus `feedback` and `reasoning`. It's safer than searching for a word in free text: the check above would also match "I can't ACCEPT this".
- Ask **specific questions**. His poem evaluator asks "Does it rhyme well? Is it exactly four lines? Is it creative?", not just "Is it good?"

**More uses (Schmid):**
- **Code:** write it, **run it**, and use the errors or test results as feedback.
- **Plans:** write a plan, check whether it is realistic, then improve it.
- **Search:** check that every required detail was found before answering.

---

## Going further: the multi-agent pattern

*This section comes from Philipp Schmid's article, with additions from OpenAI's guide where noted.*

**What it is:** Several separate agents, each with its **own role, knowledge or tools**, work together on one goal. Roles might be Project Manager, Coder, Tester and Critic. Each agent is at least partly **autonomous**: it makes its own decisions within its role.

- **Analogy:** A film crew. The director, camera operator and editor each have their own job, and the film needs all of them.

The main design question is **who is in control?** There are two common answers:

**a) Coordinator (manager):** one central agent assigns tasks, collects the results and gives the final answer. The specialists report back to it.

```mermaid
flowchart TD
    U([User query]) --> PM[Coordinator agent<br/>e.g. project manager]
    PM -->|assign task 1| S1[Specialist agent 1]
    S1 -->|result 1| PM
    PM -->|assign task 2| S2[Specialist agent 2]
    S2 -->|result 2| PM
    PM --> Out([Final output])
```

**b) Swarm (handoffs):** there is no manager. The active agent talks to the user directly. When a request falls outside its job, it makes a **handoff**: it passes control to a better-suited agent, which then talks to the user itself.

```mermaid
sequenceDiagram
    participant U as User
    participant A as Agent 1
    participant B as Agent 2
    U->>A: Request task 1
    A-->>U: Task 1 completed
    U->>A: Request task 2
    Note over A: Not my job: use handoff
    A->>B: Handoff: user needs task 2
    B-->>U: Propose solution 2
    U->>B: Confirm
    B-->>U: Task 2 completed
```

| | Coordinator | Swarm |
|---|---|---|
| Who holds control? | Always the manager | Whichever agent is active |
| Who talks to the user? | The manager | The active agent |
| Everyday picture | A project manager and their team | A phone call transferred between departments |

**Use cases from the article:**
- Building complex software with agents for planning, coding, testing and deployment.
- Debates or brainstorming between different AI **personas** (assigned characters or viewpoints).
- Simulations where agents play different people or groups.
- Writing content together.

**Example: a handoff.** A user asks the **Hotel Agent** for a restaurant table. The Hotel Agent handles only hotels, so it fills in a `handoff` field, and the code starts the Restaurant Agent. *(Based on the article's example. The loop and its limit are added here.)*

```python
PROMPTS = {
    "Hotel Agent": "You ONLY handle hotel bookings. For anything about restaurants, "
                   "set 'handoff' to 'Restaurant Agent'. Otherwise leave it empty.",
    "Restaurant Agent": "You handle restaurant recommendations and bookings. "
                        "Leave 'handoff' empty.",
}

def handle(request, agent="Hotel Agent", max_handoffs=3):
    for _ in range(max_handoffs + 1):            # stops agents passing it around forever
        # run_agent = one LLM call that returns {"handoff": ..., "message": ...}
        reply = run_agent(agent, PROMPTS[agent], request)
        if not reply["handoff"]:
            return reply["message"]              # this agent handled the request
        agent = reply["handoff"]                 # pass control to the next agent
    return "Sorry, no agent could handle this request."

handle("Book a table at an Italian restaurant for 2 people tonight")
# Hotel Agent -> handoff -> Restaurant Agent -> answers the user
```

**What OpenAI's guide adds.** It describes the same two designs as **manager** and **decentralized**:

- **Manager = agents as tools.** The manager calls each specialist **like a normal tool** and gets a result back. Choose it when **one agent should keep control and be the only one talking to the user**. The guide's example is a translation manager:

```python
manager_agent = Agent(                        # OpenAI Agents SDK, shortened
    name="manager_agent",
    instructions="You are a translation agent. You use the tools given to you to translate.",
    tools=[
        spanish_agent.as_tool(tool_name="translate_to_spanish",
                              tool_description="Translate the user's message to Spanish"),
        french_agent.as_tool(tool_name="translate_to_french",
                             tool_description="Translate the user's message to French"),
    ],
)
```

- **Decentralized = handoffs.** A handoff is a **one-way transfer**. The new agent takes over at once and also receives the **latest conversation state**, so the user doesn't have to repeat everything. Choose it when specialists should **fully take over**. A common form is **triage**: a first agent reads the request and sends it to Technical Support, Sales or Orders. You can give the second agent a handoff **back** to the first.

```python
triage_agent = Agent(                         # shortened
    name="Triage Agent",
    instructions="Assess customer queries and direct them to the correct specialized agent.",
    handoffs=[technical_support_agent, sales_assistant_agent, order_management_agent],
)
```

- **Both are graphs.** Agents are the **nodes** (points). The **edges** (connections) are tool calls in the manager design and handoffs in the decentralized one.

**What LangChain's video adds: how much do agents see of each other's work?** It builds three versions. Each agent is a node, and the edges are how they communicate.

| Version | What agents share | Who decides who's next? | Demo |
|---|---|---|---|
| **Collaboration** | **Everything.** One shared message list, including every tool call. | A simple rule: a tool request → run it. "FINAL ANSWER" → stop. Anything else → the other agent's turn. | A researcher finds the UK's GDP and a chart maker draws it |
| **Supervisor** | **Only final answers.** Each agent works in a private scratchpad (its own working notes). | A supervisor LLM picks the next worker, or `FINISH` | A supervisor with a researcher and a coder |
| **Hierarchical teams** | Only each **team's** final answer | A top supervisor over team supervisors | A research team plus a writing team |

- **Analogy:** Collaboration is two people editing one document. A supervisor is a manager who only reads finished reports. Hierarchical teams are a company with departments.
- **The trade-off:** sharing everything lets agents build on each other's steps, but the list gets long. Sharing only results keeps it short, but hides details. In the demo, the supervisor never saw the coder's tool calls.
- **Label the messages.** In a shared list, add each agent's name to its messages, so the next agent knows who said what.
- **Why split at all?** Each agent gets a short prompt, a few tools and even its own model. The video says this can help even if the total set of tools stays the same.
- **Watch the cost.** The hierarchical demo took about **400 seconds** for one short report.

For a full build with specialists that talk to the user, see [16](16-customer-support-agent.md).

**How it differs from the patterns above:**
- **Routing** picks a handler **once**, at the start. In a swarm, **any agent can hand off at any time**.
- **Orchestrator-workers** looks much like the coordinator setup. The difference is one of degree: workers are often single LLM calls doing one subtask, while specialists are agents with their own roles and tools.

> **Don't start here.** Try one agent with good tools first. [Note 01](01-workflows-vs-agents.md) lists the limits that justify several agents.

For real projects, the article recommends looking at **LangGraph Multi-Agent Swarm** or **CrewAI**.

---

## Combining and customizing the patterns

These patterns are **not strict rules**. They are common shapes that you can adjust and **combine**. For example, a router could send hard tickets into a prompt chain, or an orchestrator's workers could each run an evaluator-optimizer loop. A multi-agent system might use routing inside it to assign tasks.

> **Schmid's grouping:** he sorts seven patterns into two groups. **Workflow patterns:** prompt chaining, routing, parallelization. **Agentic patterns:** reflection (= evaluator-optimizer), tool use ([06](06-agent-tool-use.md)), planning (= orchestrator-workers) and multi-agent. Anthropic counts evaluator-optimizer and orchestrator-workers as *workflows*. The patterns are the same; only the labels differ.

> **Same ideas, other names:** Chip Huyen describes these building blocks as **control flows** in a plan ([04](04-agent-architecture-and-planning.md)): **sequential** (like prompt chaining), **parallel** (like parallelization), **if statement** (she notes Anthropic calls this *routing*) and **for loop** (repeat until a condition holds, like the evaluator-optimizer loop). The difference in agents is that **the model decides** the flow at run time.

> **Build them:** [14](14-langgraph-control-flow.md) codes prompt chaining, routing, parallelization and evaluator-optimizer as LangGraph graphs.

The rule from the article: **measure performance and iterate.** Add complexity only when it **clearly improves outcomes**. Schmid agrees: define metrics, measure, find the bottlenecks and failure points, improve, and **don't over-engineer**.

## Common mistakes & misconceptions

- **Mixing up parallelization and orchestrator-workers.** Ask: *who decides the subtasks?* If it's your code, it's parallelization. If the LLM decides for each input, it's orchestrator-workers.
- **Using evaluator-optimizer without clear criteria.** If the evaluator can't say what "better" means, the loop just burns time and money.
- **Routing with weak classification.** If inputs often go to the wrong handler, the specialized prompts don't help.
- **Chaining when one call would do.** Each extra step adds latency. Chain only when it really improves accuracy.
- **Leaving out a stopping condition** in loops. Always cap the number of rounds. The same goes for handoffs between agents.
- **Trusting free-text replies in code.** If code must act on an LLM's answer, use structured output.
- **Mixing up routing and planning.** A router picks one next step. A planner writes several.
- **Sharing every message between all agents by default.** It fills the context. Share only final answers unless the details matter.

## Key takeaways

- **Prompt chaining:** fixed sequence of steps, with optional gates. Trades speed for accuracy.
- **Routing:** classify, then send to a specialized handler. Keeps prompts focused, and can send easy tasks to cheaper models.
- **Parallelization:** **sectioning** (different subtasks at once) or **voting** (same task many times).
- **Orchestrator-workers:** an LLM **plans the subtasks on the fly**. Use it when you can't predict them.
- **Evaluator-optimizer:** generate → critique → revise loop. Needs clear criteria.
- **Multi-agent:** agents with different roles, run by a **coordinator** or by **handoffs** in a swarm. Use it only when one agent isn't enough.
- Use **structured output** whenever code has to act on an LLM's answer.
- The patterns are **combinable building blocks**. Measure, and add complexity only when it helps.

## Sources

- [Building Effective AI Agents — Anthropic (Erik S. & Barry Zhang, Dec 19, 2024)](https://www.anthropic.com/research/building-effective-agents)
- [Zero to One: Learning Agentic Patterns — Philipp Schmid (May 5, 2025)](https://www.philschmid.de/agentic-pattern): structured output, reflection and planning names, multi-agent pattern, extra use cases. Its full code uses the Gemini API, and some of its model names (such as `gemini-2.5-flash-preview-04-17`) are previews from that time, so check for current ones.
- [A Practical Guide to Building Agents — OpenAI (PDF)](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf): manager (agents as tools) and decentralized (handoff) patterns
- [Multi-Agent Workflows — LangChain, *LangGraph (Python)* playlist (YouTube, January 2024)](https://youtu.be/hvAPnpSfSGo): collaboration, supervisor and hierarchical teams. The code uses older LangChain agent classes, but the designs still apply.
- The Anthropic article links to the [Anthropic cookbook](https://platform.claude.com/cookbook/patterns-agents-basic-workflows) for sample implementations of these patterns. *(Not read for these notes.)*
