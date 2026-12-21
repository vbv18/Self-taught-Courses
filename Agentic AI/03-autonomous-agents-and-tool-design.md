# Autonomous Agents and Designing Tools for Them

> **In one line:** An autonomous agent is an LLM using tools **in a loop**, checking real results at each step, until the task is done. How well it works depends mostly on how well its tools are designed.

*Before this note:* [01 — Workflows vs. Agents](01-workflows-vs-agents.md) and [02 — The Five Core Workflow Patterns](02-workflow-patterns.md).

## Why it matters

Workflows need you to know the steps in advance. Some problems don't allow that. For example, "fix this bug" could take 2 steps or 40. Agents handle these **open-ended** problems. But they cost more and can go wrong in ways that build on each other. You need to know **when** to use them and **how to make them reliable**.

## Core concepts

### 1. What an autonomous agent is

The article says agents are now showing up in **production** because LLMs have improved at four things:

1. Understanding complex inputs
2. Reasoning and planning
3. Using tools reliably
4. Recovering from errors

- **Analogy:** A trusted contractor. You explain the job, they ask a few questions, then work on their own. They check their work as they go and call you only when they're stuck or need a decision.

### 2. The agent's life cycle

1. **Start:** a **command** from the user, or an **interactive discussion** to make the task clear.
2. **Plan and act on its own:** once the task is clear, the agent works independently.
3. **Check against "ground truth":** at every step it checks **real results from the environment**, such as tool outputs or code execution results, to see how it's doing. It doesn't just assume it's right.
4. **Ask a human when needed:** it can pause for human feedback at **checkpoints** or when it hits a **blocker**.
5. **Stop:** usually when the task is complete. It is also common to add **stopping conditions**, such as a maximum number of iterations, so it can't run forever.

### 3. "Tools in a loop": simple to build

Agents can handle hard tasks, but the code is usually simple: **an LLM using tools, in a loop, based on feedback from the environment.**

```mermaid
flowchart LR
    H([Human]) <-->|task / questions| A[LLM]
    A -->|Action: tool call| Env[Environment<br/>tools, files, APIs]
    Env -->|Feedback: results| A
    A -->|Done or max steps| Stop([Stop])
```

```python
history = [f"Task: {task}"]
for step in range(MAX_STEPS):                  # stopping condition
    action = llm("\n".join(history) + "\nNext action (or FINISH):")
    if action.startswith("FINISH"):
        break
    result = run_tool(action)                  # ground truth from the environment
    history.append(f"Action: {action}\nResult: {result}")
```

**When does the loop end?** OpenAI's guide calls one full loop a **run**. It lists common **exit conditions**:

- The agent calls a special **final-output tool**, or returns a required **structured output**.
- It replies **without calling any tool**, such as a direct message to the user.
- An **error** occurs.
- It reaches the **maximum number of turns**.

When the model also writes an explicit **Thought** before each action, this loop is called **ReAct** (Thought → Action → Observation). See [note 04](04-agent-architecture-and-planning.md).

Because the loop is so simple, **the quality of the toolset and its documentation decides most of the outcome.** That's why the article spends a whole appendix on tool design (covered below).

### 4. Example: a coding agent

The article shows the high-level flow of a coding agent:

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

*(The article has a diagram titled "High-level flow of a coding agent". This version is rebuilt from the article's text: clarify with the human, act, check results against tests, repeat. It is not a copy of the image.)*

Anthropic's own examples:

- A **coding agent that solves SWE-bench tasks**. **SWE-bench** is a benchmark (a standard test set) of real GitHub issues. Solving them means editing many files based only on a task description.
- The **"computer use" reference implementation**, where Claude uses a computer (screen, mouse, keyboard) to complete tasks.

## How it works: when to use an agent (and when not)

| Use an agent when… | Be careful because… |
|---|---|
| The problem is **open-ended** | **Higher cost**: many turns means many LLM calls |
| You **can't predict the number of steps** | **Compounding errors**: one early mistake can lead to more mistakes later |
| You **can't hardcode a fixed path** | You must **trust** the model's decisions over many turns |
| The environment is **trusted** and you want to **scale** the task | |

> **How fast errors compound:** Chip Huyen's example: at **95% accuracy per step**, a 10-step task succeeds only about **60%** of the time (0.95¹⁰), and a 100-step task about **0.6%**. To catch these failures systematically, see [08 — Failure Modes and Evaluation](08-agent-failure-modes-and-evaluation.md).

**Safety advice from the article:** test **extensively in sandboxed environments** (isolated setups where mistakes can't cause real damage), and add the right **guardrails** ([12](12-guardrails-and-human-oversight.md)). For running coding agents safely, see [13](13-designing-agentic-loops.md).

### Where agents work best in practice

Agents add the most value for tasks that:

- combine **conversation and action**,
- have **clear success criteria**,
- allow **feedback loops**, and
- include **meaningful human oversight**.

The article highlights two fields:

| | **Customer support** | **Coding agents** |
|---|---|---|
| Why it fits | Conversation flow + need for outside information and actions | Solutions can be **checked with automated tests** |
| Tools / feedback | Pull customer data, order history, knowledge-base articles | Agent repeats its work using **test results** as feedback |
| Actions | Refunds and ticket updates done in code | Code edits across files |
| Measuring success | **Clear resolution** of the user's issue. Some companies charge **only for successful resolutions** (usage-based pricing). | Problem is **well-defined and structured**. Quality can be **measured objectively**. |
| Note | | Anthropic's agents can solve real GitHub issues in **SWE-bench Verified** from the pull-request description alone. But **human review is still crucial**: passing tests doesn't prove the code fits the wider system. |

## Designing tools: the agent-computer interface (ACI)

### What a tool is, technically

A **tool** lets the model talk to outside services and APIs. You describe each tool's structure (name, description, parameters) in the API request. When the model wants to use a tool, its response contains a **tool use block**: a structured request like "call `search_orders` with `customer_id=42`". Your code runs it and sends the result back.

**Key idea:** tool definitions are prompts too. Give them **as much prompt-engineering care as your main prompt.**

### ACI vs. HCI

- **HCI (Human-Computer Interface):** how humans use software (buttons, menus). Companies spend a lot of effort on it.
- **ACI (Agent-Computer Interface):** how an *agent* uses tools. The article says to put the **same effort** into ACI.
- **Analogy:** You wouldn't give a new employee a machine with unlabeled buttons. Don't give your agent tools with unclear names either.

### Rule 1: choose formats that are easy for the model

The same action can often be written in several formats, and some are much harder for an LLM:

| Harder for the model | Why | Easier alternative |
|---|---|---|
| File edit as a **diff** | The model must count changed lines for the header *before* writing the new code | Rewrite the whole file |
| Code **inside JSON** | Newlines and quotes need extra **escaping** (`\n`, `\"`) | Code inside Markdown code blocks |

**Tips from the article:**

- Give the model **enough tokens to "think"** before it commits to an answer. (A **token** is a small chunk of text, about a word or part of a word. More room to think means less chance of writing itself into a corner.)
- Keep formats **close to text that occurs naturally on the internet**, because that is what the model has seen most.
- Avoid **formatting "overhead"**, like counting thousands of lines or escaping code strings.

> **Why formats matter so much:** Lilian Weng lists the **unreliable natural-language interface** as a core agent challenge. Models make formatting errors, so much early agent code (such as AutoGPT) was just parsing output. See [note 07](07-agent-case-studies-and-challenges.md).

### Rule 2: make tools obvious

- **Put yourself in the model's shoes.** Is it obvious how to use this tool from its description and parameters alone? If you'd have to think hard, so will the model.
- A good tool definition often includes **example usage**, **edge cases**, **input format requirements** and **clear boundaries from other tools**.
- **Rename parameters and rewrite descriptions** to make them clearer. Write them like a great **docstring** (code documentation) for a **junior developer**. This matters most when many tools look similar.

```python
# Unclear
{"name": "proc", "description": "Processes data", "parameters": {"p": "string"}}

# Clear
{"name": "read_file",
 "description": "Return the full text of one file. Use list_dir first if you "
                "don't know the path. Does not work on folders.",
 "parameters": {"absolute_path": "Absolute path, e.g. /repo/src/app.py"}}
```

### Rule 3: test, then poka-yoke

- **Test how the model uses your tools.** Run many example inputs (the article suggests Anthropic's **Playground**, a tool for trying out prompts, [Playground | Claude Platform](https://platform.claude.com/workspaces/default/messages/playground)), look at the mistakes and improve the tools.
- **Poka-yoke your tools.** *Poka-yoke* is a Japanese term for "mistake-proofing". Design things so errors are hard to make, like a USB plug that only fits one way. For tools, change the arguments so that mistakes become **hard or impossible**.

**Real example from the article (SWE-bench agent):** the team spent **more time improving tools than the overall prompt**. The model kept making mistakes with **relative file paths** (like `src/app.py`) after it had moved out of the root directory. The fix was to make the tool **require absolute paths** (like `/repo/src/app.py`). After that, the model used it **flawlessly**.

## The three core principles

The article ends with three principles for building agents:

1. **Simplicity:** keep the agent's design simple.
2. **Transparency:** show the agent's **planning steps** openly, so you can see what it is doing and why.
3. **Careful ACI design:** document and test your tools thoroughly.

Also: frameworks can help you start quickly. But as you move to production, **remove abstraction layers** and build with basic parts.

## Common mistakes & misconceptions

- **"Agents need complex code."** Usually it's just an LLM, tools and a loop. The hard part is the tools.
- **Using an agent for a task with known steps.** A workflow would be cheaper and more predictable.
- **No stopping condition.** Always cap the number of iterations.
- **Skipping sandbox testing.** Errors compound, so test in a safe place first.
- **Poor tool descriptions.** Vague names and parameters cause most agent mistakes.
- **"Tests passed, so it's done."** For coding agents, human review is still needed.

## Key takeaways

- An **agent** = an LLM using tools **in a loop**, guided by **ground-truth feedback** from the environment.
- Use agents for **open-ended** tasks with unpredictable steps, in **trusted** environments.
- Risks: **higher cost** and **compounding errors**. Test in **sandboxes**, add **guardrails** and **stopping conditions**.
- Agents fit best when there is **conversation + action**, **clear success criteria**, **feedback loops** and **human oversight**. Customer support and coding are strong examples.
- Treat tool definitions as prompts. Invest in the **ACI** as much as in a human UI.
- Choose **natural, low-overhead formats**. Write tool docs for a **junior developer**. **Poka-yoke** your arguments.
- The three principles: **simplicity, transparency, careful ACI design**.

## Sources

- [Building Effective AI Agents — Anthropic (Erik S. & Barry Zhang, Dec 19, 2024)](https://www.anthropic.com/research/building-effective-agents), including Appendix 1 (Agents in practice) and Appendix 2 (Prompt engineering your tools)
- [A Practical Guide to Building Agents — OpenAI (PDF)](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf): exit conditions

> **Note:** The article's editor's note says much of the tooling has changed since December 2024. For newer, more detailed tool-design advice (names, schemas, descriptions, responses and errors), see [11 — Writing Effective Tools for Agents](11-writing-effective-tools.md).
