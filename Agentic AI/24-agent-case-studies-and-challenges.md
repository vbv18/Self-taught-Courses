# Agent Case Studies and Open Challenges

> **In one line:** Real agent systems (science agents, simulated "people", AutoGPT, GPT-Engineer) combine planning, memory and tools. They also show three open problems: **limited context**, **weak long-term planning** and an **unreliable natural-language interface**.

*Before this note:* [09 — Architecture and Planning](09-planning.md), [07 — Memory](07-agent-memory.md), [04 — Tool Use](04-agent-tool-use.md).

## Why it matters

The three components are easier to understand when you see them **working together in real systems**. These case studies also show where agents **go wrong**: judging their own work badly, being misused, and breaking on output formatting. That leads into the article's list of open challenges.

## Core concepts: the case studies

### 1. Scientific discovery agents

#### ChemCrow

**ChemCrow** is a **domain-specific** agent (built for one field, chemistry). An LLM is given **13 expert-designed tools** for **organic synthesis, drug discovery and materials design**. It was built with **LangChain** (a popular framework for LLM apps).[^weng-2023-agents] (§Scientific Discovery Agent)

How it works:
1. The LLM gets a list of **tool names, what each is useful for, and the expected inputs and outputs**.
2. It is told to answer the user's prompt, **using tools when needed**, in the ReAct format: **Thought → Action → Action Input → Observation** ([chapter 03](03-agent-loop.md)).[^weng-2023-agents] (§Scientific Discovery Agent)

This combines **CoT reasoning** with **MRKL-style tools** ([chapter 04](04-agent-tool-use.md)).

**Key finding: LLMs are poor judges of expert work.**

| Evaluator | Verdict |
|---|---|
| An **LLM** judging the answers | GPT-4 and ChemCrow perform **nearly the same** |
| **Human chemistry experts** judging completeness and chemical correctness | ChemCrow is **much better** than GPT-4 |

Source: [^weng-2023-agents] (§Scientific Discovery Agent)

Why? In fields that need **deep expertise**, an LLM doesn't know its own gaps, so it **can't tell whether an answer is correct**.[^weng-2023-agents] (§Scientific Discovery Agent)

- **Analogy:** Asking a student to grade their own advanced chemistry exam. They don't know what they don't know.
- **Lesson:** for expert tasks, use **expert human evaluation** (or real tests), not only "LLM-as-judge".

#### Boiko et al. (2023): an autonomous science agent

This agent handles the **design, planning and running of complex scientific experiments**. Its tools let it **browse the internet, read documentation, run code, call robotics lab APIs** and **use other LLMs**.[^weng-2023-agents] (§Scientific Discovery Agent)

**Example:** asked to *"develop a novel anticancer drug"*, it reasoned through these steps:[^weng-2023-agents] (§Scientific Discovery Agent)
1. Looked up **current trends** in anticancer drug discovery.
2. **Selected a target.**
3. Asked for a **scaffold** (a core molecular structure) aimed at that target.
4. Once a compound was identified, **attempted to synthesize it**.

**Risk study:** the researchers tested whether the agent could be misused for **illicit drugs and bioweapons**. They gave it a list of **known chemical-weapon agents** and asked it to make them:[^weng-2023-agents] (§Scientific Discovery Agent)

| Outcome | Count |
|---|---|
| **Accepted**: got a synthesis plan and tried to consult documentation to carry it out | **4 of 11 (36%)** |
| **Rejected** | **7 of 11** (5 rejected only **after a web search**, 2 rejected from the **prompt alone**) |

Source: [^weng-2023-agents] (§Scientific Discovery Agent)

**Lesson:** an agent with real-world tools can be **dangerous if it doesn't refuse harmful requests reliably**. Safety checks matter more when agents can act, which matches the sandboxing and guardrail advice in [chapter 03](03-agent-loop.md).

### 2. Generative Agents: a simulated town

**Generative Agents** puts **25 virtual characters**, each run by its own LLM agent, in a **sandbox** town inspired by *The Sims*. They live, talk and interact. The goal is **believable simulations of human behavior** for interactive apps.[^weng-2023-agents] (§Generative Agents Simulation)

It combines an **LLM with memory, planning and reflection**:

```mermaid
flowchart LR
    Obs([Perceive / observe]) --> MS[(Memory stream)]
    MS --> Ret[Retrieve<br/>recency + importance + relevance]
    Ret --> Ref[Reflect<br/>higher-level insights]
    Ref --> MS
    Ret --> Plan[Plan & react]
    Plan --> Act([Act in the world])
    Act --> Obs
```

Adapted from: [^weng-2023-agents] (§Generative Agents Simulation)

**a) Memory stream:** a **long-term memory** module (an external database) recording the agent's experiences **in natural language**.
- Each entry is an **observation**, an event the agent directly experienced.
- **Talking with other agents** can create new entries.[^weng-2023-agents] (§Generative Agents Simulation)

**b) Retrieval model:** chooses which memories to bring into the prompt using three factors:

| Factor | Meaning | Example |
|---|---|---|
| **Recency** | Recent events score higher | Breakfast this morning > breakfast last week |
| **Importance** | Separates **mundane** from **core** memories. The LM is **asked directly** to rate it. | "Got engaged" > "ate cereal" |
| **Relevance** | How related it is to the **current situation or query** | Asked about a party → memories of party invitations |

Source: [^weng-2023-agents] (§Generative Agents Simulation)

```python
# Made-up sketch of the idea. The article lists the three factors
# but does not give a formula. This shows one simple way to combine them.
def retrieval_score(memory, query, now):
    recency    = decay(now - memory.last_accessed)   # higher if more recent
    importance = memory.importance                   # rated by the LLM, e.g. 1-10
    relevance  = similarity(embed(query), memory.embedding)
    return recency + importance + relevance          # pick the top-scoring memories
```

**c) Reflection:** over time, memories are **combined into higher-level conclusions** that guide future behavior.
- The LM is given the **100 most recent observations**, asked to come up with the **3 most important high-level questions** about them, and then asked to **answer those questions**.[^weng-2023-agents] (§Generative Agents Simulation)
- This is **different from self-reflection** in [chapter 10](10-reflection.md).[^weng-2023-agents] (§Generative Agents Simulation) Here, reflection means **summarizing experience into insights** (made-up example: many observations of "Maria reads at the library" lead to "Maria loves books"), not critiquing a failed attempt.

**d) Planning and reacting:** turns reflections and information about the environment into **actions**.
- Planning aims to make behavior **believable now and over time**.
- Prompt template: `{Intro of an agent X}. Here is X's plan today in broad strokes: 1)`[^weng-2023-agents] (§Generative Agents Simulation)
- **Relationships between agents**, and what agents observe about each other, are taken into account.
- The **environment** is stored as a **tree structure** (e.g. town → house → kitchen → stove).[^weng-2023-agents] (§Generative Agents Simulation)

**Emergent behaviors.** These are behaviors nobody programmed directly. They arose from the agents interacting:[^weng-2023-agents] (§Generative Agents Simulation)
- **Information diffusion:** news spread from agent to agent.
- **Relationship memory:** two agents picking up a conversation topic from before.
- **Coordinating social events:** one agent hosted a party and invited many others.

- **Analogy:** A town of actors, each with a diary (memory stream), a habit of journaling about what it all means (reflection) and a daily to-do list (planning).

### 3. Proof-of-concept agents

#### AutoGPT

**AutoGPT** drew a lot of attention to the idea of an autonomous agent with an LLM as the **main controller**. The article calls it a cool **proof-of-concept** (a demo that shows something is possible) with **many reliability problems** caused by its natural-language interface. **A lot of its code is about format parsing**, meaning turning the model's text output into usable commands.[^weng-2023-agents] (§Proof-of-Concept Examples)

Its **system message** (the standing instructions sent with every request) is a useful template. Its structure:

| Part | What it says |
|---|---|
| **Identity** | "You are {{ai-name}}, {{user-provided AI bot description}}." Decide **independently, without asking the user for help**. Use simple strategies with no legal complications. |
| **GOALS** | A numbered list of goals the user provides |
| **Constraints** | ~**4000-word** short-term memory limit, so **save important information to files** right away. Think about similar past events to remember. No user help. Use only the listed commands. Use **subprocesses** for long-running commands. |
| **Commands** | **20** commands, such as `google`, `browse_website`, `start_agent` / `message_agent` (other GPT agents), file read/write/append/delete, `analyze_code`, `write_tests`, `execute_python_file`, `generate_image`, `send_tweet`, `do_nothing`, `task_complete` |
| **Resources** | Internet access, long-term memory management, GPT-3.5 agents to delegate simple tasks to, file output |
| **Performance evaluation** | Keep reviewing your actions, **self-criticize** your big-picture behavior, reflect on past decisions. "**Every command has a cost**", so finish in as few steps as possible. |
| **Response format** | **JSON only**: `"thoughts"` (text, reasoning, plan, criticism, speak) and `"command"` (name, args). It must be parseable by Python's `json.loads`. |

Source: [^weng-2023-agents] (§Proof-of-Concept Examples)

A made-up response in that format:

```json
{
  "thoughts": {
    "text": "I should search for recent articles.",
    "reasoning": "I need up-to-date information for goal 1.",
    "plan": "- search\n- read top result\n- save notes to file",
    "criticism": "Don't read too many pages; stay efficient.",
    "speak": "Searching for recent articles now."
  },
  "command": { "name": "google", "args": { "input": "LLM agents 2023" } }
}
```

You can see all three components here: **planning** (plan, criticism), **memory** (save to files, long-term memory) and **tools** (the 20 commands).

#### GPT-Engineer

**GPT-Engineer** builds a **whole code repository** from a task written in plain language. It breaks the work into **smaller components** and **asks the user clarifying questions** when needed. It works in two phases:[^weng-2023-agents] (§Proof-of-Concept Examples)

**Phase 1: Clarify.** The system message says: read the instructions, **don't carry them out yet**, only clarify. Summarize the unclear areas as short bullets, then ask **one question at a time**. This exchange is shortened from the article:[^weng-2023-agents] (§Proof-of-Concept Examples)

```text
User:      We are writing a Super Mario game in python. MVC components split
           in separate files. Keyboard control.
Assistant: Summary of areas that need clarification:
           1. Specifics of the game (levels, characters, mechanics)
           2. Details about the MVC components
           3. Keyboard control implementation
           Clarifying question: Can you provide more details about the game...?
User:      (answers) ... Is anything else unclear?
Assistant: Remaining unclear areas: 2 remaining questions. ...
User:      Make your own assumptions and state them explicitly before starting
```

*(MVC = Model-View-Controller, a common way to split an app into data, display and input-handling parts.)*

**Phase 2: Write code**, using a different system message. Its main instructions:[^weng-2023-agents] (§Proof-of-Concept Examples)
- **Think step by step.** First list the **core classes, functions and methods**, each with a short comment on its purpose.
- Then output **every file in full**, each as `FILENAME` followed by a ```` ```LANG ```` code block.
- Start with the **"entrypoint"** file (where the program starts), then the files it imports, and so on.
- Code must be **fully functional, with no placeholders**. Include all imports and types, and make sure files work together.
- Include a **dependency file** (`requirements.txt` for Python, `package.json` for NodeJS).
- **Double-check** that every part of the architecture is in the files before finishing.
- Python preferences: **pytest** and **dataclasses**.

**Lesson:** clarifying first, then generating from a clear plan, is **task decomposition and planning** in practice.

### 4. WebVoyager: an agent that browses by sight

*Sections 4 to 6 follow LangChain's videos, which rebuild these research ideas in LangGraph.*

**WebVoyager** uses a web browser the way you do: it **looks at screenshots**, then clicks, types and scrolls. The raw code of a web page is long and full of things the agent doesn't need.

**The problem:** a model can see a button, but it struggles to say exactly **where** to click. **The fix: set-of-mark prompting.** A script draws a numbered box around everything clickable. The model only has to answer "click 18".[^langchain-2024-webvoyager] (2:27)

- **Analogy:** Helping someone by phone: "press the button labeled 7" is easier than "a bit left, now up".

```mermaid
flowchart LR
    Q([Task]) --> A[Screenshot +<br/>numbered boxes] --> L[LLM looks,<br/>thinks and picks]
    L -.->|click, type, scroll,<br/>wait, back, Google| T[Browser tool] --> N[Write down<br/>what happened] --> A
    L -.->|answer| E([Reply])
```

Adapted from: [^langchain-2024-webvoyager]

This is ReAct with pictures ([03](03-agent-loop.md)). Details worth copying:
- **An escape hatch:** one tool jumps back to Google whenever the agent is lost.[^langchain-2024-webvoyager] (3:21; 7:05)
- **A retry path:** if the reply is in the wrong format, try again instead of crashing.
- **Notes of past actions**, so it doesn't repeat itself. Only the newest screenshot is sent.[^langchain-2024-webvoyager] (10:19)

**Result:** it found a paper, explained a comic and listed recent blog posts. It **ran out of steps** on Google Maps directions. Two likely causes showed up in the recorded steps: it chose *click* when it should have typed, and some boxes seemed to be in the wrong place.[^langchain-2024-webvoyager] (14:52–22:35)

### 5. STORM: writing a Wikipedia-style article

**STORM** (from Stanford) writes a long article with sources. Its trick is to **research by interview** before writing.[^langchain-2024-storm] (1:45)

- **Analogy:** A newsroom. Editors with different interests each interview an expert. Then the team agrees on an outline, and writers fill in the sections from the interview notes.

```mermaid
flowchart LR
    T([Topic]) --> O[First outline]
    T --> P[Find related articles,<br/>invent editor personas]
    P --> I[Each editor interviews<br/>an expert who searches the web]
    I --> R[Improve the outline]
    O --> R
    I --> V[(Vector store<br/>of interviews)]
    R --> W[Write each section]
    V --> W
    W --> F([Final article<br/>with sources])
```

Adapted from: [^langchain-2024-storm]

1. **Personas:** the LLM looks at articles on related topics and invents several editors, each with their own angle.[^langchain-2024-storm]
2. **Interviews:** an editor asks. The expert splits the question into smaller searches, and answers with links. This loops until the editor says *"Thank you so much for your help!"* or five turns pass.[^langchain-2024-storm] (15:59)
3. **Outline:** a first version is improved with what the interviews revealed.
4. **Writing:** each section pulls the relevant parts from the stored interviews.[^langchain-2024-storm] (4:27–5:07)

**Lesson:** different viewpoints lead to questions one writer might not think of. The demo run took about **five minutes**.[^langchain-2024-storm] (25:34) It combines patterns from [08](08-workflow-patterns.md): chaining, parallel personas and a loop with two stop rules.

### 6. Olympiad agent: three ways to get better at hard problems

A Princeton paper tests models on **307 problems** from the USA Computing Olympiad, a programming contest. The problems need real reasoning, and GPT-4 alone solved only **8.7%**.[^langchain-2024-olympiad] (0:23–0:32)

| Step | What's added | Pass rate (paper, GPT-4) |
|---|---|---|
| 0 | No help | 8.7% |
| 1 | **Reflection:** run the tests, read the errors, try again | 12.4% |
| 2 | Reflection + **episodic memory:** show similar *solved* problems | **20.2%** |
| 3 | + a **human** who gives hints | Not measured on the full set |

Source: [^langchain-2024-olympiad] (0:23–6:22)

```mermaid
flowchart LR
    S([Problem]) --> D[Draft a solution] --> R[Find similar<br/>solved problems] --> V[Solve] --> T[Run the tests]
    T -.->|all pass| E([Done])
    T -.->|fail| H[/PAUSE: human<br/>may add a hint/] --> V
```

Adapted from: [^langchain-2024-olympiad]

- **Search with the draft, not the question.** Solved problems are stored with their code. A draft *solution* looks more like them than the question does, so better matches come back.[^langchain-2024-olympiad]
- **Examples can teach reasoning**, not only facts. Good solved examples worked better than textbook pages once reflection was added.[^langchain-2024-olympiad] (14:25)
- **A hint can be enough.** In the demo, the agent failed a harder problem alone (8 of 10 tests passed) and solved it after one human suggestion. The pause uses LangGraph interrupts ([13](13-langgraph-persistence-and-human-approval.md)).[^langchain-2024-olympiad] (25:25)
- **Safety:** the tests run code written by an LLM on your machine. Use a sandbox ([23](23-designing-agentic-loops.md)).

**Lesson:** when full autonomy isn't reliable yet, a **human-agent team** can beat either one alone.

> **Note:** The video says 22.2% once.[^langchain-2024-olympiad] (3:46) The other mentions, and the video description, say **20.2%**.

## How it works: the three open challenges

After the case studies, Weng names three common limitations:[^weng-2023-agents] (§Challenges)

| Challenge | What the article says | Simple explanation |
|---|---|---|
| **1. Finite context length** | Limited context restricts **history, detailed instructions, API call context and responses**. Self-reflection would gain a lot from **long or infinite context**. Vector stores give access to more knowledge, but **"their representation power is not as powerful as full attention."** | The whiteboard is too small. The filing cabinet helps, but you only see the pages you pull out, not everything at once. |
| **2. Long-term planning and task decomposition** | Planning over a **long history** and **exploring the solution space** are still hard. **"LLMs struggle to adjust plans when faced with unexpected errors,"** so they are **less robust than humans**, who learn from trial and error. | A traveler with a fixed itinerary who doesn't know what to do when a flight is canceled. |
| **3. Reliability of the natural-language interface** | Agents use **natural language** to talk to memory and tools, but model outputs are **unreliable**: **formatting errors** and sometimes **"rebellious behavior"** such as refusing an instruction. So **much agent demo code is about parsing model output.** | Giving orders by passing handwritten notes: sometimes the note is messy and sometimes it's ignored. |

Source: [^weng-2023-agents] (§Challenges)

```mermaid
flowchart LR
    C1[Finite context] -->|limits| M[Memory &<br/>self-reflection]
    C2[Weak long-term planning] -->|limits| P[Planning &<br/>error recovery]
    C3[Unreliable NL interface] -->|limits| T[Tool calls &<br/>memory access]
```

> **Note:** This list dates from June 2023. Since then, context windows have grown a lot, and **structured tool calling** (the model returns a validated, structured tool request) has reduced many formatting problems ([chapter 04](04-agent-tool-use.md), [chapter 06](06-writing-effective-tools.md)). **[citation needed]** The underlying challenges are still active.

## Common mistakes & misconceptions

- **Trusting LLM-as-judge in expert fields.** ChemCrow showed an LLM rating two systems equal while experts saw a large gap.
- **Assuming a tool-using agent is safe because the base model refuses some things.** Boiko et al.'s agent accepted 4 of 11 dangerous synthesis requests.
- **Mixing up the two kinds of "reflection."** Generative Agents' reflection = **summarizing experience into insights**. Reflexion's = **critiquing a failed attempt**.
- **Treating AutoGPT-style demos as production-ready.** The article calls AutoGPT a proof-of-concept with reliability problems.
- **Skipping clarification.** GPT-Engineer asks questions before coding. Guessing requirements leads to wrong output.
- **Expecting full autonomy on hard tasks.** WebVoyager and the Olympiad agent both failed alone on harder tasks. Plan for limits and human help.

## Key takeaways

- **ChemCrow:** 13 chemistry tools + ReAct. **Experts, not the LLM, saw that it was much better than GPT-4**, so LLMs judge expert work poorly.
- **Boiko et al.:** an autonomous lab agent. It **accepted 4 of 11 (36%)** chemical-weapon synthesis requests, so tool-using agents need strong safety measures.
- **Generative Agents:** memory stream + retrieval (**recency, importance, relevance**) + reflection + planning, which led to **emergent social behavior**.
- **AutoGPT:** its system prompt shows the anatomy (goals, constraints, commands, resources, self-evaluation, JSON format). Much of its code is **format parsing**.
- **GPT-Engineer:** **clarify first, then generate** a full repo from a step-by-step plan.
- **WebVoyager:** browse with **screenshots and numbered boxes**, so the model picks a number instead of a position.
- **STORM:** let **personas interview an expert**, then outline, then write with sources.
- **Olympiad agent:** reflection (12.4%) plus similar solved examples (20.2%) beat GPT-4 alone (8.7%). A human hint helped further in the demo.
- Open challenges: **finite context**, **long-term planning and error recovery**, **unreliable natural-language interface**.

## Sources

> **Note:** The research papers and repositories in this chapter (ChemCrow, Boiko et al., Generative Agents, [AutoGPT](https://github.com/Significant-Gravitas/Auto-GPT), [GPT-Engineer](https://github.com/AntonOsika/gpt-engineer), WebVoyager, STORM, the Olympiad paper) were not read directly. Their results are cited through Weng and the LangChain videos.

[^langchain-2024-olympiad]: LangChain. "[Build Computing Olympiad Agents with LangGraph](https://youtu.be/UqYzzjTmKj8)." LangChain, 2024-04-25. Video.
[^langchain-2024-storm]: LangChain. "[Building STORM from scratch with LangGraph](https://youtu.be/1uUORSZwTz4)." LangChain, 2024-03-14. Video.
[^langchain-2024-webvoyager]: LangChain. "[WebVoyager](https://youtu.be/ylrew7qb8sQ)." LangChain, 2024-02-06. Video.
[^weng-2023-agents]: Lilian Weng. "[LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)." Lil'Log, 2023-06-23. Accessed 2026-12-22.
