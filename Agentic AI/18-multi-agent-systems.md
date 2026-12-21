# Multi-Agent Systems: Coordinators, Handoffs and Teams

> **In one line:** Several agents, each with its own role and tools, share one goal. The main design choices are who is in control and what the agents see of each other's work.
>
> **Level:** Advanced · **Read first:** [08](08-workflow-patterns.md) (routing, orchestrator-workers), [11](11-langchain-vs-langgraph.md)

## The problem

One agent can do a lot, but its prompt and its toolset can only grow so far. A single prompt full of "if this, then that" gets hard to maintain, and similar tools get mixed up.[^openai-nd-agents] (p. 16) Splitting the work helps, but it raises two new questions: who is in control, and what do the agents see of each other's work?

## Core concepts

### 1. What a multi-agent system is

**What it is:** Several separate agents, each with its **own role, knowledge or tools**, work together on one goal. Roles might be Project Manager, Coder, Tester and Critic. Each agent is at least partly **autonomous**: it makes its own decisions within its role.[^schmid-2025-patterns] (§Multi-Agent Pattern)

- **Analogy:** A film crew. The director, camera operator and editor each have their own job, and the film needs all of them.

### 2. Who is in control?

There are two common answers.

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

Adapted from: [^schmid-2025-patterns] (§Multi-Agent Pattern)

**b) Swarm (handoffs):** there is no manager. The active agent talks to the user directly. When a request falls outside its job, it makes a **handoff**: it passes control to a better-suited agent, which then talks to the user itself.[^schmid-2025-patterns] (§Multi-Agent Pattern)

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

Adapted from: [^schmid-2025-patterns] (§Multi-Agent Pattern)

| | Coordinator | Swarm |
|---|---|---|
| Who holds control? | Always the manager | Whichever agent is active |
| Who talks to the user? | The manager | The active agent |
| Everyday picture | A project manager and their team | A phone call transferred between departments |

Source: [^schmid-2025-patterns] (§Multi-Agent Pattern) [^openai-nd-agents] (p. 17–23)

**Use cases Schmid lists:**[^schmid-2025-patterns] (§Multi-Agent Pattern)
- Building complex software with agents for planning, coding, testing and deployment.
- Debates or brainstorming between different AI **personas** (assigned characters or viewpoints).
- Simulations where agents play different people or groups.
- Writing content together.

**Example: a handoff.** A user asks the **Hotel Agent** for a restaurant table. The Hotel Agent handles only hotels, so it fills in a `handoff` field, and the code starts the Restaurant Agent. The example is adapted from Schmid, and the loop and its limit are added here:[^schmid-2025-patterns] (§Multi-Agent Pattern)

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

### 3. Agents as tools, or handoffs

**What OpenAI's guide adds.** It describes the same two designs as **manager** and **decentralized**:[^openai-nd-agents] (p. 17)

- **Manager = agents as tools.** The manager calls each specialist **like a normal tool** and gets a result back. Choose it when **one agent should keep control and be the only one talking to the user**.[^openai-nd-agents] (p. 18) The guide's example is a translation manager, shortened here:[^openai-nd-agents] (p. 19)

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

- **Decentralized = handoffs.** A handoff is a **one-way transfer**. The new agent takes over at once and also receives the **latest conversation state**, so the user doesn't have to repeat everything.[^openai-nd-agents] (p. 21) Choose it when specialists should **fully take over**. A common form is **triage**: a first agent reads the request and sends it to Technical Support, Sales or Orders. You can give the second agent a handoff **back** to the first. This example is shortened from the guide:[^openai-nd-agents] (p. 22–23)

```python
triage_agent = Agent(                         # shortened
    name="Triage Agent",
    instructions="Assess customer queries and direct them to the correct specialized agent.",
    handoffs=[technical_support_agent, sales_assistant_agent, order_management_agent],
)
```

- **Both are graphs.** Agents are the **nodes** (points). The **edges** (connections) are tool calls in the manager design and handoffs in the decentralized one.[^openai-nd-agents] (p. 17)

### 4. What do agents share?

**What LangChain's video adds: how much do agents see of each other's work?** It builds three versions. Each agent is a node, and the edges are how they communicate.[^langchain-2024-multiagent]

| Version | What agents share | Who decides who's next? | Demo |
|---|---|---|---|
| **Collaboration** | **Everything.** One shared message list, including every tool call. | A simple rule: a tool request → run it. "FINAL ANSWER" → stop. Anything else → the other agent's turn. | A researcher finds the UK's GDP and a chart maker draws it |
| **Supervisor** | **Only final answers.** Each agent works in a private scratchpad (its own working notes). | A supervisor LLM picks the next worker, or `FINISH` | A supervisor with a researcher and a coder |
| **Hierarchical teams** | Only each **team's** final answer | A top supervisor over team supervisors | A research team plus a writing team |

Source: [^langchain-2024-multiagent] (2:25–3:14; 8:27; 11:33; 17:52)

- **Analogy:** Collaboration is two people editing one document. A supervisor is a manager who only reads finished reports. Hierarchical teams are a company with departments.
- **The trade-off:** sharing everything lets agents build on each other's steps, but the list gets long. Sharing only results keeps it short, but hides details. In the demo, the supervisor never saw the coder's tool calls.[^langchain-2024-multiagent] (11:33)
- **Label the messages.** In a shared list, add each agent's name to its messages, so the next agent knows who said what.[^langchain-2024-multiagent] (6:01)
- **Why split at all?** Each agent gets a short prompt, a few tools and even its own model. The video says this can help even if the total set of tools stays the same.[^langchain-2024-multiagent] (23:27)
- **Watch the cost.** The hierarchical demo took about **400 seconds** for one short report.[^langchain-2024-multiagent] (22:31)

## When to use it

> **Note:** Don't start here. OpenAI advises getting the most out of one agent first, because more agents add complexity and overhead.[^openai-nd-agents] (p. 16) [Chapter 01](01-workflows-vs-agents.md) lists the limits that justify several agents.

| Design | Use it when | Tradeoff |
|---|---|---|
| **Manager** | One agent should keep control and talk to the user | Every result passes through one agent |
| **Handoffs** | Specialists should fully take over | Nobody holds the whole picture |
| **Shared messages** | Agents must build on each other's steps | The context fills up |
| **Final answers only** | You want short, cheap contexts | Details stay hidden |

For a full build with specialists that talk to the user, see [22](22-customer-support-agent.md).

**How it differs from the patterns in [08](08-workflow-patterns.md):**
- **Routing** picks a handler **once**, at the start. In a swarm, **any agent can hand off at any time**.
- **Orchestrator-workers** looks much like the coordinator setup. The difference is one of degree: workers are often single LLM calls doing one subtask, while specialists are agents with their own roles and tools.

For real projects, Schmid recommends looking at **LangGraph Multi-Agent Swarm** or **CrewAI**.[^schmid-2025-patterns] (§Multi-Agent Pattern)

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| The context fills up with other agents' steps | Every message is shared by default | Share only final answers, unless the details matter |
| Agents pass a request around forever | Nothing limits handoffs | Cap the number of handoffs |
| An agent mistakes another agent's words for the user's | Shared messages have no names | Add each agent's name to its messages |
| A short task takes minutes and costs a lot | Each layer of supervisors adds LLM calls | Use fewer layers, or a single agent |

## Playbook checklist

- [ ] Try one agent with clear tools first, and write down what it gets wrong.
- [ ] Choose **manager** if one agent should talk to the user, or **handoffs** if specialists should take over.
- [ ] Decide what agents share: everything, or only final answers.
- [ ] Give each agent a short prompt and only the tools it needs.
- [ ] Put agent names on shared messages.
- [ ] Cap handoffs and measure time and cost.

## Practice

1. Draw a support team with a triage agent and two specialists. Mark which agent talks to the user at each step.
2. In the hotel example, let the Restaurant Agent hand requests back. Which line stops an endless loop?

## Sources

> **Note:** The LangChain video's code uses older agent classes, but the designs still apply. The code in this chapter is shortened and was not run.

[^langchain-2024-multiagent]: LangChain. "[LangGraph: Multi-Agent Workflows](https://youtu.be/hvAPnpSfSGo)." LangChain, 2024-01-23. Video.
[^openai-nd-agents]: OpenAI. "[A Practical Guide to Building Agents](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)." OpenAI, n.d. Accessed 2026-12-22.
[^schmid-2025-patterns]: Philipp Schmid. "[Zero to One: Learning Agentic Patterns](https://www.philschmid.de/agentic-pattern)." philschmid.de, 2025-05-05. Accessed 2026-12-22.
