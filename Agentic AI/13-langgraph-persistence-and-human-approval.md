# Persistence in LangGraph: Memory, Human Approval and Time Travel

> **In one line:** Save the graph's state after every step, and you get four abilities: remember a chat, pause for a human, go back in time, and recover after a crash. Add a second storage box, and the agent also remembers users across chats.

*Before this note:* [12 — Control Flow in LangGraph](12-langgraph-control-flow.md) (you need the tool loop from Example 5). [07 — Agent Memory](07-agent-memory.md) and [21 — Guardrails](21-guardrails-and-human-oversight.md) explain the ideas behind it.

## Why it matters

The chatbot in [12](12-langgraph-control-flow.md) forgets everything when `invoke` ends. It also runs any tool the LLM asks for, without checking with you. Both problems have the same fix: **persistence**, which means saving the state somewhere so it outlives one run.

| You want to... | LangGraph feature | Section |
|---|---|---|
| Continue a conversation | Checkpointer + thread | 1 |
| Carry on after a crash | Checkpointer + the same thread | 1 |
| Ask a human before a risky step | Interrupt | 2 |
| Go back and try something else | Time travel | 3 |
| Remember a user in *every* conversation | Store | 4 and 5 |
| Get all this without drawing a graph | Functional API | 6 |
| Show progress while the graph is still running | Streaming | 7 |

## Core concepts

All examples use this small math agent. It's the tool loop from [12](12-langgraph-control-flow.md), wrapped in a function so you can reuse it. `MessagesState` is a ready-made state with one key, `messages`, that uses the `add_messages` reducer.

```python
from langchain_core.messages import HumanMessage
from langchain_core.tools import tool
from langchain_openai import ChatOpenAI
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import MessagesState, START, StateGraph
from langgraph.prebuilt import ToolNode, tools_condition

model = ChatOpenAI(model="gpt-4o-mini")      # any chat model that can call tools

@tool
def add(a: float, b: float) -> float:
    """Add two numbers."""
    return a + b

@tool
def multiply(a: float, b: float) -> float:
    """Multiply two numbers."""
    return a * b

def build_agent(tools, **compile_options):
    llm = model.bind_tools(tools)

    def chat_node(state: MessagesState):
        return {"messages": [llm.invoke(state["messages"])]}

    graph = StateGraph(MessagesState)
    graph.add_node("chat_node", chat_node)
    graph.add_node("tools", ToolNode(tools))
    graph.add_edge(START, "chat_node")
    graph.add_conditional_edges("chat_node", tools_condition)
    graph.add_edge("tools", "chat_node")
    return graph.compile(**compile_options)
```

### 1. Checkpointer and threads: memory for one conversation

A **checkpointer** saves a snapshot of the whole state after every step. Each snapshot is a **checkpoint**. Checkpoints are grouped into a **thread**: one conversation, with its own ID.[^campusx-2025-persistence] (14:50–20:10)

**Analogy:** A video game with save slots. The game saves as you play (checkpoints). Each player has their own slot (thread), so loading slot 2 never shows you slot 3's progress.

```python
agent = build_agent([add, multiply], checkpointer=InMemorySaver())   # 1. give it a saver

def ask(text, config):
    result = agent.invoke({"messages": [HumanMessage(text)]}, config)
    return result["messages"][-1].content

chat_2 = {"configurable": {"thread_id": "2"}}                        # 2. name the thread
chat_3 = {"configurable": {"thread_id": "3"}}

ask("Hi, I'm Bob", chat_2)
print(ask("What is my name?", chat_2))     # same thread: it knows "Bob"
print(ask("What is my name?", chat_3))     # new thread: it has no idea
```

You send only the **new** message. LangGraph loads the older ones from the thread.[^langchain-2024-persistence] (0:08; 2:31–3:04)

- The checkpointer saves **all** state keys, not only messages.
- `InMemorySaver` is lost when the program stops. For real use, choose one backed by a database.[^campusx-2025-persistence] (14:50) [^langchain-2024-persistence] (2:14)
- With a checkpointer, `thread_id` is **required**. Without it you get a `ValueError`.

**Keeping the chat after a restart.** **SQLite** is a database kept in a single file. Swap the saver, and nothing else changes:[^campusx-2025-sqlite] (3:39) [^langchain-2026-academy] (module-2)

```python
import sqlite3
from langgraph.checkpoint.sqlite import SqliteSaver      # pip install langgraph-checkpoint-sqlite

connection = sqlite3.connect("chats.db", check_same_thread=False)    # creates the file if needed
agent = build_agent([add, multiply], checkpointer=SqliteSaver(connection))
saved_chat = {"configurable": {"thread_id": "math-chat"}}

ask("Add 3 and 4", saved_chat)
print(ask("Multiply that by 2", saved_chat))      # "that" = 7, even if you restart in between
```

`check_same_thread=False` lets Python use the connection from several threads of the program. (Those are Python's threads, not chat threads.)[^campusx-2025-sqlite] (7:37) To build a full chat app on top of this, see [17](17-chatbot-app-with-streaming-and-sqlite.md).

**For many users: Postgres.** SQLite is one file. **Postgres** is a database server that many programs can use at once. The easiest way to try it is **Docker**, a tool that runs a program in its own isolated box, so you don't have to install it. Describe the box in `docker-compose.yml`, then start it with `docker compose up -d`. The setup is adapted from CampusX:[^campusx-2026-shortterm] (11:16–12:38) [^campusx-2026-memory]

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres      # for your own computer only
      POSTGRES_DB: postgres
    ports:
      - "5442:5432"                    # your computer's port : port inside the box
```

```python
from langgraph.checkpoint.postgres import PostgresSaver
# pip install langgraph-checkpoint-postgres "psycopg[binary,pool]"

DB_URI = "postgresql://postgres:postgres@localhost:5442/postgres"

with PostgresSaver.from_conn_string(DB_URI) as checkpointer:
    checkpointer.setup()               # creates the tables; needed the first time
    agent = build_agent([add, multiply], checkpointer=checkpointer)
    ask("Hi, I'm Bob", chat_2)         # use the agent INSIDE the with block
```

When the `with` block ends, the connection closes. An agent used after that fails.

**What's inside a checkpoint.** `agent.get_state(config)` returns a `StateSnapshot`. The useful parts:

| Field | What it tells you |
|---|---|
| `values` | The state at that moment |
| `next` | Which node would run next. Empty = finished. |
| `config` | Its address: `thread_id` + `checkpoint_id` |
| `metadata["step"]` | The step number |
| `created_at` | When it was saved |

Source: [^langchain-2026-academy] (module-2)

`agent.get_state_history(config)` returns all of them, newest first. A graph with two nodes in a row saves **four**: one for the new input, one before the first node, and one after each node.[^campusx-2025-persistence] (25:35)

**Recovering from a crash.** **Fault tolerance** means a failure doesn't cost you the work already done. Run the graph again with the **same thread** and `None` as input ("nothing new, carry on"):[^campusx-2025-persistence] (9:51–10:15; 38:05)

```python
from typing import TypedDict
from langgraph.graph import END

class JobState(TypedDict):
    step_1: str
    step_2: str

server_is_down = True

def first(state: JobState):
    print("running step 1")
    return {"step_1": "done"}

def second(state: JobState):
    print("running step 2")
    if server_is_down:
        raise ConnectionError("The server is down")
    return {"step_2": "done"}

graph = StateGraph(JobState)
graph.add_node("first", first)
graph.add_node("second", second)
graph.add_edge(START, "first")
graph.add_edge("first", "second")
graph.add_edge("second", END)
job = graph.compile(checkpointer=InMemorySaver())
job_thread = {"configurable": {"thread_id": "job-1"}}

try:
    job.invoke({"step_1": ""}, job_thread)      # prints: running step 1, running step 2, then crashes
except ConnectionError:
    print(job.get_state(job_thread).next)       # ('second',)

server_is_down = False
print(job.invoke(None, job_thread))             # prints only "running step 2", then the full result
```

Step 1 doesn't run again. But the step that failed starts **from its first line**, so anything it did before the crash may happen twice. If the whole *program* might stop, you need a database checkpointer. `InMemorySaver` disappears with it.

### 2. Human-in-the-loop: pause and ask

**Human-in-the-loop (HITL)** means a person approves or corrects a step. Because the state is saved, the graph can **stop completely** and continue minutes or days later.[^campusx-2025-hitl] (14:21) [^campusx-2025-persistence] (44:28)

**Analogy:** An assistant leaves a letter on your desk for a signature. They don't stand there waiting. They do other work and pick it up once you've signed.

**Why not let the agent do everything?** Agents still struggle with unclear requests, invented facts, money and ethical judgment. The CampusX video gives two core reasons for keeping a human in the loop:[^campusx-2025-hitl] (4:22)

- **Accuracy:** LLMs aren't perfect. They make mistakes, misread unclear requests and invent facts. A person catches this before it does damage.
- **Accountability:** for a serious decision, a person must be responsible, not a program.[^campusx-2025-hitl] (6:30)

There are five common reasons to pause:

| Reason | Example |
|---|---|
| **Approve an action** | "May I buy 10 shares?" |
| **Review and edit** | The agent drafts an email. You fix a sentence, then it's sent. |
| **Clear up an unclear request** | "Book a flight to Paris." "Which date?" |
| **Escalate** | The agent can't or shouldn't decide, so a person takes over ([21](21-guardrails-and-human-oversight.md)) |
| **Debug** | Stop before a step that goes wrong, and look at the state |

Source: [^campusx-2025-hitl] (11:36) [^langchain-2026-academy] (module-3)

The videos show three ways, from oldest to newest:

| Way | How | Verdict |
|---|---|---|
| Ask inside the tool node with Python's `input()` | The program sits and waits | Fine for a notebook demo only |
| **Static interrupt**: `interrupt_before` / `interrupt_after` | You list **nodes** to pause at when compiling | Simple. Pauses **every** time. |
| **Dynamic interrupt**: `interrupt()` | You call it **inside your code**, with a question | Most flexible. Pauses only where and when you say. |

Source: [^langchain-2024-hitl] (0:54–1:35) [^langchain-2024-olympiad] [^langchain-2025-functional] (8:12)

#### Dynamic: `interrupt()`

```python
from langgraph.types import Command, interrupt

@tool
def send_email(to: str, body: str) -> str:
    """Send an email to one person."""
    answer = interrupt({"question": "Send this email?", "to": to, "body": body})   # pauses here
    if answer != "yes":
        return f"Not sent. The user said: {answer}"      # the LLM reads this and can adapt
    return f"Email sent to {to}."

agent = build_agent([send_email], checkpointer=InMemorySaver())
config = {"configurable": {"thread_id": "email-1"}}

paused = agent.invoke({"messages": [HumanMessage("Email bob@example.com to say hi")]}, config)
print(paused["__interrupt__"][0].value)                  # show this to the user

final = agent.invoke(Command(resume="yes"), config)      # same thread_id!
print(final["messages"][-1].content)
```

1. `interrupt(value)` stops the graph. `value` is whatever the person needs to see.
2. `Command(resume=...)` continues. Its value becomes what `interrupt()` returns.
3. The answer can be yes/no, or **feedback** such as "make it more formal".[^langchain-2025-functional] (8:12–8:43)

```mermaid
sequenceDiagram
    participant U as Human
    participant G as Graph
    participant C as Checkpointer
    U->>G: "Email Bob to say hi"
    G->>C: save state
    G-->>U: interrupt: "Send this email?"
    Note over G: stopped, nothing is running
    U->>G: Command(resume="yes")
    G->>C: load state
    G-->>U: "Done, the email was sent"
```

**In a chat program**, check after every turn whether the graph has paused. This loop works with any agent in this note:[^campusx-2025-hitl] (31:22)

```python
def chat_turn(text, config, ask_human=input):
    result = agent.invoke({"messages": [HumanMessage(text)]}, config)
    while result.get("__interrupt__"):                           # there may be several pauses
        question = result["__interrupt__"][0].value
        result = agent.invoke(Command(resume=ask_human(f"{question} ")), config)
    return result["messages"][-1].content
```

CampusX's version checks with `if`, so it handles only one pause per turn. With `while`, a second question isn't missed.[^campusx-2025-tutorials]

> ⚠️ **When in doubt, the answer must be "no".** CampusX's first example asks for "(y/n)", but its code refuses only if the answer is exactly `"no"`. Type `n`, and the action is **approved**. Checks like this are called **fail-open**. Turn it around, as `send_email` does above: continue **only** on a clear "yes", and treat everything else as a refusal. The course's second example, a tool that buys stocks, does it this way.

> **On resume, the paused node runs again from its first line.** Anything the node did *before* the pause happens a second time.
>
> **Note:** Our test, LangGraph 1.3.3: if the LLM asks for a safe tool and an interrupting tool **in the same turn**, `ToolNode` runs both, pauses, then runs the safe one **again** on resume. So put `interrupt()` first in a tool, and keep risky tools in their own node ([22](22-customer-support-agent.md) does this).

#### Static: `interrupt_before` and `interrupt_after`

```python
agent = build_agent([add, multiply], checkpointer=InMemorySaver(), interrupt_before=["tools"])
config = {"configurable": {"thread_id": "math-1"}}

agent.invoke({"messages": [HumanMessage("Add 3 and 4")]}, config)
snapshot = agent.get_state(config)
print(snapshot.next)                                     # ('tools',) = where it stopped
print(snapshot.values["messages"][-1].tool_calls)        # what it wants to do

result = agent.invoke(None, config)                      # None = "no new input, carry on"
print(result["messages"][-1].content)
```

While it's paused you can also **edit the state**. The coding-contest agent in [24](24-agent-case-studies-and-challenges.md) uses this to let a person drop in a hint:[^langchain-2024-olympiad]

```python
agent.update_state(config, {"messages": [HumanMessage("Hint: check the edge cases.")]})
```

> Add a hint like this only after the tools have run (`interrupt_after=["tools"]`). Many chat APIs reject a tool request that isn't followed by its result.

To **replace** a message instead of adding one, send the new text with the old message's ID. `add_messages` then overwrites it ([14](14-langgraph-state-and-messages.md), section 4).

You can also choose the pause for a single run, without compiling again: `agent.invoke(inputs, config, interrupt_before=["tools"])`.[^langchain-2026-academy] (module-3)

#### A node that stands for the human

Sometimes feedback should send the graph **back** to redo a step. Add an empty node as a placeholder, pause before it, and write the person's answer into the state **as if that node had said it** (`as_node`). The edges after it then decide where to go.[^langchain-2026-academy] (module-4)

```python
from typing import Literal, TypedDict
from langgraph.graph import END

class TeamState(TypedDict):
    topic: str
    feedback: str | None
    team: str

def propose_team(state: TeamState):
    extra = f" Take this into account: {state['feedback']}" if state.get("feedback") else ""
    return {"team": model.invoke([HumanMessage(f"Suggest 3 analysts for {state['topic']}.{extra}")]).content}

def human_feedback(state: TeamState):
    """Does nothing. It's only a place to pause."""
    return {}

def after_feedback(state: TeamState) -> Literal["propose_team", "__end__"]:
    return "propose_team" if state.get("feedback") else END

graph = StateGraph(TeamState)
graph.add_node("propose_team", propose_team)
graph.add_node("human_feedback", human_feedback)
graph.add_edge(START, "propose_team")
graph.add_edge("propose_team", "human_feedback")
graph.add_conditional_edges("human_feedback", after_feedback)
team_graph = graph.compile(checkpointer=InMemorySaver(), interrupt_before=["human_feedback"])

config = {"configurable": {"thread_id": "team-1"}}
team_graph.invoke({"topic": "electric cars"}, config)                       # pauses with a first team
team_graph.update_state(config, {"feedback": "Add a battery expert"}, as_node="human_feedback")
print(team_graph.invoke(None, config)["team"])                              # a new team, paused again
team_graph.update_state(config, {"feedback": None}, as_node="human_feedback")
team_graph.invoke(None, config)                                             # happy: the graph ends
```

Without `as_node="human_feedback"`, LangGraph would still run the empty node afterwards. Newer code can do the same with `interrupt()` inside the node, which is usually shorter.

> **Note:** The academy course also shows `NodeInterrupt`, an error you raise inside a node to pause it.[^langchain-2026-academy] (module-3) It has been **deprecated** since LangGraph 1.0. **[citation needed]** Use `interrupt()`. With `NodeInterrupt`, resuming without changing the state just hits the same pause again.

### 3. Time travel: go back and take another path

Every checkpoint is still there. You can look at them, replay from one, or take a different path.[^campusx-2025-persistence] (47:36)

**Analogy:** Reload an earlier save. Play on the same way (replay), or choose the other door (fork). Your first play-through isn't erased.

| | What it means | How |
|---|---|---|
| **Look** | Read the state now, or at any earlier step | `get_state`, `get_state_history` |
| **Replay** | Continue from an old checkpoint with **no** changes | `invoke(None, old.config)` |
| **Fork** | Continue from an old checkpoint with **something different** | Send a new message, or change the state first |

Source: [^langchain-2026-academy] (module-3) [^langchain-2025-functional] (11:38–12:25)

**Fork by sending a new message:**

```python
agent = build_agent([add, multiply], checkpointer=InMemorySaver())
config = {"configurable": {"thread_id": "travel-1"}}
agent.invoke({"messages": [HumanMessage("Add 3 and 4")]}, config)              # 7
agent.invoke({"messages": [HumanMessage("Multiply that by 2")]}, config)       # 14

# The history lists the newest first. `next` is empty when a run had finished.
finished = [s for s in agent.get_state_history(config) if not s.next]
after_first_question = finished[1]                       # [0] is after "multiply by 2"

fork = agent.invoke({"messages": [HumanMessage("Multiply that by 3")]},
                    after_first_question.config)         # thread_id + checkpoint_id
print(fork["messages"][-1].content)                      # 7 x 3 = 21, not 14 x 3
```

**Fork by changing the past.** Here we rewrite the first question itself. The same message ID means "replace", and `update_state` returns the address of the new checkpoint:

```python
before_first_answer = [s for s in agent.get_state_history(config) if s.next == ("chat_node",)][-1]
question = before_first_answer.values["messages"][0]                # "Add 3 and 4"

new_config = agent.update_state(before_first_answer.config,
                                {"messages": [HumanMessage("Add 3 and 5", id=question.id)]})
print(agent.invoke(None, new_config)["messages"][-1].content)       # 3 + 5 = 8
```

`update_state` only **saves** a new checkpoint. Nothing runs until you call `invoke(None, new_config)`. The old checkpoints stay in the history.[^langchain-2026-academy] (module-3)

It's useful for debugging ("what if it had chosen the other tool?") and for an "edit my last message" button.[^campusx-2025-persistence] (48:21)

> **Note:** Replay isn't a recording. The academy notebook says LangGraph just re-plays steps it has already run.[^langchain-2026-academy] (module-3) Our test, LangGraph 1.3.3: steps **after** the checkpoint really **run again**, including LLM calls and tools. You pay again, the answer can differ, and an email tool would send a second email. The CampusX notebook shows this nicely: replaying from just before "write a joke about pizza" gives a *different* pizza joke.[^campusx-2025-tutorials]

### 4. Store: memory across conversations

A thread is one conversation. Facts such as the user's name should survive into **every** conversation. That's the job of the **store**.

**Analogy:** A doctor's notes from today's visit are the thread. Your permanent medical file is the store, and every visit can open it.

| | Checkpointer | Store |
|---|---|---|
| Remembers | One thread | Across all threads |
| Memory type | Short-term | Long-term |
| Who writes | LangGraph, automatically | **Your code**, when you choose |
| Holds | The state after each step | Small documents (dictionaries) you define |
| Found by | `thread_id` | `namespace` + `key`, or by search |

Source: [^langchain-2025-functional] (15:01) [^langchain-2024-semantic]

A **namespace** is like a folder path. Put the user ID in it, so users never see each other's memories.[^campusx-2026-longterm] (12:05)

```python
from langgraph.store.memory import InMemoryStore

store = InMemoryStore()
store.put(("memories", "user-1"), "food", {"text": "Loves spicy food"})   # namespace, key, value
store.put(("memories", "user-2"), "food", {"text": "Is vegetarian"})

print(store.get(("memories", "user-1"), "food").value)        # {'text': 'Loves spicy food'}
print(len(store.search(("memories", "user-1"))))              # 1: only this user's memories
```

**Connecting it to an agent** takes two steps, the same two as in LangChain's memory template:[^langchain-2024-memoryagents] (2:07–4:33)

1. **Before the LLM call**, search the store and put the results in the system prompt.
2. **Give the LLM a tool** to save new facts.

```python
import uuid
from typing import Annotated
from langchain_core.messages import SystemMessage
from langchain_core.runnables import RunnableConfig
from langgraph.prebuilt import InjectedStore
from langgraph.store.base import BaseStore

def namespace(config):
    return ("memories", config["configurable"]["user_id"])     # set by YOUR code, not the LLM

@tool
def save_memory(content: str, config: RunnableConfig,
                store: Annotated[BaseStore, InjectedStore()],
                memory_id: str | None = None) -> str:
    """Save one fact about the user for future conversations.

    To correct an old memory, pass its memory_id. Otherwise leave memory_id empty.
    """
    store.put(namespace(config), memory_id or str(uuid.uuid4()), {"text": content})
    return "Memory saved."

memory_llm = model.bind_tools([save_memory])

def chat_with_memory(state: MessagesState, config: RunnableConfig, *, store: BaseStore):
    found = store.search(namespace(config), query=state["messages"][-1].content, limit=10)
    memories = "\n".join(f"- [{m.key}] {m.value['text']}" for m in found)
    system = SystemMessage(f"You are a helpful assistant. Save important facts about the user.\n"
                           f"What you know about this user:\n{memories or '(nothing yet)'}")
    return {"messages": [memory_llm.invoke([system] + state["messages"])]}

graph = StateGraph(MessagesState)
graph.add_node("chat", chat_with_memory)
graph.add_node("tools", ToolNode([save_memory]))
graph.add_edge(START, "chat")
graph.add_conditional_edges("chat", tools_condition)
graph.add_edge("tools", "chat")
memory_agent = graph.compile(checkpointer=InMemorySaver(), store=store)    # both kinds of memory

monday = {"configurable": {"thread_id": "monday", "user_id": "lance"}}
friday = {"configurable": {"thread_id": "friday", "user_id": "lance"}}     # new thread, same user
memory_agent.invoke({"messages": [HumanMessage("Hi, my name is Lance")]}, monday)
answer = memory_agent.invoke({"messages": [HumanMessage("What's my name?")]}, friday)
print(answer["messages"][-1].content)                                      # it knows: Lance
```

**Notice two safety details:**
- LangGraph fills in `config` and `store`. The LLM never sees them, so it **can't ask for another user's data**.[^langchain-2024-memoryagents] (4:04) [^langchain-2024-semantic] (4:54)
- The `memory_id` lets the LLM **update** a fact ("I moved to Paris") instead of storing two facts that disagree.[^langchain-2024-memoryagents] (4:33)

**Keeping the store after a restart.** `InMemoryStore` is lost when the program stops, just like `InMemorySaver`. `PostgresStore` works like `PostgresSaver` in section 1: same database, same `with` block, and `store.setup()` the first time.[^campusx-2026-longterm] [^campusx-2026-memory]

```python
from langgraph.store.postgres import PostgresStore

with PostgresStore.from_conn_string(DB_URI) as store:
    store.setup()
    memory_agent = graph.compile(checkpointer=InMemorySaver(), store=store)
```

For a bigger version with a user profile, a to-do list and saved instructions, see [16](16-long-term-memory-agent.md).

> **Note:** Saving a wrong "fact" affects every future chat. The functional-API video therefore asks for approval (section 2) before each memory is written.[^langchain-2025-functional] (16:54)

### 5. Semantic search: find the *right* memories

After many chats there are too many memories for one prompt. There are two ways to get this wrong:[^langchain-2024-memoryagents] (2:07–2:16)

- **Too many** memories in the prompt: the useful one is buried, and the rest distract the LLM.
- **Too few**: the one you needed is missing.

**Semantic search** finds memories by **meaning**, using embeddings ([07](07-agent-memory.md), section 4). You then take the closest few.

**Analogy:** Ask a librarian for "something about feeling lonely". They don't look for the word "lonely" in titles. They know which books fit.

It needs **three ingredients**: a store, an index setting with an embedding model, and a node that searches.[^langchain-2024-semantic] (1:31)

```python
from langchain_openai import OpenAIEmbeddings

store = InMemoryStore(index={
    "embed": OpenAIEmbeddings(model="text-embedding-3-small"),
    "dims": 1536,                   # length of this model's vectors
    "fields": ["text"],             # which fields to embed; the default is the whole document
})
user = ("memories", "user-1")
store.put(user, "m1", {"text": "I love pizza"})
store.put(user, "m2", {"text": "I prefer Italian food"})
store.put(user, "m3", {"text": "I am a plumber"})
store.put(user, "m4", {"text": "Log entry 4711"}, index=False)      # stored, but not embedded

for item in store.search(user, query="What food does the user like?", limit=2):
    print(item.value["text"], item.score)            # the food memories come first
```

In the agent above, `chat_with_memory` already passes a `query`. Give it this store and it searches by meaning, with no other change.

> **Note:** Our test, LangGraph 1.3.3:
> - Without an `index` setting, `query` is **ignored without a warning**. You just get unsorted items.
> - Items saved with `index=False` can still show up in a search, at the end and with the score `None`. Use a small `limit`, or skip items without a score.

In the videos, the index is set in `langgraph.json`, the settings file for LangGraph's hosted platform. The idea is the same.[^langchain-2024-semantic]

### 6. The functional API: the same powers without a graph

Maybe you already have an agent written as a plain `while` loop. The **functional API** adds persistence with two decorators. (A **decorator** is an `@name` line above a function that gives it extra abilities.)[^langchain-2025-functional]

| Decorator | Put it on | What it does |
|---|---|---|
| `@entrypoint` | The main function | Takes the checkpointer and store, and gives you `invoke`, `stream` and so on |
| `@task` | Each slow or costly step | Saves the step's result, so it **isn't repeated** after a pause |

Source: [^langchain-2025-functional] (4:00–4:24)

**Analogy:** The graph API is an architect's drawing of a house. The functional API adds smoke alarms and a power backup to the house you already live in.

```python
from langgraph.func import entrypoint, task
from langgraph.graph import add_messages

math_tools = {"add": add, "multiply": multiply}
math_llm = model.bind_tools(list(math_tools.values()))

@task
def call_llm(messages):
    return math_llm.invoke(messages)

@task
def call_tool(tool_call):
    if interrupt({"approve?": tool_call["name"], "args": tool_call["args"]}) is not True:
        return {"role": "tool", "content": "The user rejected this tool call.",
                "tool_call_id": tool_call["id"]}
    return math_tools[tool_call["name"]].invoke(tool_call)

@entrypoint(checkpointer=InMemorySaver())
def math_agent(messages, previous=None):              # previous = what the last run returned
    history = add_messages(previous or [], messages)
    reply = call_llm(history).result()                # a task returns a "future"; .result() waits
    while reply.tool_calls:
        results = [call_tool(call).result() for call in reply.tool_calls]
        history = add_messages(history, [reply, *results])
        reply = call_llm(history).result()
    return add_messages(history, [reply])

config = {"configurable": {"thread_id": "func-1"}}
math_agent.invoke([HumanMessage("Add 3 and 4")], config)          # pauses for approval
result = math_agent.invoke(Command(resume=True), config)
print(result[-1].content)
```

A normal `while` loop, no nodes, no edges. On resume, `math_agent` starts from the top, but the first `call_llm` is **not** paid for again: its saved result is reused.[^langchain-2025-functional] (11:38)

| | Graph API ([12](12-langgraph-control-flow.md)) | Functional API |
|---|---|---|
| You write | State, nodes, edges | Ordinary Python (`if`, `while`) |
| You can draw it | Yes | No fixed graph to draw |
| Good when | The flow is complex, or others must understand it | You already have working code, or the flow is simple |

Source: [^langchain-2025-functional]

### 7. Streaming: show progress while it runs

`invoke` shows nothing until the whole graph is done. **Streaming** hands you pieces as they appear.

**Analogy:** A pizza app. `invoke` is silence until the doorbell rings. Streaming tells you "in the oven", then "on its way".

- Streaming doesn't make the model faster. An LLM writes one **token** (a piece of a word) at a time, and streaming shortens the time to the **first** word. The last one arrives at the same moment. *Like a restaurant that brings each dish when it's ready: you start eating after five minutes, not forty.*[^campusx-2025-streaming] (4:13–7:00)
- The user can see early that an answer is going the wrong way.[^campusx-2025-streaming] (5:35)

You choose what you get with `stream_mode`:

| Mode | You get | Good for |
|---|---|---|
| `"updates"` | Only what each node **changed** | Progress: "searching... writing..." |
| `"values"` | The **whole state** after each step | Debugging |
| `"messages"` | The LLM's answer in small pieces (**tokens**), as it's written | The typing effect in a chat |

Source: [^langchain-2026-academy] (module-3)

```python
agent = build_agent([add, multiply], checkpointer=InMemorySaver())
config = {"configurable": {"thread_id": "stream-1"}}

for update in agent.stream({"messages": [HumanMessage("Add 3 and 4")]}, config, stream_mode="updates"):
    for node, change in update.items():
        print(node, "→", change["messages"][-1].type)          # chat_node → ai, tools → tool, ...
```

For tokens, each item is a pair: the piece of text, and details such as which node wrote it.[^campusx-2025-streaming] (12:15–14:08)

```python
question = {"messages": [HumanMessage("Tell me about the 49ers")]}
for piece, info in agent.stream(question, config, stream_mode="messages"):
    if info["langgraph_node"] == "chat_node":                  # skip text from other nodes
        print(piece.content, end="", flush=True)
```

- Pass a **list** of modes, such as `["updates", "messages"]`, and you get `(mode, data)` pairs.
- For a web page that shows the tokens as they arrive, see [17](17-chatbot-app-with-streaming-and-sqlite.md).
- When the graph pauses for a human, the `"updates"` stream contains an `__interrupt__` entry. That's your signal to show the question.

> **Note:** Older code gets tokens with `astream_events`, which reports every event inside the graph. It still works, but `stream_mode="messages"` is simpler. The academy notebook says this mode only exists on LangGraph's server.[^langchain-2026-academy] (module-3) Our test, LangGraph 1.3.3: it works locally too.

## Common mistakes & misconceptions

- **Changing the `thread_id` when you resume.** A new ID is a new conversation. The graph can't find the pause.
- **Work before `interrupt()`.** It runs again on resume. An email sent *before* the pause would be sent twice.
- **Thinking the checkpointer knows the user.** It knows the *thread*. Use the store for facts about a person.
- **Letting the LLM choose the `user_id`.** One clever prompt, and it reads someone else's memories. Take it from your login system.
- **Using `InMemorySaver` in production.** Every restart erases it.
- **Approving by default.** Continue only on a clear "yes". A typo must never buy something.
- **Sending the input again after a crash.** That starts a new run in the same thread. Use `invoke(None, config)` to carry on.
- **Pausing at every step.** People stop reading and click "yes". Pause only for risky actions ([22](22-customer-support-agent.md)).
- **Believing time travel undoes real actions.** It rewinds the *state*. A sent email stays sent, and a replay may send it again.

## Key takeaways

- **Checkpointer + `thread_id`** = memory for one conversation. It saves the whole state after each step.
- Use a **database** checkpointer (SQLite, Postgres) if chats must survive a restart.
- The same saved state allows **human approval**, **time travel** and **crash recovery**. After a crash, `invoke(None, config)` carries on from the step that failed.
- **`interrupt()`** pauses with a question, and **`Command(resume=...)`** answers it. The paused node restarts from its first line.
- **`interrupt_before` / `interrupt_after`** pause at whole nodes. Continue with `invoke(None, config)`.
- **Streaming** shows progress: `updates` for steps, `messages` for tokens.
- The **store** keeps facts **across threads**. Separate users by **namespace**.
- **Semantic search** picks the few memories that fit the current question.
- The **functional API** gives plain Python code the same features through `@entrypoint` and `@task`.

## Sources

> **Note:** The academy's notebooks were read; its videos were not watched. The examples are rewritten for LangGraph 1.3.3 and were run with a stand-in for the LLM in December 2026. The Postgres code was not run. The oldest videos use names that newer versions replaced, such as `MessageGraph` and `ToolExecutor`.

[^campusx-2025-hitl]: CampusX. "[Human in the loop (HITL) using LangGraph \| CampusX](https://youtu.be/xxqZzVZ4gE0)." CampusX, 2025-12-12. Video.
[^campusx-2025-persistence]: CampusX. "[Persistence in LangGraph \| Time Travel in LangGraph \| CampusX](https://youtu.be/_IPP7_Bi8uA)." CampusX, 2025-07-30. Video.
[^campusx-2025-sqlite]: CampusX. "[LangGraph + SQLite \| Chatbot with Database Integration \| CampusX](https://youtu.be/c6a47iX5JkU)." CampusX, 2025-08-08. Video.
[^campusx-2025-streaming]: CampusX. "[Streaming in LangGraph \| CampusX](https://youtu.be/D1PcZaeQ2eg)." CampusX, 2025-08-03. Video.
[^campusx-2025-tutorials]: CampusX. "[langgraph-tutorials](https://github.com/campusx-official/langgraph-tutorials)." Commit d700de2, 2025-12-16.
[^campusx-2026-longterm]: CampusX. "[Long Term Memory in LangGraph](https://youtu.be/KrXBcokM3Tc)." CampusX, 2026-01-07. Video.
[^campusx-2026-memory]: CampusX. "[memory-in-llms](https://github.com/campusx-official/memory-in-llms)." Commit d280e22, 2026-01-07.
[^campusx-2026-shortterm]: CampusX. "[How To Implement Short Term Memory Using LangGraph](https://youtu.be/FSBkTI1QuvY)." CampusX, 2026-01-03. Video.
[^langchain-2024-hitl]: LangChain. "[LangGraph: Human-in-the-Loop](https://youtu.be/9H4gwJGgvfg)." LangChain, 2024-01-17. Video.
[^langchain-2024-memoryagents]: LangChain. "[Smarter LangGraph Memory Agents with Semantic Search](https://youtu.be/-BKqJim5o-0)." LangChain, 2024-12-04. Video.
[^langchain-2024-olympiad]: LangChain. "[Build Computing Olympiad Agents with LangGraph](https://youtu.be/UqYzzjTmKj8)." LangChain, 2024-04-25. Video.
[^langchain-2024-persistence]: LangChain. "[LangGraph: Persistence](https://youtu.be/YE6A5d8kNp4)." LangChain, 2024-02-05. Video.
[^langchain-2024-semantic]: LangChain. "[Smarter Memory with Semantic Search in LangGraph](https://youtu.be/HfJ4h380J_U)." LangChain, 2024-12-05. Video.
[^langchain-2025-functional]: LangChain. "[LangGraph Functional API Overview](https://youtu.be/NXhyWJozM8A)." LangChain, 2025-01-29. Video.
[^langchain-2026-academy]: LangChain. "[langchain-academy](https://github.com/langchain-ai/langchain-academy)." Commit c91e13b, 2026-11-24.
