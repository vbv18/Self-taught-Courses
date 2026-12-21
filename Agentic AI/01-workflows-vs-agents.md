# Workflows vs. Agents: The Basics of Agentic Systems

> **In one line:** An *agentic system* uses an AI language model to get work done. In a **workflow**, your code decides the steps. In an **agent**, the model decides the steps itself.

## Why it matters

"AI agent" means different things to different people. Some people mean a fully independent AI that works alone for hours. Others mean a fixed script that calls an AI a few times. If you don't know which one you are building, you may build something too complex, too slow or too expensive.

Anthropic worked with dozens of teams building these systems. The teams that did best **did not** use complex frameworks. They used **simple patterns that fit together like building blocks**.[^anthropic-2024-agents] This note gives you the vocabulary and the decision rules. The next notes cover the patterns.

## Core concepts

### 1. The LLM call

An agentic system is built from **LLM calls**: you send a **prompt** (your instructions and input) and get back a **response**. [00](00-how-llms-work.md) explains how an LLM produces that text.

- **Analogy:** A very well-read assistant. You hand them a note and they write a reply.[^campusx-2025-genai] (1:01:18)

```python
# llm() stands in for any model API call (Claude, GPT, ...).
# It takes a prompt string and returns the model's text reply.
answer = llm("Summarize this email in one sentence: ...")
```

### 2. Agentic system: the umbrella term

Anthropic uses **agentic systems** as the umbrella term for every kind of setup where an LLM does multi-step work. Underneath it are two kinds:[^anthropic-2024-agents] (§What are agents?)

| | **Workflow** | **Agent** |
|---|---|---|
| Definition (from the article) | "Systems where LLMs and tools are orchestrated through **predefined code paths**." | "Systems where LLMs **dynamically direct their own processes and tool usage**", keeping control over how they do the task. |
| Who decides the next step? | Your code (fixed in advance) | The LLM (decided while running) |
| Predictability | High. It runs the same way every time. | Lower. The path can change for each task. |
| Best for | Well-defined tasks with known steps | Open-ended tasks where you can't predict the steps |
| Analogy | A recipe: step 1, step 2, step 3 | A chef handed a goal: "make dinner from what's in the fridge" |

Source: [^anthropic-2024-agents] (§What are agents?)

> **Orchestrated** means arranged and coordinated by something outside the model. In a workflow, your program is the conductor.

**Technical example.** Here is the same goal, "answer a customer question", built both ways:

```python
# WORKFLOW: the code decides the path.
category = llm(f"Classify as 'refund' or 'tech': {question}")
if category == "refund":
    reply = llm(f"Write a refund reply: {question}")
else:
    reply = llm(f"Write a tech-support reply: {question}")

# AGENT: the model decides the path, in a loop.
while not done:
    action = llm(f"Goal: {question}. History: {history}. What next?")
    result = run_tool(action)        # e.g. look up order, issue refund
    history.append((action, result))
    done = action == "finish"
```

#### The Hugging Face course's beginner-friendly definition

The **Hugging Face Agents Course** introduces agents through **Alfred**, a butler agent. You say, *"Alfred, I would like a coffee please."*
1. Alfred **understands natural language**, so he grasps the request.
2. He **reasons and plans**: go to the kitchen → use the coffee machine → brew the coffee → bring it back.
3. He **acts using tools he knows about**: the coffee machine.
4. He brings you the coffee.[^huggingface-nd-unit1] ("What is an Agent?")

The course defines an agent as a system that uses an AI model to interact with its environment and reach a goal set by the user. It combines reasoning, planning and actions, often through external tools.[^huggingface-nd-unit1] ("What is an Agent?")

It's called an agent because it has **agency**: the ability to **act on its environment**.[^huggingface-nd-unit1] ("What is an Agent?") Think of two parts:

| Part | What it is | Analogy |
|---|---|---|
| **Brain** (the AI model) | Does the **reasoning and planning**, and decides **which actions to take** | Your mind |
| **Body** (capabilities and tools) | **Everything the agent is equipped to do**. Its possible actions depend on its equipment. | Humans can't "fly" (no wings) but can "walk", "run", "jump" and "grab" |

Source: [^huggingface-nd-unit1] ("What is an Agent?")

- The brain is usually an **LLM** (text in, text out). It can also be a **VLM (Vision Language Model)**, an LLM that also understands images.[^huggingface-nd-unit1] ("What is an Agent?")
- **LLMs can only produce text.** So how does ChatGPT make images? Its developers added **tools** (such as an image generator) that the LLM can call.[^huggingface-nd-unit1] ("What is an Agent?") See [04](04-agent-tool-use.md).
- **Actions ≠ tools.** An action (such as "make coffee") may use **several tools**.[^huggingface-nd-unit1] ("What is an Agent?")

**Everyday agents:**[^huggingface-nd-unit1] ("What is an Agent?")
- **Personal assistants** (Siri, Alexa, Google Assistant): understand your request, look things up, set reminders, send messages, control smart devices.
- **Customer-service chatbots:** answer questions, guide troubleshooting, open tickets in internal databases, even complete transactions.
- **Video-game NPCs** (non-player characters): instead of following rigid **behavior trees** (pre-scripted decision rules), they respond to context and adapt to the player.

> **Other definitions of "agent":** Chip Huyen uses the broader, classic AI definition: *anything that perceives its environment and acts on it*.[^huyen-2025-agents] (§Agent Overview) By that definition, ChatGPT and even a RAG system count as agents, and she notes that "most agents are multi-agent". She says her framing matches Anthropic's in concept but uses different terms.[^huyen-2025-agents] So when you read "agent", check which definition the author means. See [02](02-agent-architecture.md).

### 3. From generative AI to agentic AI: one problem, four solutions

CampusX explains agentic AI by solving **one real task four times**, adding one ability each time. Each fix removes one problem, and the last version is an agent.[^campusx-2025-genai] (20:08–50:28)

CampusX defines agentic AI as AI that takes a goal from a user and works toward it on its own, with little human guidance. It plans, acts, adapts to changes and asks for help only when needed.[^campusx-2025-agentic] (1:31)

**Reactive vs. proactive.** A **reactive** system only responds to what you ask, at the moment you ask it. A **proactive** system takes the initiative and works out the next step itself.
- **Analogy (the video's Goa trip):** with a GenAI chatbot, you ask one question at a time. "Best way to reach Goa on the 15th?" → "Fly." "Which hotels?" → a list. "What to see, given the weather?" → a list. Every answer covers exactly what you asked, no more. With an agentic system, you only say *"I want to go to Goa between these dates"*. It works out transport, hotels and an itinerary on its own and brings you the results.[^campusx-2025-agentic] (3:00)

**The task:** you are an **HR recruiter** and must hire a **remote backend engineer with 2–4 years of experience**. The steps: write a **job description (JD)** → post it on job sites (LinkedIn, Naukri) → **shortlist** applicants from their resumes → schedule and conduct **interviews** → send an **offer letter** → **onboard** the new hire.[^campusx-2025-genai] (17:40)

```mermaid
flowchart LR
    A["1 - Plain LLM chatbot<br/>writes text on request"] -->|"+ company documents"| B["2 - RAG chatbot<br/>company-specific advice"]
    B -->|"+ tools / APIs"| C["3 - Tool-augmented chatbot<br/>can take actions"]
    C -->|"+ goal, planning, memory,<br/>adapting"| D["4 - Agentic AI<br/>pursues the goal itself"]
```

Adapted from: [^campusx-2025-genai] (20:08–50:28)

**Stage 1: a plain LLM chatbot (GenAI).** You ask it, step by step, to draft the JD, suggest job sites, give screening advice, draft the interview email, generate a question bank and draft the offer letter. It helps at every step, but four problems remain:[^campusx-2025-genai] (20:08–31:47)

| # | Problem | What it means here |
|---|---|---|
| 1 | **Reactive** | You drive every step. It never says what should happen next. |
| 2 | **No memory / not context-aware** | Come back three days later and it has forgotten the JD. You have to paste it again. |
| 3 | **Generic advice** | Its JD would suit any company, not yours. It knows nothing about your company. |
| 4 | **Can't take actions** | It writes the JD and the emails, but **you** have to post the JD and send the emails. |

Source: [^campusx-2025-genai] (28:58)

**Stage 2: a RAG chatbot.** You connect the chatbot to your company's **knowledge base**, so it answers by first looking up your own documents. This is **RAG (Retrieval-Augmented Generation)**: retrieve the relevant documents, then generate the answer.[^campusx-2025-genai] (31:47) The knowledge base includes:
- **Past JDs:** high-performing ones (many applicants), plus variants such as remote vs. in-office and junior vs. senior.
- **The hiring playbook:** which job sites worked best, best practices, **internal salary bands**, what to look for when shortlisting, and a **bank of past interview questions**.
- **Onboarding documents:** offer-letter and welcome-email templates, and employee policies.

Now you say "hire a backend engineer" and it already knows your stack (Python, Django) and the salary for 2–4 years of experience. It can also rank the uploaded resumes. ✅ This solves **problem 3 (generic advice)**. Problems 1, 2 and 4 remain.[^campusx-2025-genai] (31:47–40:13)

**Stage 3: a tool-augmented chatbot.** You connect **tools**: a **LinkedIn API**, a **resume parser** (reads PDF resumes), a **calendar API**, a **mail API** and your **HRMS** (HR management software). Now it can act. It posts the JD, checks how many people applied, downloads and screens resumes, finds a free slot in your calendar, sends invites and offer letters, and starts onboarding through the HRMS (contract, official email ID, laptop, KT session, where KT means "knowledge transfer"). ✅ This solves **problem 4 (actions)**.[^campusx-2025-genai] (40:13)

But when only one person applied, *you* had to notice it and ask what to do. That shows a new gap: problem 5, **can't adapt**. Problems 1 (reactive), 2 (no memory) and 5 remain.[^campusx-2025-genai] (40:13–50:28)

**Stage 4: agentic AI.** You only state the **goal**. The system:
1. **Understands the goal** and **makes a plan**: draft JD → post → monitor applications → adjust if needed → screen → schedule → interview → offer → onboard.
2. **Executes it step by step**, using RAG and tools, and **asks you only for approvals**: "Here's the JD, OK?", "Post to LinkedIn and Naukri?"
3. **Monitors and adapts on its own:** "Only 2 applications so far, well below expectations. Suggest broadening the JD to full-stack and promoting the post on LinkedIn. Proceed?"
4. **Remembers context** across days: it knows what it already did and what comes next. It screens 8 resumes (2 strong, 3 partial, 3 weak matches), books a Friday slot, sends you a reminder and a question list on the interview day, tracks whether the offer was accepted, then triggers onboarding (welcome email, IT access, laptop) and offers to set up an intro meeting.[^campusx-2025-genai] (50:28)

✅ It is **proactive, context-aware and adaptable**. All the problems are solved. The recruiter now just **monitors and approves**, and the system does the heavy lifting.[^campusx-2025-genai] (50:28)

> **Note:** An LLM only runs when something calls it. So "the agent keeps monitoring" really means the **software around the model** (the orchestrator, see [02](02-agent-architecture.md)) re-runs it, for example on a schedule or when a new application arrives. [11](11-langchain-vs-langgraph.md) shows how a framework like LangGraph pauses and resumes such long-running work.

**Generative AI vs. agentic AI, side by side:**

| | **Generative AI** | **Agentic AI** |
|---|---|---|
| End goal | **Create content** (text, image, video...) | **Achieve a goal**: plan, then carry out the plan step by step |
| Behavior | **Reactive**: you guide it at every step | **Proactive / autonomous**: you give the goal once. A human stays in the loop, mostly for **approvals**. |
| Relationship | A **building block** | A broader system that **uses** GenAI (LLMs) for planning and reasoning, plus tools, memory and more |

Source: [^campusx-2025-genai] (1:01:02)

The video quotes a line that sums this up: "Generative AI is a **capability**, whereas agentic AI is a **behavior**."[^campusx-2025-genai] (1:01:18)

> **Note:** At one point the video says GenAI can be called a "subset" of agentic AI.[^campusx-2025-genai] (1:01:02) Its own explanation is more precise: GenAI is a **component** that agentic systems use. In video 2 the same instructor points out that agents also exist **without** LLMs (for example in reinforcement learning).[^campusx-2025-agentic]

**This matches the augmented LLM (section 6 below):** stage 2 adds **retrieval**, stage 3 adds **tools**, and stage 4 adds **memory**, plus the loop that lets the model run the show.

### 4. Six traits of an agentic system: a checklist

How can you tell whether a chatbot or app is agentic? CampusX gives **six traits**. If the answer to all six is "yes", it's agentic AI.[^campusx-2025-agentic] (15:26) Each is explained with the hiring example.

| Trait | Definition (from the video) | In the hiring example | Deeper dive |
|---|---|---|---|
| **1. Autonomy** | The ability to make decisions and take actions on its own to reach a goal, **without step-by-step human instructions** | Given only the goal, it plans and runs every step itself | Below |
| **2. Goal-oriented** | It works with a **persistent objective** and keeps steering its actions toward it, instead of answering isolated prompts | Everything it does serves "hire a backend engineer" | Below |
| **3. Planning** | Breaking a high-level goal into a **structured sequence of sub-goals and actions**, and picking the best path | JD → post → monitor → screen → interview → offer → onboard | [09](09-planning.md) |
| **4. Reasoning** | The thinking process by which it **interprets information, draws conclusions and makes decisions**, while planning and while executing | "Interview 2 or 3 candidates?", "Search the web or ask the human?" | [09](09-planning.md) |
| **5. Adaptability** | Changing its plans, strategies and actions when **unexpected conditions** come up, while staying aligned with the goal | Too few applicants → broaden the JD and promote the post | [09](09-planning.md) |
| **6. Context awareness** | Understanding, keeping and using relevant information (the task so far, past chats, user preferences, environment cues) across a **multi-step process** | Four days later it still knows which JD it posted and how many applied | [07](07-agent-memory.md) |

Source: [^campusx-2025-agentic] (15:26–51:53)

**Autonomy shows up in many places, not just one:**
- **Execution:** it runs the plan's steps one after another by itself.
- **Decision-making:** it decides whom to shortlist, and on what basis.
- **Tool use:** it decides which tool to use, and when (mail, calendar, resume parser).[^campusx-2025-agentic] (16:50)

Autonomy also makes it **proactive**. It noticed the low application count before you asked. A ChatGPT-style chatbot would wait for you to notice and ask.

**Controlling autonomy.** Autonomy is powerful but **risky**, so you should limit it. The four controls from the video:[^campusx-2025-agentic] (22:18)

| Control | What it means | Hiring example |
|---|---|---|
| **Permission scope** | Limit which tools and actions it may perform independently | "Screen all resumes, but ask me before rejecting anyone" |
| **Human-in-the-loop (HITL)** | Checkpoints where **human approval is required** before continuing | It must ask before posting the JD on any site |
| **Override controls** | Users can **stop, pause or change** its behavior at any time | A "pause hiring" command halts it until you resume it |
| **Guardrails and policies** | Hard rules and ethical boundaries it must always follow | "Never schedule interviews on weekends", "never use informal language" |

Source: [^campusx-2025-agentic] (22:18–22:39)

**What could go wrong without these controls:**
- It sends job offers **without asking**, with the **wrong salary or terms**.
- It shortlists with **bias** (for example by nationality or age), which is illegal in some countries. Bias picked up in training can leak into its decisions.
- It **spends without limit** on LinkedIn ads.[^campusx-2025-agentic] (23:30)

**Goals: independent or constrained, stored and changeable.**
- A goal can be **independent** ("hire a backend engineer") or come **with constraints** ("from India", "remote only", "within this budget").[^campusx-2025-agentic] (24:32)
- Goals live in the agent's **core memory**. Here is the video's *conceptual* picture (real libraries store goals differently):[^campusx-2025-agentic] (26:50)

```json
{
  "main_goal": "Hire a backend engineer",
  "constraints": { "experience": "2-4 years", "remote": true, "stack": ["Python", "Django", "AWS"] },
  "status": "active",
  "created_at": "...",
  "progress": {
    "jd_created": true,
    "posted_on": ["LinkedIn", "Naukri"],
    "applications_received": 8,
    "interviews_scheduled": 2,
    "offer_sent": false,
    "onboarded": false
  }
}
```

- **Goals can change midway.** After a week with no applicants, you might switch to "hire a freelancer instead". The plan changes, and the agent executes the new plan.[^campusx-2025-agentic] (24:32)
- **Autonomy and goals go hand in hand.** Autonomy lets it act independently, and the goal tells it **what** to act toward. The goal works as a **compass for autonomy**.[^campusx-2025-agentic] (25:43)

### 5. Autonomy is a spectrum, not a yes/no

LangChain's definition turns the workflow/agent split into **a matter of degree**:

> "An AI agent is a system that uses a large language model to **decide the control flow** of an application."[^ou-2026-agents] (§What is an AI agent?)

**Control flow** is the order in which steps run and the choice of what happens next. **How agentic** a system is depends on **how much of the control flow the model owns**. At one end is a simple LLM router. At the other is a system that picks its own tools and runs for a long time. The article puts the practical line here: an agent starts when **the model chooses the next step**, instead of just producing text while code runs a fixed sequence.[^ou-2026-agents] (§Autonomy is a spectrum)

- **Analogy: self-driving cars.** Nobody argues whether a "Level 2" driver-assist car is "really" self-driving. The industry agreed on a numbered scale, and engineers just say which level they're building. LangChain proposes the same kind of scale for AI apps. *(The AI industry hasn't agreed on one yet.)*[^ou-2026-agents] (§Autonomy is a spectrum)

**Six levels of autonomy.** For each level: who decides **(a)** the output of each step, **(b)** which step comes next, and **(c)** which steps are available? (👩‍💻 = your code, 🤖 = the LLM)

| Level | Name | (a) Output of step | (b) Which step next | (c) What steps exist | Group |
|---|---|---|---|---|---|
| 1 | **Code** | 👩‍💻 | 👩‍💻 | 👩‍💻 | Human-driven |
| 2 | **LLM call** | 🤖 *one step only* | 👩‍💻 | 👩‍💻 | Human-driven |
| 3 | **Chain** | 🤖 *multiple steps* | 👩‍💻 | 👩‍💻 | Human-driven |
| 4 | **Router** | 🤖 | 🤖 *no cycles* | 👩‍💻 | Human-driven |
| 5 | **State machine** | 🤖 | 🤖 *with cycles* | 👩‍💻 | Agent-executed |
| 6 | **Autonomous** | 🤖 | 🤖 | 🤖 | Agent-executed |

Source: [^ou-2026-agents] (§Autonomy is a spectrum)

- **Chain:** several LLM calls in a fixed order (like *prompt chaining* in [08](08-workflow-patterns.md)).
- **Router:** the LLM picks which path to take, but never loops back (like *routing* in [08](08-workflow-patterns.md)).
- **State machine:** a set of steps ("states") where the LLM picks the next one and **can loop back** ("cycles"). This is where it becomes an agent loop.[^ou-2026-agents] (§Autonomy is a spectrum)
- **Autonomous:** the LLM even decides **what steps/tools exist**. It builds and remembers its own tools. The article names **Voyager** (an agent that learned Minecraft skills and reused them in later runs) as the clearest example.[^ou-2026-agents] (§Autonomy is a spectrum) See [04](04-agent-tool-use.md).

**A similar scale from Hugging Face** (taken from the `smolagents` library's guide). It's shown as code patterns, which makes the difference very concrete:

| Agency | What the LLM's output does | Called | Example pattern |
|---|---|---|---|
| ☆☆☆ | Has **no effect** on program flow | Simple processor | `process_llm_output(llm_response)` |
| ★☆☆ | Decides **basic control flow** | Router | `if llm_decision(): path_a() else: path_b()` |
| ★★☆ | Decides **which function runs** | Tool caller | `run_function(llm_chosen_tool, llm_chosen_args)` |
| ★★★ | Controls **iteration and whether to continue** | Multi-step agent | `while llm_should_continue(): execute_next_step()` |
| ★★★ | One agentic workflow can **start another** | Multi-agent | `if llm_trigger(): execute_agent()` |

Source: [^huggingface-nd-unit1] ("What is an Agent?")

Both scales say the same thing: **the more decisions the LLM makes, the more agentic the system is.**

**Why the spectrum helps:** instead of arguing whether something is "really" an agent, you ask *what level am I building?* The **more control you give the model, the stronger your supporting tools need to be**: observability (seeing what the agent did), evals, memory, permissions and safe execution.[^ou-2026-agents] (§Autonomy is a spectrum) See [20](20-agent-failure-modes-and-evaluation.md).

**In practice, it's usually a blend.** LangChain agrees with Anthropic's framing: both are "agentic systems", and the only question is **how much control flow is fixed in code vs. decided by the model at run time**.[^ou-2026-agents] (§Workflows and AI agents)
- Choosing an agent when a workflow would do adds **non-determinism** (results that vary from run to run) that you don't need.
- Choosing a workflow when the problem needs an agent **hard-codes paths that break** the first time the input changes.
- So: use **deterministic code** for steps with clear requirements, and give the **LLM control** where the app must **interpret messy input or choose the next action**.[^ou-2026-agents] (§Workflows and AI agents)

### 6. The building block: the augmented LLM

Every agentic system is built from one basic unit: the **augmented LLM**. This is an LLM with three add-ons:[^anthropic-2024-agents] (§Building block: The augmented LLM)

- **Retrieval:** it can look up information, for example by searching documents.
- **Tools:** it can take actions such as calling an API (a way for one program to talk to another), running code or sending an email.
- **Memory:** it can keep information to use later.

Today's models can use these add-ons on their own. They write their own search queries, pick which tool to use and decide what to remember.[^anthropic-2024-agents] (§Building block: The augmented LLM)

- **Analogy:** A smart new employee is more useful with a library card (retrieval), a phone and a laptop (tools), and a notebook (memory).
- **Diagram:**

```mermaid
flowchart LR
    In([Input]) --> LLM[LLM]
    LLM --> Out([Output])
    LLM <-->|query / results| R[(Retrieval)]
    LLM <-->|call / response| T[Tools]
    LLM <-->|read / write| M[(Memory)]
```

Adapted from: [^anthropic-2024-agents] (§Building block: The augmented LLM)

The article gives two pieces of advice:
1. **Tailor** the add-ons to your use case. Give it only the tools it needs.
2. Give the LLM an **easy, well-documented interface** to them.[^anthropic-2024-agents] (§Building block: The augmented LLM)

**MCP (Model Context Protocol)**, an open standard for connecting AI apps to third-party tools, is one way to do this.[^anthropic-2024-agents] (§Building block: The augmented LLM) [04](04-agent-tool-use.md) explains it.

> From here on, every "LLM call" in this book means an augmented LLM call.

> **Going deeper:** Lilian Weng's classic breakdown splits an agent into an LLM "brain" plus **planning**, **memory** and **tool use**.[^weng-2023-agents] See [02](02-agent-architecture.md), [07](07-agent-memory.md) and [04](04-agent-tool-use.md).

## How it works: deciding what to build

The main rule of the article: **find the simplest solution that works, and add complexity only when it is needed.** Sometimes the right answer is to build no agentic system at all.[^anthropic-2024-agents] (§When (and when not) to use agents)

Agentic systems usually **trade latency and cost for better results**. **Latency** is how long you wait for an answer. More LLM calls means slower and more expensive. Only pay that price if the better results are worth it.[^anthropic-2024-agents] (§When (and when not) to use agents)

```mermaid
flowchart TD
    A[New task] --> B{Does one well-written LLM call<br/>with retrieval + examples work?}
    B -->|Yes| C[Stop here. Use a single call.]
    B -->|No| D{Are the steps known in advance?}
    D -->|Yes| E[Use a WORKFLOW<br/>predictable, consistent]
    D -->|No, open-ended| F[Use an AGENT<br/>flexible, model-driven]
```

- A **single optimized LLM call** is enough for many apps. "Optimized" means a good prompt, **retrieval** (adding relevant documents to the prompt) and **in-context examples** (sample inputs with ideal outputs shown inside the prompt).
- **Workflows** suit **well-defined** tasks where you want **predictability and consistency**.
- **Agents** suit cases where you need **flexibility and model-driven decisions at scale**.[^anthropic-2024-agents] (§When (and when not) to use agents)

**Three signs that a task suits an agent** (OpenAI's guide). Look for work that has **resisted normal automation**:

| Sign | Example |
|---|---|
| **Complex decisions:** judgment, exceptions, context | Approving refunds |
| **Rules that are hard to maintain:** so many that every update is costly or risky | Security reviews of vendors |
| **Lots of unstructured data:** free text, documents, conversations | Processing a home insurance claim |

Source: [^openai-nd-agents] (p. 6)

If none of these fits, normal code may be enough.[^openai-nd-agents] (p. 6)

- **Analogy from the guide:** in payment fraud checks, a rules engine is a **checklist**. An agent is a **seasoned investigator**, who can spot something suspicious even when no rule is broken.[^openai-nd-agents] (p. 5)

**If you do build an agent, plan for errors.** Philipp Schmid points out that more freedom for the model means less predictable behavior. So include from the start:[^schmid-2025-patterns]
- **Error logging:** record what went wrong.
- **Exception handling:** catch failures so that one bad step doesn't crash everything.
- **Retries:** give the system, or the LLM itself, a chance to correct the mistake.

*Example:* a weather tool times out. The code logs it, catches the error and tells the LLM "the service timed out". The LLM can then try again or use another source.

### LangChain's advice: when you actually need an agent

A deterministic workflow, a retrieval system or a single-call LLM app **will beat an agent on simpler tasks**. Use an agent **only when the control flow must be decided at run time**. Then:[^ou-2026-agents] (§When you actually need an AI agent)

1. **Start with a single agent and good prompts.** A well-prompted LLM with a handful of tools solves a surprising share of real problems.[^ou-2026-agents] (§When you actually need an AI agent)
2. **Add tools before adding agents.** Need a new ability? Give it a tool. That's cheaper and easier to debug than splitting the reasoning across several agents.[^ou-2026-agents] (§When you actually need an AI agent)
3. **Move to multi-agent setups only when you hit clear limits**, usually:
   - **Context overflow:** too much information for one agent's context window.
   - **Capability sprawl:** one agent has too many different jobs and tools.
   - **Team boundaries:** different teams own different parts.

   Then consider **sub-agents, routers or handoffs** (passing the conversation from one agent to another).[^ou-2026-agents] (§When you actually need an AI agent)

   OpenAI's guide agrees: get the most out of a **single agent first**. It adds two warning signs:[^openai-nd-agents] (p. 16)
   - **Complex logic:** the prompt is full of if-then-else branches and is hard to extend.
   - **Tool overload:** the agent keeps picking the wrong tool, even after you improve the tools' names and descriptions ([06](06-writing-effective-tools.md)).
4. **Consider retrieval before reasoning.** A good retrieval pipeline beats a mediocre agent on most knowledge tasks.[^ou-2026-agents] (§When you actually need an AI agent)
5. **Don't outsource judgment you can't evaluate.** "If you wouldn't recognize a correct answer, neither will the agent."[^ou-2026-agents] (§When you actually need an AI agent)

The right level of autonomy depends on **the task, the tools it needs and your team's ability to evaluate the result**.[^ou-2026-agents] (§When you actually need an AI agent)

## Should you use a framework?

A **framework** is a ready-made library that handles common plumbing for you. Anthropic's article names these:[^anthropic-2024-agents] (§When and how to use frameworks)

- **Claude Agent SDK** (Anthropic). An SDK (software development kit) is a set of code libraries for building on a platform.
- **Strands Agents SDK** (AWS)
- **Rivet**: a drag-and-drop visual builder for LLM workflows
- **Vellum**: a visual tool for building and testing complex workflows

These notes cover three others: **LangGraph** ([11](11-langchain-vs-langgraph.md), [12](12-langgraph-control-flow.md)), and **smolagents** and **LlamaIndex** ([19](19-smolagents-and-llamaindex.md), which also compares all three).

| Pros | Cons |
|---|---|
| Handle low-level work: calling the LLM, defining and parsing tools, chaining calls | Add **abstraction layers**: hidden code between you and the model, which can hide the real prompts and responses |
| Help you get started fast | Make debugging harder |
| | Tempt you to add complexity you don't need |

Source: [^anthropic-2024-agents] (§When and how to use frameworks)

**Anthropic's advice:**[^anthropic-2024-agents] (§When and how to use frameworks)
1. **Start by calling the LLM API directly.** Many patterns take only a few lines of code.
2. If you use a framework, **understand the code underneath**. Wrong assumptions about what a framework does are a common source of customer errors.
3. When you move to **production** (the real, live system), use fewer abstraction layers and build from basic parts.

## Common mistakes & misconceptions

- **"Agentic means it must be an agent."** No. Workflows are agentic systems too, and they are often the better choice.
- **"More complex = better."** The article says success means building the *right* system for your needs, not the most sophisticated one.[^anthropic-2024-agents] (§Summary)
- **Skipping the single-call baseline.** Many problems are solved by one good prompt with retrieval and examples.
- **Trusting a framework blindly.** If you can't see the prompt the framework sends, you can't debug it.
- **Arguing whether something is "really" an agent.** Ask which **level of autonomy** it is, and what support that level needs.
- **Jumping to multi-agent too early.** Add tools first. Split into several agents only for context overflow, capability sprawl or team boundaries.
- **"A chatbot with tools is an agent."** Tools add actions. It is still **reactive** until it holds a goal, plans, remembers context and adapts by itself (CampusX's stage 3 vs. stage 4).[^campusx-2025-genai] (40:13–50:28)
- **Giving an agent full autonomy without controls.** Use permission scope, human approval checkpoints, override controls and guardrails, especially for money, offers and anything legally sensitive.

## Key takeaways

- **Agentic systems** is the umbrella term. **Workflows** and **agents** are the two kinds.
- **Workflow:** code decides the steps (predefined paths). **Agent:** the LLM decides its own steps and tool use.
- **GenAI creates content reactively. Agentic AI pursues a goal proactively**, using GenAI as a building block. The path from one to the other: LLM chatbot → + RAG → + tools → + goal, planning, memory and adapting.
- **Six traits of an agentic system** (CampusX): autonomy, goal-oriented, planning, reasoning, adaptability, context awareness. Keep autonomy in check with **scope, HITL, overrides and guardrails**.
- **Autonomy is a spectrum** (LangChain): code → LLM call → chain → router → state machine → autonomous. The more control flow the model owns, the more agentic it is, and the more observability, evals and safety it needs.
- The basic building block is the **augmented LLM**: LLM + retrieval + tools + memory.
- Start with the **simplest** thing that works. Often that is one optimized LLM call.
- Agentic systems trade **latency and cost** for **better performance**. Make sure the trade is worth it.
- Use workflows for **predictable, well-defined** tasks and agents for **open-ended** ones.
- Start with **direct API calls**. If you use a framework, know what it does underneath.

## Sources

> **Note:** The Anthropic article has an editor's note saying much of the tooling it describes has changed since December 2024. The core ideas in this chapter (definitions, the simplicity rule) still apply, but check current docs for specific tools and SDKs.

[^anthropic-2024-agents]: Anthropic. "[Building effective agents](https://www.anthropic.com/research/building-effective-agents)." Anthropic, 2024-12-19. Accessed 2026-12-22.
[^campusx-2025-agentic]: CampusX. "[What is Agentic AI? \| Agentic AI using LangGraph \| Video 2 \| CampusX](https://youtu.be/GWnSsjT4V68)." CampusX, 2025-06-27. Video.
[^campusx-2025-genai]: CampusX. "[Generative AI vs Agentic AI \| Agentic AI using LangGraph \| Video 1 \| CampusX](https://youtu.be/xdA0pGDiUPE)." CampusX, 2025-06-24. Video.
[^huggingface-nd-unit1]: Hugging Face. "[Agents Course, Unit 1: Introduction to Agents](https://huggingface.co/learn/agents-course/unit1/introduction)." Hugging Face, n.d. Accessed 2026-12-22.
[^huyen-2025-agents]: Chip Huyen. "[Agents](https://huyenchip.com/2025/01/07/agents.html)." huyenchip.com, 2025-01-07. Accessed 2026-12-22.
[^openai-nd-agents]: OpenAI. "[A Practical Guide to Building Agents](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)." OpenAI, n.d. Accessed 2026-12-22.
[^ou-2026-agents]: Jess Ou. "[What is an AI agent?](https://www.langchain.com/blog/what-is-an-agent)." LangChain Blog, 2026-07-31. Accessed 2026-12-22.
[^schmid-2025-patterns]: Philipp Schmid. "[Zero to One: Learning Agentic Patterns](https://www.philschmid.de/agentic-pattern)." philschmid.de, 2025-05-05. Accessed 2026-12-22.
[^weng-2023-agents]: Lilian Weng. "[LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)." Lil'Log, 2023-06-23. Accessed 2026-12-22.
