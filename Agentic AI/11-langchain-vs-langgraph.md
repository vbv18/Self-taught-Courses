# LangChain vs. LangGraph: Why a Graph Framework for Agents

> **In one line:** **LangChain** gives you the parts for LLM apps (models, prompts, retrievers, tools) and joins them in **straight-line chains**. **LangGraph** arranges those parts into a **graph** with branches, loops, shared state, pauses and crash recovery, which is what complex workflows and agents need.

*Before this note:* [01 — Workflows vs. Agents](01-workflows-vs-agents.md) (especially the hiring example and the six traits) and [02 — Agent Architecture](02-agent-architecture.md) (the **orchestrator**). It also helps to have built something small, such as in [05 — Build Your First Agent](05-build-your-first-agent.md).

## Why it matters

Building agentic apps from scratch in plain Python is hard. That's why **frameworks** exist: ready-made libraries such as **CrewAI**, Microsoft's **AutoGen** and newer agent SDKs. The CampusX playlist uses **LangGraph**, made by the team behind LangChain and one of the most popular agent frameworks.[^campusx-2025-langgraph] (0:00–5:20)

The key question this note answers: **for a given app, should you use LangChain or LangGraph?**[^campusx-2025-langgraph] The video answers it by taking one realistic workflow, trying to build it in LangChain, and listing where LangChain struggles.

## Core concepts

### 1. Quick recap: what LangChain is

CampusX defines LangChain as an open-source library that simplifies the process of building LLM-based applications.[^campusx-2025-langgraph] (5:20)

An **LLM-based application** is any software with an LLM inside it: a chatbot inside a food-delivery app, or a browser plugin that lets you "chat with" a YouTube video. Building one means wiring many pieces together. LangChain gives you **modular building blocks** for this:

| Building block | What it does |
|---|---|
| **Models** | One **unified interface** to talk to any LLM provider: OpenAI, Anthropic's Claude, Hugging Face models, Ollama (local models). Switching models needs few code changes. |
| **Prompts** | Tools for designing and engineering prompts |
| **Retrievers** | Fetch the relevant documents from a **vector store** or knowledge base. Used to build RAG apps. |
| **Chains** | LangChain's headline feature (hence the name): **join components so each one's output becomes the next one's input automatically** |

Source: [^campusx-2025-langgraph] (5:20–10:15)

- **Analogy for a chain:** an assembly line. Each station does one job and passes the item to the next station.
- **Technical example** (the video's prompt → LLM → output parser chain):[^campusx-2025-langgraph] (5:20)

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser

llm = ChatOpenAI()
jd_prompt = PromptTemplate.from_template(
    "Create a job description based on this hiring request: {request}"
)
jd_chain = jd_prompt | llm | StrOutputParser()   # `|` links the blocks into a chain

jd = jd_chain.invoke({"request": "Remote backend engineer, 2-4 years of experience"})
```

**What LangChain is good at building:**[^campusx-2025-langgraph] (10:15–14:05)
1. **Simple conversational workflows:** a chatbot (prompt → LLM → show the reply, in a loop) or a text summarizer.
2. **Multi-step (linear) workflows:** topic → LLM writes a detailed report → a second prompt asks for a summary → LLM → output parser.
3. **RAG apps:** question → retriever fetches the matching text (the **context**) from your company documents → LLM answers. For example, "What's our leave policy?" or "How long is the notice period?"
4. **Simple tool-using agents:** give the LLM a weather-API tool. Asked "What's the weather in Gurgaon?", the LLM calls the tool and formats the answer. (See [04](04-agent-tool-use.md) for how tool calling works.)

### 2. The test case: an automated-hiring **workflow**

The video turns the hiring scenario from [01](01-workflows-vs-agents.md) into a detailed flowchart. An important point first: **this flowchart is a workflow, not an agent.**[^campusx-2025-langgraph] (15:40)
- A **developer drew it in advance**, so it runs **the same way every time** (it's **static**).
- In an **agent**, the LLM would decide the steps and their order, so the path could change on every run (it's **dynamic**).[^campusx-2025-langgraph] (18:48)

This is Anthropic's distinction from [01](01-workflows-vs-agents.md): workflows use "predefined code paths", while agents "dynamically direct their own processes".[^anthropic-2024-agents] (§What are agents?) Both use LLMs. One is more autonomous, and the other is designed by humans.

```mermaid
flowchart TD
    R([Hiring request]) --> C[Create JD - LLM]
    C --> A{JD approved by human?}
    A -->|No| C
    A -->|Yes| P[Post JD - LinkedIn / Naukri APIs]
    P --> W7[Wait 7 days]
    W7 --> M[Monitor applications - LinkedIn API]
    M --> E{Enough applications?<br/>threshold e.g. 20}
    E -->|No| MOD[Modify JD: wider criteria,<br/>full-stack, higher salary]
    MOD --> W2[Wait 48 hours]
    W2 --> M
    E -->|Yes| S[Shortlist - resume parser + LLM score]
    S --> SCH[Schedule interviews - calendar + mail APIs]
    SCH --> I[Conduct interviews - question bank, reminders]
    I --> SEL{Candidate selected?}
    SEL -->|No| REG[Send regret email]
    SEL -->|Yes| OFF[Send offer letter - LLM + mail]
    OFF --> ACC{Offer accepted?}
    ACC -->|No| NEG[Human renegotiates] --> OFF
    ACC -->|Yes| ON([Onboarding via HRMS:<br/>welcome email, KT session, laptop])
```

Adapted from: [^campusx-2025-langgraph] (15:40)

Now imagine coding this in LangChain. The video lists the problems one by one, and how LangGraph handles each.

### 3. Challenge 1: complex control flow → graphs

**Control flow** is the order steps run in, and the choice of what runs next. A chain is **linear**. This flowchart is **non-linear** in three ways:[^campusx-2025-langgraph] (27:36)
- **Conditional branches:** "enough applications?" sends you down one of two paths.
- **Loops:** keep recreating the JD until it's approved.
- **Jumps:** after "wait 48 hours", control jumps **back** to "monitor applications".

**In LangChain**, there are no built-ins for branches, loops or jumps, so you write them yourself in Python. Here is a sketch of the video's example, just the "create JD until approved, then post" part:[^campusx-2025-langgraph] (27:36–32:40)

```python
approved = False
while not approved:                                    # Python loop: not LangChain
    jd = jd_chain.invoke({"request": hiring_request})  # LangChain chain
    approved = approve_jd(jd)                          # dummy function: ask a human
post_jd(jd)                                            # dummy function
```

Code you write *outside* the library to stitch the flow together is called **glue code**. Here it's one small loop, but the full flowchart has many loops, branches and jumps. Lots of glue code is **hard to maintain, hard to debug and hard for a team to work on**. LangChain works really well for linear chains, but struggles once things become non-linear.[^campusx-2025-langgraph] (32:40)

**In LangGraph**, you draw the workflow as a **graph** (hence the name):[^campusx-2025-langgraph] (32:40)
- Each **task is a node**. A node is just a **plain Python function**.
- **Edges** connect the nodes and decide the control flow.
- **Conditional edges** pick the next node based on a condition, which gives you branches and loops.

Because a graph is a non-linear data structure, any flowchart fits. A sketch of the same part in LangGraph, adapted from the video:[^campusx-2025-langgraph] (32:40)

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END

class HiringState(TypedDict):          # the shared state (see Challenge 2)
    request: str
    jd: str
    jd_approved: bool
    jd_posted: bool

def create_jd(state: HiringState):
    return {"jd": jd_chain.invoke({"request": state["request"]})}   # still uses the LangChain chain

def check_approval(state: HiringState):
    return {"jd_approved": approve_jd(state["jd"])}

def post_jd(state: HiringState):
    return {"jd_posted": True}

graph = StateGraph(HiringState)
graph.add_node("create_jd", create_jd)
graph.add_node("check_approval", check_approval)
graph.add_node("post_jd", post_jd)

graph.add_edge(START, "create_jd")
graph.add_edge("create_jd", "check_approval")
graph.add_conditional_edges(               # branch AND loop, with no while/if-else glue code
    "check_approval",
    lambda state: "post_jd" if state["jd_approved"] else "create_jd",
)
graph.add_edge("post_jd", END)

app = graph.compile()
app.invoke({"request": "Remote backend engineer, 2-4 years of experience"})
```

The video's point: **zero glue code**. You don't write the while loop or the if-else. LangGraph runs the loops, branches and jumps for you.[^campusx-2025-langgraph] (32:40)

> **Note:** The video shows the same structure on screen (`hiring_request`, `create_jd`, `check_approval`, `post_jd` nodes and one conditional edge). The code above is a runnable-style sketch of it. To build graphs like this yourself, go to [12](12-langgraph-control-flow.md).

### 4. Challenge 2: state handling → stateful graphs

**State** is the set of **data points the workflow needs, with their current values**. Those values **change as the workflow moves forward**. For the hiring workflow:[^campusx-2025-langgraph] (39:16)

| Data point | How it changes over time |
|---|---|
| `jd` | Empty at the start → filled at "Create JD" |
| `jd_approved` | Set to true/false at the approval step |
| `jd_posted` | True after "Post JD" |
| `applications_count`, `min_applications` (e.g. 20) | Read at "Monitor applications" to decide the branch |
| `shortlisted_candidates` (+ contact details) | Filled at "Shortlist" |
| `offers_sent`, `offer_status`, `onboarding_status` | Filled near the end |

Source: [^campusx-2025-langgraph] (39:16)

Without tracking state, the workflow can't know where it is or where to go next.

- **Analogy:** a patient's chart at a hospital. Every doctor and nurse reads it and adds to it, so the next person always knows the current situation.

**In LangChain**, workflows are **stateless**: there's no built-in place to store and track key-value data like this. LangChain's **memory** feature is **conversational memory** (the chat history passed along so the LLM remembers the conversation), not workflow data. Your options are to treat the state as chat text, or to keep a **global dictionary** and update it by hand at every step. That's hectic and error-prone in a long workflow.[^campusx-2025-langgraph] (44:43–49:32)

**In LangGraph**, execution is **stateful**. When you build the graph, you define a **state object**, either a `TypedDict` (as above) or a **Pydantic** model (a Python library for typed data classes). The state is:[^campusx-2025-langgraph] (49:32)
- **Accessible to every node:** each node receives the state as input.
- **Mutable:** each node can update it, and the updated state flows to the next node. In the code above, `create_jd` fills in `jd` and `check_approval` sets `jd_approved`.

> **Note:** "stateless" here means LangChain chains have **no built-in shared workflow state**. Data still flows from one step to the next inside a chain.

### 5. Challenge 3: event-driven execution → pause and resume

A workflow can run in two ways:[^campusx-2025-langgraph] (49:50)
- **Sequential:** start to finish without stopping. This is how a LangChain chain runs: as soon as one block finishes, the next starts.
- **Event-driven:** the workflow **pauses** midway and **waits for an outside trigger** (an **event**), then **resumes**.

The hiring workflow is full of waits:[^campusx-2025-langgraph] (49:50)
- After posting, **wait 7 days**.
- After modifying the JD, **wait 48 hours**.
- After sending the offer, **wait for the candidate's reply** (accept or reject).

**In LangChain**, chains weren't built to stop and continue days later. You'd have to split the flow into several chains, write outside Python code to track time and trigger the next chain, and **pass the state between chains by hand**. That means more glue code.[^campusx-2025-langgraph] (49:50)

**In LangGraph**, this is built in. Because the state is tracked all along, you can **save it** at any node using a **checkpointer**. The state can be saved in memory or in an external database. The workflow then pauses. When the trigger arrives, LangGraph loads the saved state and **resumes from exactly that point**.[^campusx-2025-langgraph] (49:50)

### 6. Challenge 4: fault tolerance → retries and recovery

**Fault tolerance** means a system can **recover and keep working correctly after something goes wrong**. It matters most for **long-running workflows**, and the hiring flow can run for days or even months. There are two sizes of fault:[^campusx-2025-langgraph] (55:55)

| Fault | Example | LangChain | LangGraph |
|---|---|---|---|
| **Small** (one node fails) | The LinkedIn API is down when posting | You write your own handling | **Retry logic:** catch the error and try again after a while |
| **Big** (the whole system stops) | The server (for example on AWS) or Docker container running the workflow crashes | **Start the whole chain again from the beginning.** LangChain assumes chains are short-lived. | **Recovery:** resume from the step where it stopped |

Source: [^campusx-2025-langgraph] (55:55)

LangGraph's recovery works because, after **every node**, it saves a **checkpoint**: a snapshot of the state at that moment, kept in a **persistence layer** (in memory or an external database). After a crash, LangGraph finds the last saved state, works out which node comes next, and continues from there.[^campusx-2025-langgraph] (55:55)

- **Analogy:** **saving your progress in a video game.** Quit at stage 3 today, and tomorrow you continue from stage 3, not stage 1.[^campusx-2025-langgraph] (1:08:07)

### 7. Challenge 5: human-in-the-loop → a "first-class citizen"

**Human-in-the-loop (HITL)** means the workflow **pauses for a human decision** at certain points: approving the JD, or "may I post this on the job sites?" For risky actions, **accountability should stay with a human** ([01](01-workflows-vs-agents.md) lists HITL as an autonomy control).[^campusx-2025-langgraph] (1:02:26)

**In LangChain**, a chain can ask for input in the middle, but only for **short waits**. If a manager takes **24 hours** to approve, the script sits waiting the whole time, **using compute resources**, and may crash before the approval arrives. The workaround is to split the chain in two and pass the state across by hand, which means more glue code again.[^campusx-2025-langgraph] (1:04:35)

**In LangGraph**, HITL is a **first-class citizen**: designed in from the start. The LangGraph docs, as cited in the video, say you can pause a run for minutes, hours or days until a person answers. This works because LangGraph saves the state after every step and later continues from there.[^campusx-2025-langgraph] (1:06:39)

Challenges 3, 4 and 5 share **one mechanism**: **stateful execution plus checkpoints**.[^campusx-2025-langgraph] (1:06:39)

To build this in Python, see [13](13-langgraph-persistence-and-human-approval.md).

### 8. Feature: nested workflows (subgraphs)

In LangGraph, **any node can itself be a whole graph**.[^campusx-2025-langgraph] (1:08:54)

> "A subgraph is a graph that is used as a node in another graph — this is the concept of encapsulation applied to LangGraph." (LangGraph docs, as cited in the video)[^campusx-2025-langgraph] (1:08:54)

**Encapsulation** means hiding the details of a part inside a box with a simple outside.
- **Example:** "Conduct interviews" is one box in the flowchart, but inside it there's a lot going on: generate questions for each candidate → round 1 → evaluate → round 2 → evaluate → round 3 → evaluate. Make that its own graph and plug it in as a single node. (Each graph has its **own state**. How the two states communicate is covered later in the playlist.)[^campusx-2025-langgraph] (1:08:54)

Two big uses:[^campusx-2025-langgraph] (1:12:52)
1. **Multi-agent systems:** several agents working together, each one its own subgraph. *Analogy:* a self-driving car with one agent for **sensor processing**, one for **driving**, one for **entertainment**, and a "**CEO**" agent coordinating the others.
2. **Reusability:** build an "approval" subgraph once and reuse it wherever approval is needed (approve JD, approve posting, approve interview schedule). It works just like writing a **function** once and calling it many times.

LangChain has no equivalent. If the outer workflow is already hard to build, a workflow inside it is even harder.

### 9. Challenge 6: observability → full traces with LangSmith

**Observability** is how easily you can **monitor, debug and understand what your workflow is doing at run time**. In production (the live system real users depend on), things go wrong: errors, crashes, or decisions you didn't expect.[^campusx-2025-langgraph] (1:15:53)
- **Example:** the agent ran **unlimited LinkedIn ads** and ran up a big bill. To **audit** it later, you need to trace back which steps and reasons led it there.

**LangSmith** (from the LangChain team) is a tool for monitoring LLM apps. Connected to LangChain, it records each LLM call: the **prompt sent, the reply, the token count and the time taken**.[^campusx-2025-langgraph] (1:15:53)

| | LangChain + LangSmith | LangGraph + LangSmith |
|---|---|---|
| What gets traced | The LangChain parts only | Everything, because there's no glue code |
| Blind spots | Your **glue code**. For example, it can't tell which loop iteration an LLM call belonged to. | None from glue code. LangGraph reports each step to LangSmith. |
| Result | **Partial observability** | A full **chronological timeline**: which node ran, the state before and after each node, messages between human and agent, and when a human approved |

Source: [^campusx-2025-langgraph] (1:15:53)

> **Note:** The video promises "eight points" but covers **seven**: six challenges plus nested workflows, which it calls a feature rather than a challenge.[^campusx-2025-langgraph]

## How it works: choosing between them

CampusX sums LangGraph up as a "flowchart engine for LLMs". You define the steps, the connections and the rules for moving between them. LangGraph handles state, branches, loops, pauses, resuming and recovery.[^campusx-2025-langgraph] (1:23:17)

```mermaid
flowchart TD
    Q{What are you building?} -->|Straight line: prompt chain,<br/>summarizer, basic RAG| LC[LangChain chains]
    Q -->|Branches, loops, HITL pauses,<br/>long waits, multi-agent| LG[LangGraph<br/>using LangChain components inside nodes]
```

| Use **LangChain** (chains) when... | Use **LangGraph** when you need... |
|---|---|
| The workflow is **simple and linear** | **Conditional paths** and **loops** |
| Examples: a **prompt chain**, a **summarizer**, a **basic RAG** system | **Human-in-the-loop** steps |
| | **Multi-agent** coordination |
| | **Asynchronous, event-driven** execution (waits, triggers, long-running jobs) |

Source: [^campusx-2025-langgraph] (1:22:38)

**Don't drop LangChain.** Even complex workflows still need to call LLMs, write prompts and load documents, and those parts can still come from LangChain: `ChatOpenAI`, `PromptTemplate`, retrievers, document loaders, text splitters and tools.[^campusx-2025-langgraph] (1:22:38)
- **LangChain** = the **components** (plus simple chains).
- **LangGraph** = the **orchestration**: wiring components into a complex workflow.

They are used **hand in hand**. In the code above, the `create_jd` node calls a LangChain chain.

> **Note:** The sources disagree about which one sits on top. CampusX (July 2025) says LangGraph is built on top of LangChain.[^campusx-2025-langgraph] The LangGraph docs (read December 2026) say the opposite: LangChain offers "agent abstractions built on LangGraph", and LangGraph doesn't need LangChain.[^langchain-nd-overview] The docs are newer and official, so follow them. This change came with LangChain 1.0 in late 2025. **[citation needed]** The advice in this chapter still holds: LangChain gives you components and quick agents, and LangGraph gives you fine control over the graph.

## Examples / hands-on

1. **Spot the shape.** For each app, say LangChain chain or LangGraph, and why:
   - (a) Summarize a PDF into 5 bullets.
   - (b) A support bot that escalates to a human and waits for their reply.
   - (c) "Write code → run tests → if they fail, fix and retry up to 3 times."

   *Answers:* (a) chain: linear. (b) LangGraph: HITL plus waiting. (c) LangGraph: a loop with a condition.
2. **Name the state.** For workflow (c), list the state fields you'd need. One possible answer: `code`, `test_output`, `attempts`, `passed`.
3. **Map the flowchart.** Take the hiring Mermaid diagram above. Mark every **conditional edge** (diamond), every **loop**, and every **wait** that needs pause/resume.

## Where LangGraph sits today: from ready-made to do-it-yourself

This section follows LangGraph's official overview page, read in December 2026.[^langchain-nd-overview]

The docs describe LangGraph as a **low-level orchestration framework and runtime for long-running, stateful agents**. In plain words:[^langchain-nd-overview]

- **Low-level:** it gives you basic parts. It doesn't write prompts for you or tell you how an agent should be built.
- **Runtime:** it's the engine that *runs* your workflow, saves its state and restarts it after a failure.
- **Long-running, stateful:** made for jobs that take a long time and must remember where they are.

It has company now. LangChain's tools form layers, with LangGraph at the bottom. The other two are built on top of it:

| Layer | What it is | Pick it when |
|---|---|---|
| **Deep Agents** | An **agent harness**: a nearly complete agent, with planning, sub-agents, file tools and context management built in | You want a capable agent quickly, for long and open-ended tasks |
| **LangChain** | An **agent framework**: models, tools and a ready-made agent loop | A normal tool-using agent is enough |
| **LangGraph** | The **runtime**: state, steps, saving, pausing, streaming | You need **exact control** over the state and the order of steps |

Source: [^langchain-nd-overview]

**Analogy:** Deep Agents is a furnished apartment. LangChain is flat-pack furniture. LangGraph is wood and tools: more work, but you decide everything.

**The docs' advice:** if you want an agent loop, start with one of the higher layers. Use LangGraph when you need explicit control.[^langchain-nd-overview]

Around these three:

- **LangSmith:** tracing, testing and deployment. It works with other frameworks too.
- **LangSmith Engine:** finds problems in your agent's traces and proposes fixes.
- **LangSmith Fleet:** builds agents without code.[^langchain-nd-overview]

**LangGraph doesn't need LangChain.** Nodes are ordinary functions, so you can call any model you like. This complete graph, adapted from the docs, uses no LangChain model at all:[^langchain-nd-overview] (§Install)

```python
from langgraph.graph import END, MessagesState, START, StateGraph      # pip install -U langgraph

def mock_llm(state: MessagesState):                  # a stand-in: call any model here
    return {"messages": [{"role": "ai", "content": "hello world"}]}

graph = StateGraph(MessagesState)
graph.add_node(mock_llm)                             # the node is named after the function
graph.add_edge(START, "mock_llm")
graph.add_edge("mock_llm", END)
app = graph.compile()

print(app.invoke({"messages": [{"role": "user", "content": "hi!"}]})["messages"][-1].content)
```

**What it gives you, and where this book builds it:**

| Capability | In short | Build it |
|---|---|---|
| Fixed + LLM steps in one graph | You write some steps, the LLM decides others | [12](12-langgraph-control-flow.md) |
| Persistence | Save the state, resume after a failure or pause | [13](13-langgraph-persistence-and-human-approval.md) |
| Human-in-the-loop | Pause, inspect or edit, continue | [13](13-langgraph-persistence-and-human-approval.md), [22](22-customer-support-agent.md) |
| Memory | Within one chat, and across chats | [13](13-langgraph-persistence-and-human-approval.md), [16](16-long-term-memory-agent.md) |
| Streaming | Show tokens and progress live | [13](13-langgraph-persistence-and-human-approval.md), section 7 |

Source: [^langchain-nd-overview] (§Capabilities)

To compare LangGraph with frameworks from other companies, see [19](19-smolagents-and-llamaindex.md).

## Another view: graph-first vs. code-first

OpenAI's guide compares two styles of agent framework:[^openai-nd-agents] (p. 14)

| | **Declarative** (graph-first) | **Code-first** |
|---|---|---|
| How you build | Define every node, branch and loop **in advance** as a graph | Write the logic with **ordinary code** (`if`, loops, functions) |
| Strength | Easy to **see** the whole workflow | **Flexible** when the path changes at run time |
| Weakness (per the guide) | Can become cumbersome as workflows grow more dynamic, and may need its own special language | *(not discussed)* |

Source: [^openai-nd-agents] (p. 14)

- **Analogy:** Declarative is a printed train map. Code-first is giving the driver directions along the way.
- The guide doesn't name a graph-first framework. LangGraph's `StateGraph` is closest to that style, although you write it in Python and its conditional edges can choose a path at run time.

> **Keep in mind:** OpenAI makes a code-first tool, the Agents SDK, so it isn't a neutral judge. The sections above show what an explicit graph gives you in return, such as checkpoints and pausing for days.

## Common mistakes & misconceptions

- **"LangGraph replaces LangChain."** No. LangGraph orchestrates, and LangChain still supplies the components.
- **"LangGraph needs LangChain."** It doesn't. They're often used together, but a node can call any model.
- **"A flowchart that uses LLMs is an agent."** If the developer fixed the path in advance, it's a **workflow**. It's an agent only when the LLM decides the path ([01](01-workflows-vs-agents.md)).
- **"I'll just write a while loop around my chain."** That works for one loop. In a real workflow, the glue code grows until it's hard to maintain, debug and monitor.
- **"LangChain memory = workflow state."** LangChain's memory is **conversation history**. Workflow state is structured data (`jd_approved`, `applications_count`...) that every step reads and updates.
- **Keeping a script running while waiting for a human.** Long waits should **save state and pause**, not block a running process for hours.

## Key takeaways

- **LangChain** = modular building blocks (**models, prompts, retrievers, tools**) plus **chains**, where each output feeds the next input. Great for **linear** workflows: chatbots, summarizers, basic RAG, simple tool use.
- **LangGraph** = an **orchestration framework**: workflows as **graphs** (nodes are Python functions, edges are control flow, conditional edges give branches and loops). It's a "flowchart engine for LLMs".
- Building a complex workflow in LangChain needs lots of **glue code**. LangGraph handles **control flow, state, event-driven pauses, fault tolerance, HITL, subgraphs and observability** natively.
- **State** = the workflow's evolving data points. LangChain chains are **stateless**. LangGraph is **stateful**: a shared, mutable `TypedDict`/Pydantic object passed through every node.
- **Checkpoints** (a state snapshot after every node) let LangGraph **pause for days, retry, recover from crashes and wait for humans**, like saving a video game.
- **Subgraphs** enable **multi-agent systems** and **reusable** sub-workflows. **LangSmith** gives LangGraph runs a **full timeline**.
- **Three layers today:** Deep Agents (ready-made) → LangChain (agent loop) → LangGraph (full control). Start high, and go lower when you need control.
- Use LangChain chains for simple linear flows and LangGraph for anything non-linear, long-running or human-gated. **Use them together.**

## Sources

> **Note:** Code shown on screen in the CampusX video was reconstructed from the narration. The "Pick it when" column for Deep Agents and LangChain is our wording.

[^anthropic-2024-agents]: Anthropic. "[Building effective agents](https://www.anthropic.com/research/building-effective-agents)." Anthropic, 2024-12-19. Accessed 2026-12-22.
[^campusx-2025-langgraph]: CampusX. "[LangChain Vs LangGraph \| Agentic AI using LangGraph \| Video 3 \| CampusX](https://youtu.be/31qyMKNB2RA)." CampusX, 2025-07-04. Video.
[^langchain-nd-overview]: LangChain. "[LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)." LangChain Docs, n.d. Accessed 2026-12-22.
[^openai-nd-agents]: OpenAI. "[A Practical Guide to Building Agents](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)." OpenAI, n.d. Accessed 2026-12-22.
