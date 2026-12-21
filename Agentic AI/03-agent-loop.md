# The Agent Loop: Think, Act, Observe

> **In one line:** An autonomous agent is an LLM using tools **in a loop**, checking real results at each step, until the task is done.
>
> **Level:** Beginner → Intermediate · **Read first:** [02](02-agent-architecture.md)

## The problem

Workflows need you to know the steps in advance. Some problems don't allow that. For example, "fix this bug" could take 2 steps or 40. Agents handle these **open-ended** problems. But they cost more and can go wrong in ways that build on each other. You need to know **when** to use them and **how to make them reliable**.

## Core concepts

### What an autonomous agent is

Anthropic says agents are now showing up in **production** because LLMs have improved at four things:[^anthropic-2024-agents] (§Agents)

1. Understanding complex inputs
2. Reasoning and planning
3. Using tools reliably
4. Recovering from errors

- **Analogy:** A trusted contractor. You explain the job, they ask a few questions, then work on their own. They check their work as they go and call you only when they're stuck or need a decision.

### The agent's life cycle

1. **Start:** a **command** from the user, or an **interactive discussion** to make the task clear.[^anthropic-2024-agents] (§Agents)
2. **Plan and act on its own:** once the task is clear, the agent works independently.
3. **Check against "ground truth":** at every step it checks **real results from the environment**, such as tool outputs or code execution results, to see how it's doing. It doesn't just assume it's right.
4. **Ask a human when needed:** it can pause for human feedback at **checkpoints** or when it hits a **blocker**.
5. **Stop:** usually when the task is complete. It is also common to add **stopping conditions**, such as a maximum number of iterations, so it can't run forever.[^anthropic-2024-agents] (§Agents)

### "Tools in a loop": the code is simple

Agents can handle hard tasks, but the code is usually simple: **an LLM using tools, in a loop, based on feedback from the environment.**[^anthropic-2024-agents] (§Agents)

```mermaid
flowchart LR
    H([Human]) <-->|task / questions| A[LLM]
    A -->|Action: tool call| Env[Environment<br/>tools, files, APIs]
    Env -->|Feedback: results| A
    A -->|Done or max steps| Stop([Stop])
```

Adapted from: [^anthropic-2024-agents] (§Agents)

```python
history = [f"Task: {task}"]
for step in range(MAX_STEPS):                  # stopping condition
    action = llm("\n".join(history) + "\nNext action (or FINISH):")
    if action.startswith("FINISH"):
        break
    result = run_tool(action)                  # ground truth from the environment
    history.append(f"Action: {action}\nResult: {result}")
```

**When does the loop end?** OpenAI's guide calls one full loop a **run**. It lists common **exit conditions**:[^openai-nd-agents] (p. 15)

- The agent calls a special **final-output tool**, or returns a required **structured output**.
- It replies **without calling any tool**, such as a direct message to the user.
- An **error** occurs.
- It reaches the **maximum number of turns**.

Because the loop is so simple, **the quality of the toolset and its documentation decides most of the outcome.**[^anthropic-2024-agents] (§Agents) That's why the article spends a whole appendix on tool design ([06](06-writing-effective-tools.md)).

### The Thought → Action → Observation cycle

When the model writes an explicit **Thought** before each action, the loop is called **ReAct**. Each round has three parts:

| Step | What happens | Who does it |
|---|---|---|
| **Thought** | Decide what the next step should be | The LLM |
| **Action** | Call a tool with arguments | The LLM *writes* the call, the agent code *runs* it |
| **Observation** | Reflect on the tool's response | The result is added to the prompt, and the LLM reads it |

Source: [^huggingface-nd-unit1] ("Understanding AI Agents through the Thought-Action-Observation Cycle")

It works like a **`while` loop**: it keeps going **until the agent's objective is met**.[^huggingface-nd-unit1] ("Understanding AI Agents through the Thought-Action-Observation Cycle")

```mermaid
flowchart LR
    Q([User query]) --> T[Thought<br/>LLM reasons]
    T --> A[Action<br/>tool call]
    A --> O[Observation<br/>tool result added to prompt]
    O --> T
    T -->|goal met| F([Final answer])
```

**The rules live in the system prompt.** In many frameworks, the system message defines:[^huggingface-nd-unit1] ("Understanding AI Agents through the Thought-Action-Observation Cycle")
1. The **agent's behavior**.
2. The **tools** it can use (described as text, see [04](04-agent-tool-use.md)).
3. The **Thought-Action-Observation cycle** itself: the format the LLM must follow.

### Walkthrough: Alfred, the weather agent

User: *"What's the current weather in New York?"* Alfred has a `get_weather` tool.[^huggingface-nd-unit1] ("Understanding AI Agents through the Thought-Action-Observation Cycle")

1. **Thought:** *"The user needs current weather for New York. I have a tool that fetches weather data. First, I need to call the weather API."*
2. **Action:** Alfred writes a JSON command:
   ```json
   {"action": "get_weather", "action_input": {"location": "New York"}}
   ```
3. **Observation:** the tool returns *"Current weather in New York: partly cloudy, 15°C, 60% humidity."* This is **added to the prompt** as real-world feedback.
4. **Updated thought:** *"Now that I have the weather data, I can compile an answer."*
5. **Final action:** *"Final answer: The current weather in New York is partly cloudy with a temperature of 15°C and 60% humidity."*

What this shows:
- **It's a loop.** If the observation had been an error or incomplete, Alfred would go round again and correct course.
- **Tools go beyond static knowledge.** Alfred gets **real-time data**.
- **Dynamic adaptation.** Each observation feeds the next thought.[^huggingface-nd-unit1] ("Understanding AI Agents through the Thought-Action-Observation Cycle")

### Thoughts: the agent's inner monologue

**Thoughts** are the agent's internal reasoning and planning. The LLM analyzes what's in its prompt, **breaks problems into steps**, reflects and adjusts its plan.[^huggingface-nd-unit1] ("Thought: Internal Reasoning and the ReAct Approach")

| Type of thought | Example |
|---|---|
| Planning | "I need to break this into three steps: 1) gather data, 2) analyze trends, 3) generate report" |
| Analysis | "Based on the error message, the issue is the database connection parameters" |
| Decision making | "Given the user's budget, I should recommend the mid-tier option" |
| Problem solving | "To optimize this code, I should first profile it to find bottlenecks" |
| Memory integration | "The user said they prefer Python, so I'll give Python examples" |
| Self-reflection | "My last approach didn't work, I should try a different strategy" |
| Goal setting | "First, I need to establish the acceptance criteria" |
| Prioritization | "The security vulnerability comes before new features" |

Source: [^huggingface-nd-unit1] ("Thought: Internal Reasoning and the ReAct Approach")

*(CoT vs. ReAct and "thinking" models are covered in [09](09-planning.md).)*

### Observations: feedback from the environment

**Observations** are how an agent **sees the results of its actions**. They are signals from the environment, a kind of **tool log**. In this phase the agent:
- **Collects feedback:** did the action succeed?
- **Appends results:** adds the information to its context (its **memory**, at the end of the prompt).
- **Adapts:** uses the updated context for the next thought.[^huggingface-nd-unit1] ("Observe: Integrating Feedback to Reflect and Adapt")

| Type | Examples |
|---|---|
| System feedback | Error messages, success notices, status codes |
| Data changes | Database updates, file changes, state changes |
| Environmental data | Sensor readings, system metrics, resource usage |
| Response analysis | API responses, query results, computation outputs |
| Time-based events | Deadlines reached, scheduled tasks completed |

Source: [^huggingface-nd-unit1] ("Observe: Integrating Feedback to Reflect and Adapt")

**The framework's job after each action:** ① **parse** the action → ② **execute** it → ③ **append** the result as an *Observation*.[^huggingface-nd-unit1] ("Observe: Integrating Feedback to Reflect and Adapt")

### ReAct: the research behind the cycle

**ReAct** combines **reasoning** (writing thoughts in natural language) and **acting** (task-specific actions such as calling a Wikipedia search API) in one loop. The prompt follows a fixed template, adapted here from Weng:[^weng-2023-agents] (§Self-Reflection)

```text
Thought: ...
Action: ...
Observation: ...
... (repeated many times)
```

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

**Results:** the original ReAct paper tested this on **knowledge-intensive tasks** (HotpotQA, FEVER: question answering and fact checking) and **decision-making tasks** (AlfWorld, a text-based household game, and WebShop, a simulated online shop). In both, **ReAct beat an "Act-only" version** with the `Thought:` step removed (Yao et al., 2023, as cited in Weng).[^weng-2023-agents] (§Self-Reflection) Writing the reasoning down makes a real difference.

Huyen points out that the ReAct authors used **"reasoning" to cover both planning and reflection**. At each step the agent **explains its thinking (planning)**, **acts**, then **analyzes the observation (reflection)**, until it decides the task is finished. Interleaving reasoning and action in this way is now **a common pattern for agents**. The loop ends with a final action such as `Act N: Finish [Response to query]`. One of the paper's test sets, **HotpotQA**, is a benchmark of **multi-hop questions**: answering needs facts from several sources chained together.[^huyen-2025-agents] (§Reflection and error correction)

### Example: a coding agent

Anthropic shows the high-level flow of a coding agent:

```mermaid
flowchart TD
    H([Human gives task]) --> Q{Clear enough?}
    Q -->|No| Ask[Ask human to clarify] --> Q
    Q -->|Yes| S[Search files / understand code]
    S --> W[Write code changes]
    W --> T[Run tests]
    T -->|Fail| S
    T -->|Pass| D([Show result to human])
```

Adapted from: [^anthropic-2024-agents] (§Appendix 1: Agents in practice)

The article's own diagram is titled "High-level flow of a coding agent". This one is rebuilt from the article's text, not copied from the image.

Anthropic's own examples:

- A **coding agent that solves SWE-bench tasks**. **SWE-bench** is a benchmark (a standard test set) of real GitHub issues. Solving them means editing many files based only on a task description.[^anthropic-2024-agents] (§Agents)
- The **"computer use" reference implementation**, where Claude uses a computer (screen, mouse, keyboard) to complete tasks.[^anthropic-2024-agents] (§Agents)

## When to use it

| Use an agent when… | Be careful because… |
|---|---|
| The problem is **open-ended** | **Higher cost**: many turns means many LLM calls |
| You **can't predict the number of steps** | **Compounding errors**: one early mistake can lead to more mistakes later |
| You **can't hardcode a fixed path** | You must **trust** the model's decisions over many turns |
| The environment is **trusted** and you want to **scale** the task | |

Source: [^anthropic-2024-agents] (§Agents)

**Safety advice from Anthropic:** test **extensively in sandboxed environments** (isolated setups where mistakes can't cause real damage), and add the right **guardrails** ([21](21-guardrails-and-human-oversight.md)).[^anthropic-2024-agents] (§Agents) For running coding agents safely, see [23](23-designing-agentic-loops.md).

**Why agents need stronger models than simple apps:**

- **Compound mistakes:** each step can go wrong, and the errors multiply. At **95% accuracy per step**, 10 steps succeed only about **60%** of the time, and 100 steps only about **0.6%**.[^huyen-2025-agents] (§Planning)
- **Higher stakes:** with tools, agents can do more impactful things, so failures can be more serious.[^huyen-2025-agents] (§Planning)

```python
print(0.95 ** 10)    # ≈ 0.60 -> 60% chance all 10 steps go right
print(0.95 ** 100)   # ≈ 0.006 -> 0.6% chance all 100 steps go right
```

To catch these failures systematically, see [20](20-agent-failure-modes-and-evaluation.md).

### Where agents work best in practice

Agents add the most value for tasks that:[^anthropic-2024-agents] (§Appendix 1: Agents in practice)

- combine **conversation and action**,
- have **clear success criteria**,
- allow **feedback loops**, and
- include **meaningful human oversight**.

Anthropic highlights two fields:

| | **Customer support** | **Coding agents** |
|---|---|---|
| Why it fits | Conversation flow + need for outside information and actions | Solutions can be **checked with automated tests** |
| Tools / feedback | Pull customer data, order history, knowledge-base articles | Agent repeats its work using **test results** as feedback |
| Actions | Refunds and ticket updates done in code | Code edits across files |
| Measuring success | **Clear resolution** of the user's issue. Some companies charge **only for successful resolutions** (usage-based pricing). | Problem is **well-defined and structured**. Quality can be **measured objectively**. |
| Note | | Anthropic's agents can solve real GitHub issues in **SWE-bench Verified** from the pull-request description alone. But **human review is still crucial**: passing tests doesn't prove the code fits the wider system. |

Source: [^anthropic-2024-agents] (§Appendix 1: Agents in practice)

### The three core principles

Anthropic ends its article with three principles for building agents:[^anthropic-2024-agents] (§Summary)

1. **Simplicity:** keep the agent's design simple.
2. **Transparency:** show the agent's **planning steps** openly, so you can see what it is doing and why.
3. **Careful agent-computer interface (ACI) design:** document and test your tools thoroughly ([06](06-writing-effective-tools.md)).

Frameworks can help you start quickly. As you move to production, **remove abstraction layers** and build with basic parts.[^anthropic-2024-agents] (§Summary)

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| The agent runs forever or burns through its budget | No stopping condition | Cap the number of iterations, and define the exit conditions[^openai-nd-agents] (p. 15) |
| Long tasks usually fail, even though each step looks fine | Errors compound: 95% per step is about 60% over 10 steps[^huyen-2025-agents] (§Planning) | Shorten the task, check ground truth at each step, use a stronger model |
| The agent claims success but nothing changed | It assumed the result instead of reading it | Append the real tool output to the prompt after every action[^anthropic-2024-agents] (§Agents) |
| It works, but costs more than it should | The task has known steps | Use a workflow ([08](08-workflow-patterns.md)) |
| A mistake damages real data | It was never tested in isolation | Test in a sandbox first, then add guardrails[^anthropic-2024-agents] (§Agents) |
| Tests pass, but the change doesn't fit the wider system | Tests don't check everything | Keep human review[^anthropic-2024-agents] (§Appendix 1: Agents in practice) |
| Complex loop code, still poor results | The effort went into the loop, not the tools | Improve the tools and their documentation ([06](06-writing-effective-tools.md)) |

## Playbook checklist

- [ ] Confirm the task is **open-ended**, with steps you can't list in advance.
- [ ] Write the loop: think, act, observe, repeat.
- [ ] Feed back **real results** after every action.
- [ ] Set a **maximum number of steps** and the other exit conditions.
- [ ] Decide when the agent must **stop and ask a human**.
- [ ] Show the agent's **planning steps** in your logs or UI.
- [ ] Write a **clear success check**, such as a test suite or a resolved ticket.
- [ ] Run it in a **sandbox** before it touches anything real.

## Sources

> **Note:** The Anthropic article has an editor's note saying much of the tooling has changed since December 2024. For newer, more detailed tool-design advice, see [06](06-writing-effective-tools.md).

[^anthropic-2024-agents]: Anthropic. "[Building effective agents](https://www.anthropic.com/research/building-effective-agents)." Anthropic, 2024-12-19. Accessed 2026-12-22.
[^huggingface-nd-unit1]: Hugging Face. "[Agents Course, Unit 1: Introduction to Agents](https://huggingface.co/learn/agents-course/unit1/introduction)." Hugging Face, n.d. Accessed 2026-12-22.
[^huyen-2025-agents]: Chip Huyen. "[Agents](https://huyenchip.com/2025/01/07/agents.html)." huyenchip.com, 2025-01-07. Accessed 2026-12-22.
[^openai-nd-agents]: OpenAI. "[A Practical Guide to Building Agents](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)." OpenAI, n.d. Accessed 2026-12-22.
[^weng-2023-agents]: Lilian Weng. "[LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)." Lil'Log, 2023-06-23. Accessed 2026-12-22.
