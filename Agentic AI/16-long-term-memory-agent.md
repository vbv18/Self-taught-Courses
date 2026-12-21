# Project: An Agent With Long-Term Memory

> **In one line:** A to-do assistant that remembers who you are, what you have to do and how you like things done, and that decides for itself when to save something.
>
> **Level:** Advanced · **Read first:** [13](13-langgraph-persistence-and-human-approval.md), sections 1 and 4 (threads and the store), [07](07-agent-memory.md) (memory types)

## The problem

[13](13-langgraph-persistence-and-human-approval.md) showed how to save a fact: give the LLM a `save_memory` tool and write one sentence to the store. Real assistants need more:

- Different **kinds** of memory. Your name, your to-dos and "always be brief" shouldn't sit in one pile.
- **Updates** that don't damage what's already saved.
- A decision about **when** to save.

**Analogy:** A new personal assistant keeps three things: a contact card about you, a to-do list, and a page titled "how my boss likes things done". This chapter builds those three.

## Core concepts

### 1. What to remember

| Kind of memory ([07](07-agent-memory.md)) | Simple meaning | In this project |
|---|---|---|
| **Semantic** | Facts | Your profile, and your to-dos |
| **Procedural** | How to do things | Your instructions: "include local shops in my to-dos" |

Saving instructions is powerful. The agent reads them in its system prompt every time, so it adapts to you without any change to the code.

### 2. When to save: in the hot path

Saving **in the hot path** means the agent saves *while* it's talking to you, as part of its answer.[^langchain-2026-academy] (module-5)

| | Always save (a fixed node after every reply) | Let the agent decide (a tool) |
|---|---|---|
| How | `chat → write_memory → END` | The LLM calls an "update memory" tool when it sees something useful |
| Good | Simple. It never forgets to check. | No wasted work on "thanks!" |
| Bad | An extra LLM call after every message | It can overlook something |

The project uses the second way. First, here's how to do the first way well.

#### The "always save" way, without duplicates

The CampusX notebook builds this in three stages: a bot that only **reads** memories, one that only **writes** them, and one that does both. Its first writer had a flaw. Tell it your name twice, and it's saved twice.[^campusx-2026-memory] (notebook 7) [^campusx-2026-longterm] (47:08)

The fix: show the LLM what's **already saved**, and let it mark each fact as new or not.[^campusx-2026-longterm] (50:53)

```mermaid
flowchart LR
    S([START]) --> R["remember<br/>anything new worth saving?"] --> C["chat<br/>answers with all memories"] --> E([END])
    R <--> D[(store)]
    D --> C
```

The code is adapted from the notebook, with `limit=1000` added:[^campusx-2026-memory] (notebook 7)

```python
import uuid
from langchain_core.messages import HumanMessage, SystemMessage
from langchain_core.runnables import RunnableConfig
from langchain_openai import ChatOpenAI
from langgraph.graph import END, START, MessagesState, StateGraph
from langgraph.store.base import BaseStore
from langgraph.store.memory import InMemoryStore
from pydantic import BaseModel, Field

chat_llm = ChatOpenAI(model="gpt-4o-mini")

class MemoryItem(BaseModel):
    text: str = Field(description="One fact about the user, as a short sentence")
    is_new: bool = Field(description="False if we already know this")

class MemoryDecision(BaseModel):
    memories: list[MemoryItem] = Field(default_factory=list)       # an empty list = nothing to save

extract_llm = ChatOpenAI(model="gpt-4o-mini", temperature=0).with_structured_output(MemoryDecision)

def known_facts(config, store):
    space = ("user", config["configurable"]["user_id"], "details")
    return space, "\n".join(m.value["data"] for m in store.search(space, limit=1000)) or "(empty)"

def remember(state: MessagesState, config: RunnableConfig, *, store: BaseStore):
    space, known = known_facts(config, store)
    decision = extract_llm.invoke([
        SystemMessage(f"Already known about the user:\n{known}\n\n"
                      "Extract facts worth keeping long-term: identity, stable preferences, "
                      "ongoing projects. Only what the user said, no guesses. "
                      "Set is_new=false if the meaning is already known."),
        state["messages"][-1],                                     # only the newest message
    ])
    for item in decision.memories:
        if item.is_new:
            store.put(space, str(uuid.uuid4()), {"data": item.text})
    return {}                                                      # the chat itself doesn't change

def chat(state: MessagesState, config: RunnableConfig, *, store: BaseStore):
    _, known = known_facts(config, store)
    system = SystemMessage(f"Personalize your answer, but only with these facts:\n{known}")
    return {"messages": [chat_llm.invoke([system] + state["messages"])]}

graph = StateGraph(MessagesState)
graph.add_node("remember", remember)
graph.add_node("chat", chat)
graph.add_edge(START, "remember")
graph.add_edge("remember", "chat")
graph.add_edge("chat", END)
bot = graph.compile(store=InMemoryStore())

lance = {"configurable": {"user_id": "lance"}}
bot.invoke({"messages": [HumanMessage("Hi, I'm Lance")]}, lance)
print(bot.invoke({"messages": [HumanMessage("What's my name?")]}, lance)["messages"][-1].content)
```

**What's worth saving?** CampusX's prompts give good rules:[^campusx-2026-longterm] (43:40–51:21) [^campusx-2026-memory] (notebook 7)

- **Stable facts only:** "is learning Python", not "is tired today".
- **One fact per memory.** Small facts are easier to find and to replace.
- **No guessing.** Save what the user said, not what you conclude.

**The limit of this design:** it only adds. "I moved to Paris" is saved next to "lives in Rome", and now both are there. Sections 3 and 4 solve that.

### 3. The shape: profile or collection

| | **Profile** | **Collection** |
|---|---|---|
| What it is | **One** document with fixed fields, updated again and again | **Many** small documents |
| Everyday picture | A contact card | A pile of sticky notes |
| Good for | Name, city, job | To-dos, or anything open-ended |
| Hard part | Updating one field without losing the others | Deciding whether to update an old item or add a new one |
| Reading it | Load the one document | Search, because there may be too many |

Source: [^langchain-2026-academy] (module-5)

### 4. Updating without losing things

The obvious way to update a profile is to give the LLM the old one and ask for a complete new one. That has three problems:[^langchain-2026-academy] (module-5)

- **Waste:** it rewrites every field to change one.
- **Lost information:** it may drop a field by accident.
- **Errors:** long, nested schemas often come back invalid.

**Analogy:** To correct one phone number, you don't copy out the whole address book. You cross out one line.

**Trustcall** is an open-source Python library that crosses out one line. The LLM writes only the **change**, in a format called **JSON Patch**:[^langchain-2026-academy] (module-5)

```json
{"op": "replace", "path": "/content", "value": "Likes riding e-bikes"}
```

You describe the document with Pydantic, and pass in what's already saved. The example is adapted from the academy's notebook:[^langchain-2026-academy] (module-5)

```python
from pydantic import BaseModel, Field
from langchain_core.messages import HumanMessage, SystemMessage, ToolMessage
from langchain_openai import ChatOpenAI
from trustcall import create_extractor                  # pip install trustcall

model = ChatOpenAI(model="gpt-4o-mini", temperature=0)

class Memory(BaseModel):
    """One fact about the user."""
    content: str = Field(description="For example: 'Likes riding bikes'")

extractor = create_extractor(
    model,
    tools=[Memory],
    tool_choice="Memory",
    enable_inserts=True,               # may add new documents, not only change old ones
)
result = extractor.invoke({
    "messages": [HumanMessage("Actually I ride an e-bike now. And I love bakeries.")],
    "existing": [("0", "Memory", {"content": "Likes riding bikes"})],     # (id, schema name, value)
})
for doc, info in zip(result["responses"], result["response_metadata"]):
    print(info.get("json_doc_id", "NEW"), doc.content)
# 0   Likes riding e-bikes
# NEW Loves bakeries
```

`json_doc_id` is how you tell the two cases apart. If it's there, overwrite that document. If it's missing, the document is new and needs its own ID.[^langchain-2026-academy] (module-5)

## How it works: the to-do assistant

The course calls this agent **task_mAIstro**. Its one tool only says *which* memory needs updating. A conditional edge then sends it to the right node.[^langchain-2026-academy] (module-5)

```mermaid
flowchart LR
    S([START]) --> A[assistant<br/>reads all three memories]
    A -.->|profile| P[update_profile]
    A -.->|todo| T[update_todos]
    A -.->|instructions| I[update_instructions]
    P & T & I --> A
    A -.->|nothing to save| E([END])
```

Adapted from: [^langchain-2026-academy] (module-5)

It's the tool loop from [12](12-langgraph-control-flow.md), with three custom nodes in place of one `ToolNode`.

## Build it

The code is a shorter version of the academy's `task_mAIstro`.[^langchain-2026-academy] (module-5)

### Step 1. Describe the memories and the tool

```python
import uuid
from typing import Literal, TypedDict
from langchain_core.runnables import RunnableConfig
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, MessagesState, START, StateGraph
from langgraph.store.base import BaseStore
from langgraph.store.memory import InMemoryStore

class Profile(BaseModel):
    """What we know about the user."""
    name: str | None = None
    city: str | None = None
    interests: list[str] = Field(default_factory=list)

class ToDo(BaseModel):
    """One task the user wants to do."""
    task: str
    deadline: str | None = None
    solutions: list[str] = Field(default_factory=list, description="Concrete ideas, e.g. shops to call")
    status: Literal["not started", "in progress", "done"] = "not started"

class UpdateMemory(TypedDict):
    """Choose which kind of memory to update."""
    update_type: Literal["profile", "todo", "instructions"]
```

### Step 2. The assistant: read everything, then answer or save

```python
SYSTEM = """You are a helpful to-do assistant with long-term memory.

<profile>{profile}</profile>
<todos>{todos}</todos>
<instructions>{instructions}</instructions>

If the user shares personal facts, call UpdateMemory with "profile".
If they mention a task, call it with "todo".
If they say how to handle their to-do list, call it with "instructions".
Tell the user when you change the to-do list. Don't mention profile updates.
Then answer naturally."""

assistant_llm = model.bind_tools([UpdateMemory], parallel_tool_calls=False)     # one at a time

def load(store, kind, config):
    """All saved documents of one kind, for this user only."""
    return store.search((kind, config["configurable"]["user_id"]), limit=1000)

def assistant(state: MessagesState, config: RunnableConfig, *, store: BaseStore):
    memories = {kind: "\n".join(str(d.value) for d in load(store, kind, config)) or "(empty)"
                for kind in ("profile", "todos", "instructions")}
    return {"messages": [assistant_llm.invoke([SystemMessage(SYSTEM.format(**memories))]
                                              + state["messages"])]}

def route(state: MessagesState) -> Literal["update_profile", "update_todos",
                                           "update_instructions", "__end__"]:
    calls = state["messages"][-1].tool_calls
    if not calls:
        return END
    return {"profile": "update_profile", "todo": "update_todos",
            "instructions": "update_instructions"}[calls[0]["args"]["update_type"]]
```

### Step 3. The three update nodes

```python
def tool_reply(state, text):
    """Every tool request needs an answer, or the next LLM call fails."""
    return {"messages": [ToolMessage(text, tool_call_id=state["messages"][-1].tool_calls[0]["id"])]}

def extract_and_save(kind, schema, many, state, config, store):
    saved = load(store, kind, config)
    extractor = create_extractor(model, tools=[schema], tool_choice=schema.__name__,
                                 enable_inserts=many)
    result = extractor.invoke({
        "messages": [SystemMessage("Update the saved documents from this conversation.")]
                    + state["messages"][:-1],           # skip the tool request: it has no answer yet
        "existing": [(d.key, schema.__name__, d.value) for d in saved] or None,
    })
    namespace = (kind, config["configurable"]["user_id"])
    for doc, info in zip(result["responses"], result["response_metadata"]):
        new_id = str(uuid.uuid4()) if many else "profile"         # a profile has one fixed key
        store.put(namespace, info.get("json_doc_id", new_id), doc.model_dump(mode="json"))
    return ", ".join(str(doc) for doc in result["responses"])

def update_profile(state: MessagesState, config: RunnableConfig, *, store: BaseStore):
    extract_and_save("profile", Profile, False, state, config, store)
    return tool_reply(state, "Profile updated.")

def update_todos(state: MessagesState, config: RunnableConfig, *, store: BaseStore):
    changes = extract_and_save("todos", ToDo, True, state, config, store)
    return tool_reply(state, f"To-do list updated: {changes}")    # so the LLM can tell the user

def update_instructions(state: MessagesState, config: RunnableConfig, *, store: BaseStore):
    old = "\n".join(d.value["text"] for d in load(store, "instructions", config))
    reply = model.invoke([SystemMessage(f"Current instructions: {old or '(none)'}\n"
                                        "Rewrite them using the user's feedback below.")]
                         + state["messages"][:-1])
    store.put(("instructions", config["configurable"]["user_id"]), "main", {"text": reply.content})
    return tool_reply(state, "Instructions updated.")
```

### Step 4. Connect it and try it

```python
graph = StateGraph(MessagesState)
graph.add_node("assistant", assistant)
graph.add_edge(START, "assistant")
graph.add_conditional_edges("assistant", route)
for node in (update_profile, update_todos, update_instructions):
    graph.add_node(node)                                 # the function's name becomes the node's name
    graph.add_edge(node.__name__, "assistant")

store = InMemoryStore()
todo_agent = graph.compile(checkpointer=InMemorySaver(), store=store)

monday = {"configurable": {"thread_id": "1", "user_id": "lance"}}
friday = {"configurable": {"thread_id": "2", "user_id": "lance"}}      # new chat, same person
for text in ["My name is Lance", "Remind me to book swim lessons",
             "From now on, include local shops in my to-dos"]:
    todo_agent.invoke({"messages": [HumanMessage(text)]}, monday)

answer = todo_agent.invoke({"messages": [HumanMessage("What's on my list?")]}, friday)
print(answer["messages"][-1].content)                    # it knows about the swim lessons
```

Four choices worth copying:

1. **The tool is tiny.** The assistant picks only the *kind* of memory. A separate, focused LLM call does the detailed extraction.
2. **`user_id` comes from the config**, never from the LLM ([13](13-langgraph-persistence-and-human-approval.md)).
3. **The tool message lists what changed**, so the assistant can tell you truthfully.
4. **The last message is left out** when extracting. It's a tool request with no answer yet, which many chat APIs reject.

> **Note:** The academy's code has a trap. It calls `store.search(namespace)` without a limit.[^langchain-2026-academy] (module-5) Our test, LangGraph 1.3.3: that returns **at most 10** items. From the 11th to-do on, some go missing with no error. That's why `load` sets `limit=1000`. With very many items, use semantic search ([13](13-langgraph-persistence-and-human-approval.md), section 5).

### Step 5. One graph, several assistants

Now you want one to-do list for work and one for home, each with its own tone. You don't need a second graph, only a second **configuration**: a set of values you pass in with `config`.

| | Personal assistant | Work assistant |
|---|---|---|
| `todo_category` | `personal` | `work` |
| `role` (goes into the system prompt) | Friendly and organized | Focused, always asks for a deadline |
| Namespace of its to-dos | `("todo", "personal", user_id)` | `("todo", "work", user_id)` |

Source: [^langchain-2026-academy] (module-6)

Because the category is part of the namespace, the lists never mix.

On LangGraph's server, a saved and versioned configuration of a graph is called an **assistant**.[^langchain-2026-academy] (module-6) **Analogy:** one coffee machine with two saved buttons, "espresso" and "latte".

### Step 6. Running it as a service

To let other programs use your agent, you put it behind a server. LangGraph's **Agent Server** keeps threads, runs and the store in a **Postgres** database, and uses **Redis** (a fast in-memory data store) to pass messages between its parts. A long job can run in the **background** while the caller checks back later.[^langchain-2026-academy] (module-6)

A live chat brings one new problem: **double-texting**. The user sends a second message before the first is answered. You choose what happens:

| Strategy | What happens | Everyday picture |
|---|---|---|
| **Reject** | The new message gets an error | "Please wait, I'm busy" |
| **Enqueue** | It waits its turn | A line at a counter |
| **Interrupt** | The first run stops. Its finished work is kept, and the new message continues from there. | "Hold on, one more thing..." |
| **Rollback** | The first run stops and is **deleted**, as if it never happened | "Forget what I said" |

Source: [^langchain-2026-academy] (module-6)

Rollback deletes the *record*. If the first run already sent an email, it stays sent.

## When to use it

| Choice | Use it when | Tradeoff |
|---|---|---|
| Save after every message | You can't afford to miss a fact | An extra LLM call each time |
| Let the agent decide | Most messages hold nothing worth saving | It can overlook something |
| Profile | The facts fit a few fixed fields | Updates can lose fields |
| Collection | The list is open-ended | You must search it, and it can collect near-duplicates |

Avoid long-term memory when each task stands alone. It adds LLM calls, storage and private data you have to protect.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Facts, tasks and instructions get mixed up | They sit in one big pile | Give each kind its own namespace |
| A profile field disappears | The whole profile is regenerated every time | Patch it instead |
| The next LLM call fails after a save | The tool request got no answer | Return a matching tool message |
| Some to-dos never show up | The default search limit returns only 10 items | Set `limit`, or use semantic search |
| Prompts grow long and noisy | Everything is saved | Save only stable facts, one per memory |
| The same fact is stored twice | The LLM can't see what's already saved | Show it the saved facts, and mark new ones |
| An email's text becomes a permanent command | Anyone can write instructions, and they go straight into the system prompt | Ask for approval before you change them ([21](21-guardrails-and-human-oversight.md)) |

## Playbook checklist

- [ ] Keep **facts** (semantic) and **ways of working** (procedural) apart.
- [ ] Choose a **profile** or a **collection** for each kind.
- [ ] Decide **when** to save: a fixed step every time, or a tool the agent calls.
- [ ] Show the LLM what's **already saved**.
- [ ] **Patch** documents instead of rewriting them.
- [ ] Use one small tool to choose the memory, then a **specialist node** for each kind.
- [ ] Take `user_id` from the config, never from the LLM.
- [ ] Decide what **double-texting** should do before real users arrive.

## Practice

1. Add `time_to_complete` (in minutes) to `ToDo`, then ask: "I have 30 minutes, what can I do?"
2. Build step 5: read `todo_category` from the config and add it to the to-do namespace.
3. Ask for approval before instructions are changed ([13](13-langgraph-persistence-and-human-approval.md), section 2). Why are they riskier than a to-do?

## Sources

> **Note:** The academy's notebooks were read; its videos were not watched. The code was run on LangGraph 1.3.3 and Trustcall 0.0.39 with a scripted stand-in for the LLM, so real answers will differ. The server features were not run. The "good/bad" comparison in section 2 and the warnings about instructions are partly our own.

[^campusx-2026-longterm]: CampusX. "[Long Term Memory in LangGraph](https://youtu.be/KrXBcokM3Tc)." CampusX, 2026-01-07. Video.
[^campusx-2026-memory]: CampusX. "[memory-in-llms](https://github.com/campusx-official/memory-in-llms)." Commit d280e22, 2026-01-07.
[^langchain-2026-academy]: LangChain. "[langchain-academy](https://github.com/langchain-ai/langchain-academy)." Commit c91e13b, 2026-11-24.
