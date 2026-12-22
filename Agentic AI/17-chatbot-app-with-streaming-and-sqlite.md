# Project: A Chat App With Streaming and Saved Conversations

> **In one line:** Put a web page in front of a LangGraph chatbot, show the answer while it's being written, and keep every conversation in a small database so nothing is lost on a restart.
>
> **Level:** Intermediate · **Read first:** [13](13-langgraph-persistence-and-human-approval.md), sections 1 (checkpointer and threads) and 7 (streaming)

## The problem

The bots so far ran in a script. A real chat app needs three more things:

| Without it | What you add | Step |
|---|---|---|
| The user stares at an empty screen until the whole answer is ready | **Streaming** | 2 |
| There's only one endless conversation | A list of **threads** and a "New chat" button | 3 |
| Every restart deletes all chats | A **database** checkpointer (SQLite) | 1 and 4 |

## Core concepts

### 1. Streaming: the same wait, but it feels shorter

`stream` passes on each piece of the answer as soon as it exists, so the user starts reading early. [13](13-langgraph-persistence-and-human-approval.md), section 7, explains streaming and its modes. This app uses `stream_mode="messages"`.

### 2. Streamlit runs your script again and again

**Streamlit** is a Python library that turns a script into a web page. It has one unusual rule: after **every** click or message, it runs the **whole script again from the top**. Ordinary variables start from zero each time.

**Analogy:** An actor who replays the entire scene whenever someone in the audience coughs. Anything they must remember has to be written on a card beside the stage.

That card is **`st.session_state`**, a dictionary that survives the reruns.

### 3. Who remembers what

| | `st.session_state` | Checkpointer |
|---|---|---|
| Belongs to | The web page | The graph |
| Remembers | Which conversation is open | All messages of every conversation |
| Lost when | The user reloads the page | Never, if it's a database. On restart, if it's `InMemorySaver`. |

Keep the messages in **one** place. Here that's the checkpointer. The page stores only the ID of the open conversation.

## How it works

```mermaid
flowchart LR
    U([User]) --> P[app.py<br/>web page]
    P -->|"new message + thread_id"| G[backend.py<br/>LangGraph chatbot]
    G -->|"tokens, one by one"| P
    G <-->|"save / load checkpoints"| D[(chatbot.db<br/>SQLite)]
    P -.->|"which threads exist?"| D
```

The **backend** (the graph) knows nothing about the web page. The **frontend** (the page) knows only how to send a message and read the answer. So you can change one without touching the other.

## Build it

The app is a shorter version of CampusX's chatbot.[^campusx-2025-chatbot] It reads messages from the checkpointer instead of keeping a second copy in `st.session_state`.

```bash
pip install langgraph langgraph-checkpoint-sqlite langchain-openai streamlit
```

### Step 1. The backend

```python
# backend.py
import sqlite3
from langchain_openai import ChatOpenAI
from langgraph.checkpoint.sqlite import SqliteSaver
from langgraph.graph import END, START, MessagesState, StateGraph

llm = ChatOpenAI(model="gpt-4o-mini")

def chat_node(state: MessagesState):
    return {"messages": [llm.invoke(state["messages"])]}

connection = sqlite3.connect("chatbot.db", check_same_thread=False)
checkpointer = SqliteSaver(connection)

graph = StateGraph(MessagesState)
graph.add_node("chat_node", chat_node)
graph.add_edge(START, "chat_node")
graph.add_edge("chat_node", END)
chatbot = graph.compile(checkpointer=checkpointer)

def list_threads():
    """IDs of all saved conversations, the most recently used first."""
    found = {}
    for saved in checkpointer.list(None):                 # None = checkpoints of ALL threads
        found[saved.config["configurable"]["thread_id"]] = None
    return list(found)
```

- `check_same_thread=False` is needed because Streamlit works with several Python threads[^campusx-2025-sqlite] (7:37) ([13](13-langgraph-persistence-and-human-approval.md), section 1).
- One conversation has **many** checkpoints. The dictionary keeps each thread ID once, and in order. CampusX's code uses a `set`, which also removes repeats but **loses the order**.[^campusx-2025-chatbot]
- `chat_node` still calls plain `llm.invoke`. LangGraph can stream the tokens anyway.

### Step 2. A page that streams

The heart of the page is one call:

```python
for piece, info in chatbot.stream(inputs, config, stream_mode="messages"):
    ...          # piece = a bit of the message, info = details such as the node's name
```

This is how the course streams the reply, too.[^campusx-2025-streaming] (12:15–14:08)

`st.write_stream` takes a **generator** (a function that hands out values one at a time with `yield`), shows each piece with a typing effect, and returns the full text at the end.

### Step 3. Several conversations

```python
# app.py
import uuid
import streamlit as st
from langchain_core.messages import AIMessage, HumanMessage
from backend import chatbot, list_threads

def config_for(thread_id):
    return {"configurable": {"thread_id": thread_id}}

if "thread_id" not in st.session_state:                   # first visit
    st.session_state["thread_id"] = str(uuid.uuid4())     # a random, unique ID

# --- Sidebar: choose a conversation ---
st.sidebar.title("My conversations")
if st.sidebar.button("New chat"):
    st.session_state["thread_id"] = str(uuid.uuid4())     # new ID = empty conversation
for thread_id in list_threads():
    if st.sidebar.button(thread_id):
        st.session_state["thread_id"] = thread_id

config = config_for(st.session_state["thread_id"])

# --- Show the open conversation ---
def show(message):
    if isinstance(message, HumanMessage):
        st.chat_message("user").write(message.content)
    elif isinstance(message, AIMessage) and message.content:    # skips tool requests and tool results
        st.chat_message("assistant").write(message.content)

for message in chatbot.get_state(config).values.get("messages", []):    # [] for a new chat
    show(message)

# --- Answer a new message ---
def ai_text(question):
    inputs = {"messages": [HumanMessage(question)]}
    for piece, info in chatbot.stream(inputs, config, stream_mode="messages"):
        if isinstance(piece, AIMessage):
            yield piece.content

if question := st.chat_input("Type here"):
    show(HumanMessage(question))
    with st.chat_message("assistant"):
        st.write_stream(ai_text(question))
    st.rerun()                            # draw the page again, so a new chat shows up in the sidebar
```

Start it with `streamlit run app.py`.

**What happens when you click an old conversation?** The button puts its ID into `session_state`. `get_state` loads its messages from the database. The next message goes to the same thread, so the bot remembers what was said.

### Step 4. Check that it survives a restart

1. Tell the bot your name.
2. Stop the program with `Ctrl+C` and start it again.
3. The old conversation is still in the sidebar. Open it and ask: "What's my name?"

With `InMemorySaver`, step 3 would show an empty sidebar.[^campusx-2025-sqlite] (2:25; 3:39)

### If your bot uses tools

`stream_mode="messages"` also delivers **tool results**, because they're messages too. Without a filter, the user sees raw data in the middle of the answer. That's why `ai_text` and `show` let only `AIMessage` through.[^campusx-2025-tools] (30:34)

> **Note:** The course's multi-conversation page has a trap. It filters tool results while *streaming*. But when it *reloads* an old chat, it treats every message that isn't from the user as the assistant's. If the bot has used a tool, raw tool output then appears in the reopened chat.[^campusx-2025-chatbot] Use the same rule in both places.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| The page forgets the chat after a click | Messages sit in a normal variable, and Streamlit reruns the script | Keep them in the checkpointer, and the open `thread_id` in `st.session_state` |
| Every user shares one conversation | They all get the same `thread_id`. An early version in the course's code uses a fixed `"thread-1"`, which is fine only for a demo[^campusx-2025-chatbot] | Create a random ID per conversation |
| Users see each other's chats | This app has no login, so `list_threads` returns *all* conversations | Store who owns each thread and check it ([21](21-guardrails-and-human-oversight.md)) |
| Raw tool data appears in the chat | Tool results are messages too | Show only `AIMessage`, both while streaming and when reloading |
| Private conversations end up on GitHub | `chatbot.db` was committed | Add it to `.gitignore` |
| The database can't keep up with many users | SQLite is one file, good for one program | Use a database server such as Postgres ([13](13-langgraph-persistence-and-human-approval.md), section 1) |

Streaming doesn't make the model faster. Only the first words arrive sooner.

## Playbook checklist

- [ ] Stream the reply with **`stream_mode="messages"`** and show it with `st.write_stream`.
- [ ] Keep messages in the **checkpointer** and only the open **`thread_id`** in the page.
- [ ] Give every new chat a new `thread_id`. Reopen a chat with `get_state` and the old one.
- [ ] Use **`SqliteSaver`** so chats survive a restart, and test that they do.
- [ ] Show only **AI messages**, both while streaming and when reloading.
- [ ] Add a login and owner checks before a second person uses the app.

## Practice

1. The sidebar shows long random IDs. Show the first words of each conversation instead. (Hint: `get_state` gives you its first message.)
2. Add the `ToolNode` loop from [12](12-langgraph-control-flow.md), Example 5. Show "Using a tool..." while a tool runs.
3. Long chats get expensive. Add the summary from [14](14-langgraph-state-and-messages.md), Example 1. What does the page show once old messages are deleted, and how would you keep the full history visible?

## Sources

> **Note:** The explanations and analogies are our own. The app was tested on LangGraph 1.3.3 and Streamlit 1.68.0 with a stand-in for the LLM.

[^campusx-2025-chatbot]: CampusX. "[chatbot-in-langgraph](https://github.com/campusx-official/chatbot-in-langgraph)." Commit 9deeae8, 2025-11-22.
[^campusx-2025-sqlite]: CampusX. "[LangGraph + SQLite \| Chatbot with Database Integration \| CampusX](https://youtu.be/c6a47iX5JkU)." CampusX, 2025-08-08. Video.
[^campusx-2025-streaming]: CampusX. "[Streaming in LangGraph \| CampusX](https://youtu.be/D1PcZaeQ2eg)." CampusX, 2025-08-03. Video.
[^campusx-2025-tools]: CampusX. "[Tools in LangGraph \| Agentic AI using LangGraph \| CampusX](https://youtu.be/_UuUigoM9MA)." CampusX, 2025-08-24. Video.
