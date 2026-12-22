# LangGraph State in Depth: Schemas, Messages, Subgraphs and Map-Reduce

> **In one line:** The state is everything your graph knows. Decide what goes in it, who may see it, how updates combine, and what to throw away when a chat gets long.
>
> **Level:** Intermediate · **Read first:** [12](12-langgraph-control-flow.md), [13](13-langgraph-persistence-and-human-approval.md) (section 1)

## The problem

In [12](12-langgraph-control-flow.md) the state was one `TypedDict` that every node could read and write. That's enough for small graphs. Bigger ones run into new questions:

| Problem | Tool for it | Section |
|---|---|---|
| A wrong value slips into the state | A schema that checks values | 1 |
| Internal notes leak into the final answer | Private, input and output schemas | 2 |
| Two nodes write the same key and the default rule doesn't fit | Custom reducer | 3 |
| A long chat gets slow and expensive | Delete, filter, trim or summarize messages | 4 and 5 |
| One part of the graph needs its own state | Subgraph | 6 |
| You don't know how many parallel tasks there will be | `Send` (map-reduce) | 7 |

## Core concepts

### 1. Three ways to define the state

A **schema** describes which keys the state has and what type each one is. LangGraph calls each key a **channel**.[^langchain-2026-academy] (module-2)

**Analogy:** A paper form. A `TypedDict` prints "Age (number)" next to the box, but nobody stops you writing "blue". Pydantic is the clerk who reads the form and hands it back if it's wrong.

| | `TypedDict` | `dataclass` | Pydantic `BaseModel` |
|---|---|---|---|
| Read a value in a node | `state["mood"]` | `state.mood` | `state.mood` |
| A node returns | A dictionary | A dictionary | A dictionary |
| Default values | No | Yes | Yes |
| Checks values while running | **No** | **No** | **Yes** |

Source: [^langchain-2026-academy] (module-2)

`Literal["happy", "sad"]` means "only these two values are allowed". Only Pydantic enforces it when the program runs:

```python
from typing import Literal, TypedDict
from pydantic import BaseModel, ValidationError
from langgraph.graph import END, START, StateGraph

class HintState(TypedDict):
    mood: Literal["happy", "sad"]

class CheckedState(BaseModel):
    mood: Literal["happy", "sad"]

def build(schema):
    graph = StateGraph(schema)
    graph.add_node("look", lambda state: {})         # changes nothing
    graph.add_edge(START, "look")
    graph.add_edge("look", END)
    return graph.compile()

print(build(HintState).invoke({"mood": "mad"}))      # {'mood': 'mad'}: accepted!
try:
    build(CheckedState).invoke({"mood": "mad"})
except ValidationError:
    print("Pydantic refused 'mad'")
```

> **Note:** Our test, LangGraph 1.3.3: the check happens when a node **receives** the state. If the *last* node returns a bad value, no later node receives it, so it ends up in your result unchecked.

### 2. Who can see what: private, input and output schemas

By default every node sees every key, and the caller gets all of them back. You can change both.[^langchain-2026-academy] (module-2)

**Analogy:** A restaurant. The customer sees the menu (input) and the plate (output). The cooks also pass each other notes such as "extra salt needed" (private). Those notes never reach the table.

```python
class InputState(TypedDict):
    question: str

class OutputState(TypedDict):
    answer: str

class OverallState(TypedDict):           # all the keys the kitchen works with
    question: str
    answer: str
    notes: str

class PrivateState(TypedDict):           # passed between two nodes only
    draft: str

def think(state: InputState) -> PrivateState:
    return {"draft": f"thoughts about: {state['question']}"}

def write(state: PrivateState) -> OverallState:
    return {"notes": state["draft"], "answer": "Bye, Lance"}

graph = StateGraph(OverallState, input_schema=InputState, output_schema=OutputState)
graph.add_node("think", think)
graph.add_node("write", write)
graph.add_edge(START, "think")
graph.add_edge("think", "write")
graph.add_edge("write", END)
app = graph.compile()

print(app.invoke({"question": "Say bye", "notes": "sneaky"}))      # {'answer': 'Bye, Lance'}
```

- `input_schema` filters what comes **in**: the extra `notes` key is dropped.
- `output_schema` filters what goes **out**: no `question`, no `notes`.
- A node's type hint decides what that node **receives**. `write` gets only `draft`.[^langchain-2026-academy] (module-2)

> **Note:** "Private" doesn't mean secret. Our test, LangGraph 1.3.3: `draft` and `notes` are still saved in the checkpoints and show up when you stream updates. Never put passwords there.

### 3. Your own reducers

A **reducer** decides how a new value combines with the old one ([12](12-langgraph-control-flow.md), section 4). `operator.add` covers joining lists. When it doesn't fit, write your own function. It takes the old value and the new value, and returns the combined one.

Two reasons you might need one:[^langchain-2026-academy] (module-2)

- **Missing values.** `operator.add` crashes if someone passes `None`.
- **Order.** When nodes run in parallel, LangGraph decides the order of their updates. If you need a particular order, sort.

```python
from typing import Annotated

def merge_sorted(old: list | None, new: list | None) -> list:
    """Join two lists, treat None as empty, and keep the result sorted."""
    return sorted((old or []) + (new or []))

class ScoreState(TypedDict):
    scores: Annotated[list[int], merge_sorted]

graph = StateGraph(ScoreState)
graph.add_node("judge_a", lambda s: {"scores": [9]})
graph.add_node("judge_b", lambda s: {"scores": [4]})
for judge in ("judge_a", "judge_b"):
    graph.add_edge(START, judge)
    graph.add_edge(judge, END)

print(graph.compile().invoke({"scores": None}))      # {'scores': [4, 9]}
```

Another way to control the order: let the parallel nodes write to a temporary key, then add one node after them that sorts the results, writes the final key and empties the temporary one.[^langchain-2026-academy] (module-4)

### 4. Editing the message list

Chat history uses the `add_messages` reducer. It does more than append: it looks at each message's **ID**.

| You return | What happens |
|---|---|
| A message with a **new** ID, or no ID | It's added at the end |
| A message with an **existing** ID | It **replaces** the old one |
| `RemoveMessage(id=...)` | The message with that ID is **deleted** |

Source: [^langchain-2026-academy] (module-2)

```python
from langchain_core.messages import AIMessage, HumanMessage, RemoveMessage
from langgraph.graph.message import add_messages

chat = [HumanMessage("Hi", id="1"), AIMessage("Hello!", id="2"), HumanMessage("I like wales", id="3")]

fixed = add_messages(chat, [HumanMessage("I like whales", id="3")])          # fix a typo
print(fixed[-1].content, len(fixed))                                         # I like whales 3

short = add_messages(fixed, [RemoveMessage(id=m.id) for m in fixed[:-1]])    # keep only the last
print(len(short))                                                            # 1
```

You can extend the ready-made `MessagesState` with your own keys: `class State(MessagesState): summary: str`.

### 5. When a chat gets long

Every LLM call sends the whole history again. Longer chats cost more, take longer, and can distract the model. There are four ways to deal with it:[^campusx-2026-shortterm] (19:30)

| Method | What the LLM sees | What the state keeps | Good when |
|---|---|---|---|
| **Delete** (`RemoveMessage`) | What's left | What's left | You really don't need the old messages |
| **Filter**, for example `messages[-1:]` | The part you pick | Everything | You still want the full log |
| **Trim** (`trim_messages`, see [12](12-langgraph-control-flow.md)) | The last N tokens | Everything | You have a fixed token budget |
| **Summarize** | A summary + the latest messages | The same | Old details still matter |

Source: [^langchain-2026-academy] (module-2) [^campusx-2026-shortterm] (21:38; 32:03; 35:24)

If the history outgrows the model's context window ([00](00-how-llms-work.md)), the call **fails**. So a bot that runs for weeks needs one of these methods.

**Analogy:** Notes from a long meeting. Delete = throw pages away. Filter and trim = read only the last page. Summarize = write half a page on what was decided, then keep going.

The first three simply lose old information. A summary keeps the main points. Example 1 below builds one.[^langchain-2026-academy] (module-2)

**What trimming feels like.** The CampusX notebook limits the LLM to 150 tokens and asks four questions:[^campusx-2026-shortterm] (21:38–24:36) [^campusx-2026-memory]

| Turn | User says | What the LLM received |
|---|---|---|
| 1 | "Hi, my name is Nitish." | 10 tokens: everything |
| 2 | "I am learning LangGraph." | 40 tokens: everything |
| 3 | "Can you explain short term memory?" | 108 tokens: everything. The answer is long. |
| 4 | "What is my name?" | **8 tokens: only this question** |

Source: [^campusx-2026-memory]

The bot answers: *"I'm sorry, I don't know your name."* The long answer from turn 3 used up the budget, so everything before turn 4 was cut. Yet `get_state` still shows the whole chat. **The name is stored, but the LLM never saw it.**[^campusx-2026-shortterm] (26:39) When a bot "forgets", check what was *sent*, not only what was *saved*.

> **Note:** Our test, langchain-core 1.9.5: if one message is longer than the whole budget, `trim_messages` returns an **empty list**, so the LLM gets no question at all. Leave plenty of room for the longest message you expect.

**Deleting in its own node.** Put a cleanup node after the chat node. This one deletes the oldest six once there are more than ten messages:[^campusx-2026-shortterm] (35:24) [^campusx-2026-memory]

```python
from langchain_core.messages import RemoveMessage
from langgraph.graph import MessagesState

def cleanup(state: MessagesState):
    messages = state["messages"]
    if len(messages) > 10:
        return {"messages": [RemoveMessage(id=m.id) for m in messages[:6]]}
    return {}                                   # nothing to change

# graph.add_edge("chat", "cleanup"); graph.add_edge("cleanup", END)
```

Deleting some at once, instead of one per turn, means the cleanup has work to do only every few turns. On its own, deletion loses information. **Together with a summary** it's safe: first summarize, then delete what was summarized.[^campusx-2026-shortterm] (40:12)

### 6. Subgraph state: what crosses the border

A **subgraph** is a graph used as a node inside another graph ([11](11-langchain-vs-langgraph.md) explains why you'd want one). Each has its own state. They communicate through **keys with the same name**: the parent's value goes in, and the subgraph's result comes out.[^langchain-2026-academy] (module-4)

**Analogy:** You hire a contractor. You share one folder of documents. What they write in their own notebook stays with them.

Here two subgraphs read the same `logs` at the same time. One looks for failures, the other counts questions.[^langchain-2026-academy] (module-4)

```python
class Parent(TypedDict):
    logs: list[str]
    failures: str
    report: str

class FailureState(TypedDict):
    logs: list[str]                  # shared with the parent
    bad: list[str]                   # the subgraph's own notebook
    failures: str                    # shared with the parent

class FailureOutput(TypedDict):      # the only thing it hands back
    failures: str

sub1 = StateGraph(FailureState, output_schema=FailureOutput)
sub1.add_node("find", lambda s: {"bad": [x for x in s["logs"] if "error" in x]})
sub1.add_node("describe", lambda s: {"failures": f"{len(s['bad'])} failed"})
sub1.add_edge(START, "find")
sub1.add_edge("find", "describe")

class ReportState(TypedDict):
    logs: list[str]
    report: str

class ReportOutput(TypedDict):
    report: str

sub2 = StateGraph(ReportState, output_schema=ReportOutput)
sub2.add_node("count", lambda s: {"report": f"{len(s['logs'])} questions"})
sub2.add_edge(START, "count")

parent = StateGraph(Parent)
parent.add_node("failure_check", sub1.compile())      # a compiled graph is a node
parent.add_node("reporter", sub2.compile())
parent.add_edge(START, "failure_check")
parent.add_edge(START, "reporter")

result = parent.compile().invoke({"logs": ["ok: hi", "error: timeout", "ok: bye"]})
print(result["failures"], "|", result["report"])      # 1 failed | 3 questions
```

**Why the `output_schema`?** Without it, each subgraph hands back *all* its keys, including `logs`, which it never changed. Two parallel nodes then write `logs` in the same step, and you get an `InvalidUpdateError`. Returning only what's new fixes it.[^langchain-2026-academy] (module-4)

### 7. Map-reduce with `Send`: tasks you can't count in advance

The parallel graphs in [12](12-langgraph-control-flow.md) had a fixed number of branches, drawn by you. Sometimes the LLM decides how many there are. This is the **orchestrator-workers** pattern from [08](08-workflow-patterns.md), also called **map-reduce**:[^langchain-2026-academy] (module-4)

- **Map:** split a job into small tasks and do them in parallel.
- **Reduce:** combine the results into one.

**Analogy:** A teacher gets a stack of exams. They hand one to each helper, however many there are today (map), then collect the marks into one list (reduce).

`Send("node", {...})` means: "run this node once, with exactly this input". A conditional edge can return a **list** of them.[^langchain-2026-academy] (module-4)

```mermaid
flowchart LR
    S([START]) --> T[pick_subjects]
    T -.->|"Send: lions"| J1[write_joke]
    T -.->|"Send: apes"| J2[write_joke]
    T -.->|"Send: ..."| J3[write_joke]
    J1 & J2 & J3 --> B[pick_best] --> E([END])
```

Adapted from: [^langchain-2026-academy] (module-4)

```python
import operator
from langchain_openai import ChatOpenAI
from langgraph.types import Send

model = ChatOpenAI(model="gpt-4o-mini")

class Subjects(BaseModel):
    subjects: list[str]

class Best(BaseModel):
    index: int                                        # position of the best joke, from 0

class JokesState(TypedDict):
    topic: str
    subjects: list[str]
    jokes: Annotated[list[str], operator.add]         # many writers, so it needs a reducer
    best: str

class OneJoke(TypedDict):                             # what ONE worker receives
    subject: str

def pick_subjects(state: JokesState):
    answer = model.with_structured_output(Subjects).invoke(
        f"List 2 to 5 sub-topics of: {state['topic']}")
    return {"subjects": answer.subjects}

def hand_out(state: JokesState):
    return [Send("write_joke", {"subject": s}) for s in state["subjects"]]      # map

def write_joke(state: OneJoke):
    return {"jokes": [model.invoke(f"Write one short joke about {state['subject']}").content]}

def pick_best(state: JokesState):                                               # reduce
    listed = "\n".join(f"{i}: {joke}" for i, joke in enumerate(state["jokes"]))
    answer = model.with_structured_output(Best).invoke(f"Which joke is best?\n{listed}")
    if not 0 <= answer.index < len(state["jokes"]):
        return {"best": state["jokes"][0]}            # the LLM picked a joke that doesn't exist
    return {"best": state["jokes"][answer.index]}

graph = StateGraph(JokesState)
graph.add_node("pick_subjects", pick_subjects)
graph.add_node("write_joke", write_joke)
graph.add_node("pick_best", pick_best)
graph.add_edge(START, "pick_subjects")
graph.add_conditional_edges("pick_subjects", hand_out, ["write_joke"])
graph.add_edge("write_joke", "pick_best")             # waits for ALL the jokes
graph.add_edge("pick_best", END)

result = graph.compile().invoke({"topic": "animals"})
print(len(result["jokes"]), "jokes. Best:", result["best"])
```

The worker's input (`OneJoke`) doesn't have to match the graph's state. You send it only what it needs.

## Build it

### Example 1. A chatbot that summarizes its own history

After more than six messages, this bot writes a summary, then deletes all but the last two messages.[^langchain-2026-academy] (module-2) [^campusx-2026-shortterm] (40:12)

```mermaid
flowchart LR
    S([START]) --> C[chat]
    C -.->|6 messages or fewer| E([END])
    C -.->|more than 6| Z[summarize] --> E
```

```python
from langchain_core.messages import SystemMessage
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import MessagesState

class SummaryState(MessagesState):
    summary: str

def chat(state: SummaryState):
    messages = state["messages"]
    if summary := state.get("summary"):
        messages = [SystemMessage(f"Summary of the earlier conversation: {summary}")] + messages
    return {"messages": [model.invoke(messages)]}

def summarize(state: SummaryState):
    if old := state.get("summary"):
        request = f"Summary so far: {old}\n\nExtend it with the new messages above."
    else:
        request = "Write a short summary of the conversation above."
    reply = model.invoke(state["messages"] + [HumanMessage(request)])
    return {
        "summary": reply.content,
        "messages": [RemoveMessage(id=m.id) for m in state["messages"][:-2]],
    }

def is_long(state: SummaryState) -> Literal["summarize", "__end__"]:
    return "summarize" if len(state["messages"]) > 6 else END      # END is the text "__end__"

graph = StateGraph(SummaryState)
graph.add_node("chat", chat)
graph.add_node("summarize", summarize)
graph.add_edge(START, "chat")
graph.add_conditional_edges("chat", is_long)
graph.add_edge("summarize", END)
bot = graph.compile(checkpointer=InMemorySaver())

config = {"configurable": {"thread_id": "long-chat"}}
for text in ["Hi, I'm Lance", "I like the 49ers", "Who is Nick Bosa?", "Is he well paid?"]:
    bot.invoke({"messages": [HumanMessage(text)]}, config)

saved = bot.get_state(config).values
print(len(saved["messages"]), "messages left, summary:", saved["summary"][:60])
```

Three details to notice:

1. The summary **grows**: each time, the LLM gets the old summary and extends it.
2. The summary request itself is never saved to the state.
3. To survive a restart, swap `InMemorySaver` for a database checkpointer ([13](13-langgraph-persistence-and-human-approval.md), section 1).

> **Note:** Don't reset the summary by accident. The CampusX notebook calls `invoke({"messages": [...], "summary": ""}, config)` on every turn, because its nodes read `state["summary"]` and the key must exist.[^campusx-2026-memory] But `summary` has no reducer, so the empty text **replaces** the saved summary. Our test, LangGraph 1.3.3: the chat node never sees a summary at all, and the deleted messages are simply lost. Send only the new message, and read the key with `state.get("summary")`, as above.

> **Note:** If your bot uses **tools**, "keep the last two" can cut between a tool request and its result, which many chat APIs reject. Cut just before a human message instead.

### Example 2. How it all fits: a research assistant

The LangChain Academy course ends this part with a project that uses almost everything above:[^langchain-2026-academy] (module-4)

```mermaid
flowchart TD
    T([Topic]) --> A[create_analysts]
    A --> H{{human_feedback}}
    H -.->|"feedback: try again"| A
    H -.->|"approved: one Send per analyst"| I["interview (subgraph)"]
    I --> W[write_report]
    I --> N[write_introduction]
    I --> C[write_conclusion]
    W & N & C --> F[finalize_report] --> E([END])
```

Adapted from: [^langchain-2026-academy] (module-4)

1. The LLM invents several **analysts**, each with a role and a point of view (structured output).
2. A **human** checks the team and can ask for changes ([13](13-langgraph-persistence-and-human-approval.md), section 2).
3. Each analyst **interviews** an "expert" that answers from web and Wikipedia searches. Every interview is a **subgraph** with its own messages, started with **`Send`**, so they all run at once.
4. Each interview returns one section. A **reducer** collects them.
5. Report, introduction and conclusion are written in parallel, then joined.[^langchain-2026-academy] (module-4)

It's the same idea as STORM in [24](24-agent-case-studies-and-challenges.md): several points of view give a richer report than one question.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| A wrong type or value reaches your nodes | Python ignores type hints at run time | Use a Pydantic state where it matters |
| The bot "forgot" something that is in the state | Filtering or trimming hid it from the LLM[^campusx-2026-shortterm] (26:39) | Check what was *sent*. Summarize, or raise the limit. |
| A saved value disappears | You passed an empty value for it in `invoke`, which overwrites it | Send only the keys you want to change |
| `InvalidUpdateError` from parallel subgraphs | Each one returns keys it never changed | Give each subgraph an `output_schema` |
| `InvalidUpdateError` in map-reduce | Every `Send` writes the same key in the same step | Add a reducer to that key |
| A node runs twice, or too early | Two separate edges lead in from uneven branches | Pass the last nodes as a list ([12](12-langgraph-control-flow.md), Example 2) |
| `IndexError` after an LLM picks an item | The LLM chose an index out of range | Check the range before you use it |
| Secrets show up in checkpoints or streams | A "private" key is still saved | Keep secrets out of the state |

## Playbook checklist

- [ ] Start with a `TypedDict`. Switch to **Pydantic** where bad values would hurt.
- [ ] Set **input and output schemas**, so internal notes stay inside.
- [ ] Give every key that parallel nodes write a **reducer**.
- [ ] Decide on day one how long chats shrink: delete, filter, trim or **summarize**.
- [ ] Summarize first, then delete what was summarized.
- [ ] Share only the needed keys with a **subgraph**, and return only what's new.
- [ ] Use **`Send`** when the number of tasks is decided at run time, and check every index an LLM returns.

## Practice

1. In section 3, change the reducer so it also removes duplicates.
2. In section 7, add `min_length=2, max_length=5` to `subjects` with Pydantic's `Field`. What happens when the LLM returns one subject?
3. In Example 1, change "more than 6 messages" to a limit in tokens.

## Sources

> **Note:** The academy's notebooks were read; its videos were not watched. The examples are shortened and were run on LangGraph 1.3.3 with a stand-in for the LLM. The index check in section 7 and the warning about tools in Example 1 are our additions. The research assistant was not run.

[^campusx-2026-memory]: CampusX. "[memory-in-llms](https://github.com/campusx-official/memory-in-llms)." Commit d280e22, 2026-01-07.
[^campusx-2026-shortterm]: CampusX. "[How To Implement Short Term Memory Using LangGraph](https://youtu.be/FSBkTI1QuvY)." CampusX, 2026-01-03. Video.
[^langchain-2026-academy]: LangChain. "[langchain-academy](https://github.com/langchain-ai/langchain-academy)." Commit c91e13b, 2026-11-24.
