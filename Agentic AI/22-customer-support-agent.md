# Build a Customer Support Agent: From One Loop to Specialist Workflows

> **In one line:** Start with one simple agent. Then fix its real problems one at a time: ask the user before it acts, ask only when the action is risky, and split the work among specialists when one prompt can't hold it all.
>
> **Level:** Advanced · **Read first:** [12](12-langgraph-control-flow.md) (the tool loop), [13](13-langgraph-persistence-and-human-approval.md) (interrupts and threads), [18](18-multi-agent-systems.md) (the **coordinator** pattern), [21](21-guardrails-and-human-oversight.md) (tool risk)

## The problem

A support bot that only answers questions is fairly easy. It gets hard when the bot **acts for the user**, has **many tools**, and must handle **several different tasks** well. LangChain's tutorial builds a travel assistant for an airline in four versions. Each version exists because the one before it showed a real weakness.[^langchain-2024-support]

**How chatbots got here:**

| Era | How it works | Problem |
|---|---|---|
| Phone menus, classic bots | A fixed tree: "press 1 for bookings" | Rigid. Change the subject and it loses you. |
| ChatGPT (2022) | You talk directly to an LLM | Flexible, but not connected to real data, and it can't take actions |
| **Today's goal** | An LLM inside a designed workflow | Must balance **flexibility** and **control** |

Source: [^langchain-2024-support] (1:19–2:07)

## Core concepts

| Version | Design | What it fixes | What's still wrong |
|---|---|---|---|
| **1. One loop** | One LLM with all tools | – | Acts without asking. Uneven quality. |
| **2. Confirm everything** | Pause before every tool | The user is in control | Annoying: it asks permission even to look something up |
| **3. Confirm risky tools** | Split tools into *safe* and *sensitive* | Asks only when it matters | One prompt must still cover every task |
| **4. Specialists** | A main assistant passes work to focused workflows | Each task gets its own prompt and tools | More code to maintain |

Source: [^langchain-2024-support] (3:46–6:07)

**Analogy:** A new hotel employee. First they do everything alone. After a mistake, they must check every step with the manager. That's too slow, so they check only refunds and cancellations. When the hotel grows, it opens separate desks, with a receptionist who sends guests to the right one.

### Version 1: one loop

This is the tool loop from [12](12-langgraph-control-flow.md) with around 16 tools: search and change flights, hotels, cars and trips. In the demo it mostly worked, but it changed bookings **without asking**, and sometimes went off track.[^langchain-2024-support]

### Version 2: confirm everything

Two changes:
- **Pause before the tool node**, using `interrupt_before` ([13](13-langgraph-persistence-and-human-approval.md)).
- **Load the user's details first.** A `fetch_user_info` node runs before the LLM. The bot already knows the booking and doesn't waste a step looking it up.[^langchain-2024-support] (17:06)

It's safe but tiring. The user must approve even a policy lookup.[^langchain-2024-support] (4:30)

### Version 3: safe and sensitive tools

Sort the tools by what they do:

| Group | Examples | Pause? |
|---|---|---|
| **Safe** (read-only) | Search flights, look up policy | No |
| **Sensitive** (change something) | Rebook, cancel, book a hotel | **Yes** |

Source: [^langchain-2024-support] (4:30; 19:39)

```mermaid
flowchart TD
    S([START]) --> F[fetch_user_info] --> A[assistant]
    A -.->|safe tool| T1[safe_tools] --> A
    A -.->|sensitive tool| T2[/PAUSE, then<br/>sensitive_tools/] --> A
    A -.->|normal answer| E([END])
```

The LLM sees **one list of tools** and doesn't know about the split. Your graph enforces it, so the LLM **can't talk its way around it**.[^langchain-2024-support] (19:39)

### Version 4: specialist workflows

In version 3, one long prompt holds the rules for flights, hotels, cars and trips. The LLM ignores some rules or applies one task's rules to another. The demo showed it: asked to change a flight, version 3 once tried to **cancel and rebook** instead of simply updating.[^langchain-2024-support] (8:05; 26:10)

So split the work:
- A **primary assistant** talks to the user, answers general questions and passes specific jobs on.
- Each **specialist** (flights, hotels...) has a short prompt and only its own tools.

**Analogy:** A website doesn't put search, checkout and settings on one page. Each task gets a page designed for it.[^langchain-2024-support] (28:23)

Four ideas make this work:

1. **The specialist talks to the user directly.** It doesn't report back after every message.[^langchain-2024-support]
2. **A stack remembers who is in charge.** A **stack** is a pile: you add to the top (*push*) and remove from the top (*pop*). Going to the flight desk pushes `"flights"`. Finishing pops it.[^langchain-2024-support] (30:36)
3. **An exit tool**, `CompleteOrEscalate`. The specialist calls it when the job is done **or the user changes their mind**. Without it, the user is stuck at the wrong desk.[^langchain-2024-support] (31:51)
4. **Everyone shares the message list.** The user never has to repeat themselves. The price: a specialist may get confused about its role. So on entry, add a message that says "You are now the flights assistant". The tutorial found this reminder **at the end** of a long chat works better than the system prompt alone.[^langchain-2024-support] (35:32)

```mermaid
flowchart TD
    U([User message]) --> F[fetch_user_info]
    F -.->|stack is empty| P[Primary assistant]
    F -.->|top of stack: flights| FA
    F -.->|top of stack: hotels| HA
    P -.->|delegate: push| FA[Flights specialist<br/>own prompt, own tools]
    P -.->|delegate: push| HA[Hotels specialist<br/>own prompt, own tools]
    FA -.->|CompleteOrEscalate: pop| P
    HA -.->|CompleteOrEscalate: pop| P
    P -.-> E([Reply to user])
    FA -.-> E
    HA -.-> E
```

> A specialist **doesn't have to be an agent**. It can be a fixed checklist with no LLM at all.[^langchain-2024-support] (27:44)

## Build it

*The code is shortened from the tutorial: two specialists instead of four, and small dictionaries instead of a database.*[^langchain-2024-support]

### Shared setup: tools

```python
from typing import Annotated
from langchain_core.messages import HumanMessage, SystemMessage, ToolMessage
from langchain_core.runnables import RunnableConfig
from langchain_core.tools import tool
from langchain_openai import ChatOpenAI
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, MessagesState, StateGraph
from langgraph.prebuilt import ToolNode
from pydantic import BaseModel, Field

model = ChatOpenAI(model="gpt-4o-mini")

BOOKINGS = {"passenger-1": {"flight": "LX100", "hours_to_departure": 30}}
FLIGHTS = {"LX200": "tomorrow 09:00", "LX300": "tomorrow 18:00"}

@tool
def search_flights() -> dict:
    """List the flights you can rebook to, with departure times."""
    return FLIGHTS

@tool
def update_flight(new_flight: str, config: RunnableConfig) -> str:
    """Move the signed-in passenger to another flight, e.g. 'LX200'."""
    booking = BOOKINGS[config["configurable"]["passenger_id"]]     # from login, not from the LLM
    if new_flight not in FLIGHTS:
        return f"Error: unknown flight '{new_flight}'. Call search_flights to see valid ones."
    if booking["hours_to_departure"] < 3:                          # the policy, enforced in code
        return "Error: flights can't be changed less than 3 hours before departure."
    booking["flight"] = new_flight
    return f"Moved to {new_flight}."

@tool
def search_hotels(city: str) -> list[str]:
    """List hotels in a city."""
    return [f"{city} Central Hotel", f"{city} Lake Hotel"]

@tool
def book_hotel(name: str) -> str:
    """Book a hotel by its exact name."""
    return f"Booked {name}."
```

**Two rules to copy:**
- **Enforce policies inside the tool.** The LLM can ignore a rule in its prompt. It can't ignore an `if`.
- **Take the user's ID from `config`**, which your login system fills in. The LLM never sees it, so it can't change someone else's booking.

### Version 3 in code

```python
class SupportState(MessagesState):
    user_info: str

def fetch_user_info(state: SupportState, config: RunnableConfig):
    return {"user_info": str(BOOKINGS[config["configurable"]["passenger_id"]])}

safe_tools = [search_flights, search_hotels]
sensitive_tools = [update_flight, book_hotel]
SENSITIVE = {t.name for t in sensitive_tools}
llm = model.bind_tools(safe_tools + sensitive_tools)               # the LLM sees ONE list

def assistant(state: SupportState):
    system = SystemMessage(f"You are an airline support assistant. Booking: {state['user_info']}")
    return {"messages": [llm.invoke([system] + state["messages"])]}

def route_tools(state: SupportState):
    calls = state["messages"][-1].tool_calls
    if not calls:
        return END
    if any(call["name"] in SENSITIVE for call in calls):           # one risky call is enough
        return "sensitive_tools"
    return "safe_tools"

graph = StateGraph(SupportState)
graph.add_node("fetch_user_info", fetch_user_info)
graph.add_node("assistant", assistant)
graph.add_node("safe_tools", ToolNode(safe_tools))
graph.add_node("sensitive_tools", ToolNode(safe_tools + sensitive_tools))   # may get a mix
graph.add_edge(START, "fetch_user_info")
graph.add_edge("fetch_user_info", "assistant")
graph.add_conditional_edges("assistant", route_tools, ["safe_tools", "sensitive_tools", END])
graph.add_edge("safe_tools", "assistant")
graph.add_edge("sensitive_tools", "assistant")

support_v3 = graph.compile(checkpointer=InMemorySaver(), interrupt_before=["sensitive_tools"])
```

When it pauses, the user can **approve** or **refuse**:[^langchain-2024-support] (16:13)

```python
def approve(app, config):
    return app.invoke(None, config)                                # carry on as planned

def refuse(app, config, reason):
    calls = app.get_state(config).values["messages"][-1].tool_calls
    answers = [ToolMessage(f"The user refused this action. Reason: {reason}",
                           tool_call_id=call["id"]) for call in calls]
    return app.invoke({"messages": answers}, config)               # the LLM adapts

config = {"configurable": {"thread_id": "trip-1", "passenger_id": "passenger-1"}}
support_v3.invoke({"messages": [HumanMessage("Move me to LX200, please")]}, config)
print(support_v3.get_state(config).next)                           # ('sensitive_tools',)
result = refuse(support_v3, config, "I want an evening flight")    # the LLM now suggests LX300
print(BOOKINGS["passenger-1"]["flight"])                           # still LX100
```

**Why send a `ToolMessage` when refusing?** The LLM asked for a tool and expects a result. "Refused, because..." is that result. If you leave it out, many chat APIs return an error.

### Version 4 in code

The state gets a stack. Its reducer understands two kinds of updates: a name (push) and `"pop"`.

```python
def update_stack(stack: list[str], change: str | None) -> list[str]:
    if change is None:
        return stack
    return stack[:-1] if change == "pop" else stack + [change]

class TeamState(SupportState):
    dialog: Annotated[list[str], update_stack]                     # who is in charge

class CompleteOrEscalate(BaseModel):
    """Call this when the task is done, or the user wants something you can't do."""
    reason: str

class ToFlights(BaseModel):
    """Hand over to the specialist for changing flights."""
    request: str = Field(description="What the user wants, in one sentence")

class ToHotels(BaseModel):
    """Hand over to the specialist for booking hotels."""
    request: str = Field(description="What the user wants, in one sentence")

def answer_tool_call(state, text):                                 # every tool call needs a result
    return ToolMessage(text, tool_call_id=state["messages"][-1].tool_calls[0]["id"])

def run_llm(prompt, tools, state):
    system = SystemMessage(f"{prompt}\nBooking: {state['user_info']}")
    bound = model.bind_tools(tools, parallel_tool_calls=False)     # one call at a time
    return {"messages": [bound.invoke([system] + state["messages"])]}
```

`ToFlights`, `ToHotels` and `CompleteOrEscalate` do no work. They are **signals**: the LLM "calls" one, and the router moves control. All specialists have the same shape, so one function builds them:

```python
def add_specialist(graph, name, prompt, safe, sensitive):
    sensitive_names = {t.name for t in sensitive}

    def enter(state):                                              # push + role reminder
        return {"dialog": name, "messages": [answer_tool_call(state,
            f"You are now the {name} assistant. Continue from the conversation above and "
            f"use your tools. If the user changes their mind, call CompleteOrEscalate.")]}

    def specialist(state):
        return run_llm(prompt, safe + sensitive + [CompleteOrEscalate], state)

    def route(state):
        calls = state["messages"][-1].tool_calls
        if not calls:
            return END                                             # reply straight to the user
        if calls[0]["name"] == "CompleteOrEscalate":
            return "leave"
        return f"{name}_sensitive" if calls[0]["name"] in sensitive_names else f"{name}_safe"

    graph.add_node(f"enter_{name}", enter)
    graph.add_node(name, specialist)
    graph.add_node(f"{name}_safe", ToolNode(safe))
    graph.add_node(f"{name}_sensitive", ToolNode(sensitive))
    graph.add_edge(f"enter_{name}", name)
    graph.add_conditional_edges(name, route,
                                [f"{name}_safe", f"{name}_sensitive", "leave", END])
    graph.add_edge(f"{name}_safe", name)
    graph.add_edge(f"{name}_sensitive", name)

def primary(state):
    return run_llm("You are the main airline assistant. Hand flight changes and hotel "
                   "bookings to a specialist. Don't mention specialists to the user.",
                   [ToFlights, ToHotels], state)

def route_primary(state):
    calls = state["messages"][-1].tool_calls
    if not calls:
        return END
    return {"ToFlights": "enter_flights", "ToHotels": "enter_hotels"}[calls[0]["name"]]

def leave(state):
    return {"dialog": "pop", "messages": [answer_tool_call(state,
            "Back with the main assistant. Continue helping the user.")]}

def who_is_in_charge(state):
    return state["dialog"][-1] if state.get("dialog") else "primary"

graph = StateGraph(TeamState)
graph.add_node("fetch_user_info", fetch_user_info)
graph.add_node("primary", primary)
graph.add_node("leave", leave)
add_specialist(graph, "flights", "You change flights. Offer options before changing.",
               safe=[search_flights], sensitive=[update_flight])
add_specialist(graph, "hotels", "You book hotels.",
               safe=[search_hotels], sensitive=[book_hotel])

graph.add_edge(START, "fetch_user_info")
graph.add_conditional_edges("fetch_user_info", who_is_in_charge, ["primary", "flights", "hotels"])
graph.add_conditional_edges("primary", route_primary, ["enter_flights", "enter_hotels", END])
graph.add_edge("leave", "primary")

support_v4 = graph.compile(checkpointer=InMemorySaver(),
                           interrupt_before=["flights_sensitive", "hotels_sensitive"])

config = {"configurable": {"thread_id": "trip-2", "passenger_id": "passenger-1"}}
support_v4.invoke({"messages": [HumanMessage("Move me to LX200, please")]}, config)
print(support_v4.get_state(config).values["dialog"])               # ['flights']
approve(support_v4, config)
print(BOOKINGS["passenger-1"]["flight"])                           # LX200
```

**Follow one request through the graph:**

| Step | Node | What happens |
|---|---|---|
| 1 | `primary` | Calls `ToFlights` |
| 2 | `enter_flights` | Pushes `"flights"` and adds the role reminder |
| 3 | `flights` | Calls `update_flight("LX200")` |
| 4 | **pause** | The user approves |
| 5 | `flights_sensitive` | Changes the booking |
| 6 | `flights` | Calls `CompleteOrEscalate` |
| 7 | `leave` → `primary` | Pops the stack, and the main assistant replies |

## When to use it

**Start with version 1 and move up only when you see the problem.** Every version adds code, and models keep improving: a split that helps today may be unnecessary later. Too much structure can even **hold a strong model back**.[^langchain-2024-support] (6:07)

| You notice... | Then... |
|---|---|
| It does things the user didn't want | Add approval (2, then 3) |
| It mixes up rules or picks wrong tools across tasks | Add specialists (4) |
| It's a simple question-and-answer bot | Stay with version 1 |

**Improve it further:**
- **Load policies on entry.** When the flight specialist starts, put the flight rules in its prompt. It then knows "under 3 hours = no change" *before* it tries.
- **Cheaper routing.** A small classifier can choose the specialist instead of an LLM.[^langchain-2024-support] (33:42; 44:50)
- **Make certain steps automatic.** In the demo, the car specialist forgot to call the exit tool after booking. A fixed edge would fix that.[^langchain-2024-support]
- **Evaluate each specialist separately** ([20](20-agent-failure-modes-and-evaluation.md)). You can improve hotels without breaking flights.[^langchain-2024-support] (29:10)
- **Handle empty replies.** Weaker models sometimes return nothing. The tutorial asks again when that happens.[^langchain-2024-support] (11:30)

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| The bot breaks a policy | The rule is only in the prompt | Enforce it in the tool as well |
| Users click "yes" without reading | Every step asks for approval | Reading is safe, so ask only for changes |
| The user is stuck with one specialist | There's no exit tool | Add `CompleteOrEscalate` |
| The LLM call fails after a refusal | The refused tool call got no answer | Send a `ToolMessage` with the reason |
| A simple bot is slow and hard to debug | It started with specialists | Go back to one loop |
| A specialist forgets its role in a long chat | The system prompt is far away | Remind it of its role when it takes over |
| The bot changes someone else's booking | The LLM supplied the user ID | Take the ID from the login system |

## Playbook checklist

- [ ] Build **one loop** first and write down what goes wrong.
- [ ] **Split tools into safe and sensitive**, and pause only before the sensitive ones.
- [ ] Put **policies in code**, and take the **user ID from your login system**.
- [ ] **Load what you already know** about the user before the LLM runs.
- [ ] Add specialists only when one prompt can't hold every task.
- [ ] Give each specialist a **focused prompt, few tools, an exit tool and a role reminder**.
- [ ] Keep a **stack** in the state to remember who is in charge.
- [ ] Evaluate each specialist separately.

## Practice

1. Add a "cars" specialist with `add_specialist`. What else must change in the graph?
2. Load the flight policy when the flights specialist starts, so it knows the 3-hour rule before it tries.
3. Replace the exit tool after a booking with a fixed edge. What do you gain and lose?

## Sources

> **Note:** The code was rewritten and shortened for LangGraph 1.3.3, and run with a stand-in for the LLM. It differs from the video in one way: its router checks **all** tool calls for a sensitive one, in case the LLM asks for several at once.

[^langchain-2024-support]: LangChain. "[Build a Customer Support Bot \| LangGraph](https://youtu.be/b3XsvoFWp4c)." LangChain, 2024-05-06. Video.
