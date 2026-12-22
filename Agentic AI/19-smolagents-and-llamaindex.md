# smolagents and LlamaIndex: Two More Agent Frameworks

> **In one line:** **smolagents** is a tiny library for agents that act by writing code. **LlamaIndex** is a big toolkit for agents that work with your documents. **LangGraph** gives you the most control over the steps.
>
> **Level:** Intermediate · **Read first:** [05](05-build-your-first-agent.md) (code agents and your first `CodeAgent`), [07](07-agent-memory.md) (embeddings and vector stores), [11](11-langchain-vs-langgraph.md), [18](18-multi-agent-systems.md)

## The problem

You can build an agent with plain code ([05](05-build-your-first-agent.md), Lab 1). For a simple chain of prompts, that's often the best choice: no hidden layers, and you understand everything. A **framework** starts to pay off when the LLM calls functions, or when several agents work together. Then you need six things, and a framework brings them ready-made:[^huggingface-nd-unit2] ("Introduction to Agentic Frameworks")

1. An **LLM engine**: the connection to the model.
2. A **list of tools**.
3. A **parser** that finds the tool call in the LLM's text.
4. A **system prompt** that matches the parser. (If the prompt asks for JSON, the parser must expect JSON.)
5. A **memory**.
6. **Error logs and retries**.

## Core concepts

### 1. Three frameworks at a glance

**Analogy:** Getting dinner. smolagents is a campfire: light and quick to set up. LlamaIndex is a kitchen with a huge pantry. LangGraph is a restaurant line, where every plate takes a planned route.

| | **smolagents** | **LlamaIndex** | **LangGraph** ([12](12-langgraph-control-flow.md)) |
|---|---|---|---|
| Made by | Hugging Face | LlamaIndex | LangChain |
| Main idea | The agent writes **Python code** as its action | Agents **over your data** | A **graph** of steps you design |
| Strong at | Little code, quick experiments | Loading, indexing and searching documents | Control, pauses, saved state |
| Who picks the next step? | Mostly the LLM | The LLM in an agent, or you in a workflow | Mostly you |
| Choose it when | The logic is simple and you want results today | Your problem is "answer from these 5,000 files" | The order of steps matters, or a human must approve |

### 2. Control vs. freedom

The real trade-off behind that table:[^huggingface-nd-unit2] ("What is LangGraph?")

- **Freedom:** the LLM can be creative and handle surprises, but it's harder to predict.
- **Control:** the program follows a known path, but it only handles what you planned for.

A code agent sits at the free end, because it can call several tools in one step or even write new helper functions. An agent that writes JSON is more limited. A LangGraph workflow sits at the control end.[^huggingface-nd-unit2] ("What is LangGraph?")

**Rule of thumb:** if you can draw the steps on paper, draw them, and use a workflow. If you can't, let an agent find the way.

## Build it, part A: smolagents

### A1. Why write actions as code?

[05](05-build-your-first-agent.md) introduced code agents. Here's the difference in practice. The task is "search for three things".

With **JSON** actions, the agent takes three turns:

```json
{"name": "web_search", "arguments": "best catering in Gotham City"}
```

With **code** actions, one turn is enough. Both snippets are adapted from the course:[^huggingface-nd-unit2] ("Writing actions as code snippets or JSON blobs")

```text
for query in ["best catering in Gotham City", "party theme ideas", "DJs near me"]:
    print(web_search(query))
```

[05](05-build-your-first-agent.md) lists the other benefits and the security risk.

smolagents has both kinds: **`CodeAgent`** (code, the default choice) and **`ToolCallingAgent`** (JSON). Pick the second for simple tools, when you don't need to combine calls.[^huggingface-nd-unit2] ("Writing actions as code snippets or JSON blobs")

### A2. What happens in each step

```mermaid
flowchart TD
    T([Task]) --> M[Turn the memory into messages]
    M --> L[LLM writes a thought + code]
    L --> P[Parse out the code]
    P --> X[Run it]
    X --> S["Save an ActionStep<br/>(code, result, errors)"]
    S --> C[Run your step callbacks]
    C -->|no final answer yet| M
    C -->|final_answer called| E([Answer])
```

Adapted from: [^huggingface-nd-unit2] ("Building Agents That Use Code")

An error doesn't stop the agent. It's saved in the memory, and the LLM sees it in the next step and can fix its code.

### A3. Two ways to define a tool

A tool needs a **name**, a **description**, **input types with descriptions** and an **output type**. Good ones matter as much here as anywhere ([06](06-writing-effective-tools.md)).[^huggingface-nd-unit2] ("Tools")

**The short way: `@tool`.** smolagents reads everything from the function. The `Args:` part is required.[^huggingface-nd-unit2] ("Tools")

```python
from smolagents import CodeAgent, InferenceClientModel, Tool, tool      # pip install smolagents

@tool
def suggest_menu(occasion: str) -> str:
    """Suggests a menu for an occasion.

    Args:
        occasion: The type of party. Allowed values: "casual", "formal", "superhero".
    """
    menus = {"casual": "Pizza and drinks", "formal": "Three courses with wine",
             "superhero": "Buffet with healthy, high-energy food"}
    return menus.get(occasion.lower(), "Unknown occasion. Use casual, formal or superhero.")
```

**The long way: a `Tool` class.** Use it when the tool must hold something, such as a search index. This one searches party ideas with **BM25**, a classic method that ranks texts by **matching words**, not by meaning. The tool is adapted from the course:[^huggingface-nd-unit2] ("Building Agentic RAG Systems")

```python
from rank_bm25 import BM25Okapi                                         # pip install rank-bm25

class PartyIdeas(Tool):
    name = "party_ideas"
    description = "Searches a list of party ideas by keyword. Returns the best matches."
    inputs = {"query": {"type": "string", "description": "Keywords, e.g. 'music DJ'"}}
    output_type = "string"

    def __init__(self, ideas, **kwargs):
        super().__init__(**kwargs)
        self.ideas = ideas
        self.index = BM25Okapi([idea.lower().split() for idea in ideas])

    def forward(self, query: str) -> str:                               # runs when the tool is called
        return "\n".join(self.index.get_top_n(query.lower().split(), self.ideas, n=2))

ideas = PartyIdeas(["masquerade ball with gold decor", "DJ who plays superhero music",
                    "themed catering and green smoothies", "virtual reality games"])
print(ideas(query="superhero music"))
```

**Ready-made tools:** web search, visiting a web page, a Python interpreter, speech to text, and `final_answer`.[^huggingface-nd-unit2] ("Tools") You can also load tools from elsewhere:

| From | How |
|---|---|
| Another user on the Hugging Face Hub | `load_tool("user/tool-name", trust_remote_code=True)` |
| A Space (hosted app) | `Tool.from_space(...)` |
| LangChain | `Tool.from_langchain(...)` |
| An MCP server ([04](04-agent-tool-use.md)) | `ToolCollection.from_mcp(...)` |

Source: [^huggingface-nd-unit2] ("Tools")

> **Note:** `trust_remote_code=True` runs **someone else's code on your computer**. Read it first. To share your own tool, use `my_tool.push_to_hub("you/my-tool")`.[^huggingface-nd-unit2] ("Tools")

### A4. Running the agent safely

```python
model = InferenceClientModel()             # a model hosted by Hugging Face; needs an HF token

agent = CodeAgent(
    tools=[suggest_menu, ideas],
    model=model,
    additional_authorized_imports=["json"],          # extra Python modules it may import
    max_steps=6,
)
print(agent.run("Plan a superhero party: menu and music."))
```

By default the agent's code may import only a short list of safe modules, such as `math` and `datetime`. Everything else must be allowed by name.[^huggingface-nd-unit2] ("Building Agents That Use Code") Add as few as possible: allowing `os`, for example, opens your files to it.

> These limits help, but a program that runs on your own machine isn't fully locked away. For untrusted input, run the code in a sandbox ([23](23-designing-agentic-loops.md)). smolagents has an `executor_type` setting for this, with options such as `"docker"`. **[citation needed]**

**Other models:** `TransformersModel` (runs on your machine), `LiteLLMModel` (many providers), `OpenAIServerModel` (any service that copies OpenAI's API) and `AzureOpenAIServerModel`.[^huggingface-nd-unit2] ("Why use smolagents")

### A5. Two agents: a manager and a helper

The course's example asks one agent to find all Batman filming locations, compute travel times to them, find supercar factories and draw a map. One agent's memory quickly fills with web pages, which makes it slower and more expensive.[^huggingface-nd-unit2] ("Multi-Agent Systems")

The fix is the **manager pattern** from [18](18-multi-agent-systems.md): give the web browsing to a second agent. Each has its **own memory**, so the manager sees only the helper's final report. That means better focus and fewer tokens.[^huggingface-nd-unit2] ("Multi-Agent Systems")

**Analogy:** You send a researcher to the library. You want their one-page summary, not every book they opened.

```python
web_agent = CodeAgent(
    tools=[ideas],                         # in real life: a web search tool
    model=model,
    name="web_agent",                      # the manager calls it by this name...
    description="Finds party ideas. Give it a full sentence.",      # ...and reads this
    max_steps=5,
)

def mentions_music(answer, memory, agent):
    """Reject answers that forget the music."""
    return "music" in str(answer).lower()

manager = CodeAgent(
    tools=[suggest_menu],
    model=model,
    managed_agents=[web_agent],
    planning_interval=3,                   # stop and (re)write a plan every 3 steps
    final_answer_checks=[mentions_music],  # must return True, or the agent keeps working
    max_steps=10,
)
print(manager.run("Plan a superhero party: menu and music."))
```

- Give the **manager** the stronger model. It does the thinking.[^huggingface-nd-unit2] ("Multi-Agent Systems")
- **`final_answer_checks`** work like the evaluator in [08](08-workflow-patterns.md). The course has a second LLM look at the finished map and reply PASS or FAIL.[^huggingface-nd-unit2] ("Multi-Agent Systems")

> **Note:** Our test, smolagents 1.26.0: a check function now receives **three** arguments: the answer, the memory and the agent. The course's version has two and fails with an error.[^huggingface-nd-unit2] ("Multi-Agent Systems")

### A6. Agents that see

Some models understand images as well as text (**VLMs**, vision-language models). There are two ways to show them something:[^huggingface-nd-unit2] ("Vision Agents with smolagents")

1. **At the start:** `agent.run("Who is in this picture?", images=[image])`.
2. **While working:** a **step callback**, a function you pass in that runs after every step. It takes a screenshot of the browser and attaches it to the step (`step.observations_images`). The agent then sees the page as you would.

Images use many tokens, so the callback also removes older screenshots.[^huggingface-nd-unit2] ("Vision Agents with smolagents") [24](24-agent-case-studies-and-challenges.md) shows the same idea in WebVoyager.

> **Note:** The course's code has a bug: `save_screenshot` loops over the old steps but checks the *current* step inside the loop, so old screenshots are never removed.[^huggingface-nd-unit2] ("Vision Agents with smolagents") Check the loop variable (`step_logs`) instead.

### A7. See what it did

An agent that runs 15 steps is hard to debug from its answer alone. smolagents can send a **trace**, a record of every step, through the **OpenTelemetry** standard to tools such as Langfuse. See [20](20-agent-failure-modes-and-evaluation.md) for how traces are used.[^huggingface-nd-unit2] ("Building Agents That Use Code")

## Build it, part B: LlamaIndex

LlamaIndex is a toolkit for agents over **your data**. It has four parts: **components** (the building blocks), **tools**, **agents** and **workflows**.[^huggingface-nd-unit2] ("Introduction to LlamaIndex")

Three things set it apart: hundreds of ready-made integrations in a registry called **LlamaHub**, a strong PDF reader (**LlamaParse**, a paid service), and event-driven workflows. Integrations are installed one by one, with names like `llama-index-{type}-{name}`:[^huggingface-nd-unit2] ("Introduction to LlamaIndex"; "Introduction to the LlamaHub")

```bash
pip install llama-index-llms-huggingface-api llama-index-embeddings-huggingface llama-index-vector-stores-chroma
```

### B1. RAG in five stages

[01](01-workflows-vs-agents.md) introduced **RAG**. LlamaIndex splits it into five stages.

**Analogy:** Setting up a library. Buy the books (load), write catalog cards (index), put everything on shelves (store), answer visitors' questions (query), and ask whether the answers were any good (evaluate).

| Stage | What happens | LlamaIndex part |
|---|---|---|
| 1. **Loading** | Read files, websites or databases into `Document` objects | `SimpleDirectoryReader`, LlamaParse, LlamaHub loaders |
| 2. **Indexing** | Cut documents into chunks called **nodes**, and create an embedding for each | `IngestionPipeline`, `SentenceSplitter` |
| 3. **Storing** | Save them, so you don't have to do it again | A vector store such as Chroma |
| 4. **Querying** | Find the closest nodes and write an answer | `VectorStoreIndex`, then a query engine |
| 5. **Evaluation** | Check the answers | `FaithfulnessEvaluator` and others |

Source: [^huggingface-nd-unit2] ("What are components in LlamaIndex?")

The code follows the course and was not run:[^huggingface-nd-unit2] ("What are components in LlamaIndex?")
```python
import chromadb
from llama_index.core import SimpleDirectoryReader, VectorStoreIndex
from llama_index.core.ingestion import IngestionPipeline
from llama_index.core.node_parser import SentenceSplitter
from llama_index.embeddings.huggingface import HuggingFaceEmbedding
from llama_index.llms.huggingface_api import HuggingFaceInferenceAPI
from llama_index.vector_stores.chroma import ChromaVectorStore

documents = SimpleDirectoryReader(input_dir="my_files").load_data()                    # 1. load

embed_model = HuggingFaceEmbedding(model_name="BAAI/bge-small-en-v1.5")
collection = chromadb.PersistentClient(path="./my_db").get_or_create_collection("notes")
vector_store = ChromaVectorStore(chroma_collection=collection)                         # 3. store

IngestionPipeline(                                                                     # 2. index
    transformations=[SentenceSplitter(chunk_size=512, chunk_overlap=50), embed_model],
    vector_store=vector_store,
).run(documents=documents)

index = VectorStoreIndex.from_vector_store(vector_store, embed_model=embed_model)
llm = HuggingFaceInferenceAPI(model_name="Qwen/Qwen2.5-Coder-32B-Instruct")
query_engine = index.as_query_engine(llm=llm, similarity_top_k=3)                      # 4. query
print(query_engine.query("Which guests are vegetarian?"))
```

**Use the same embedding model** for storing and searching. Vectors from different models can't be compared.

You can turn the index into three things:

| Method | Gives you |
|---|---|
| `as_retriever()` | Only the matching nodes, with scores |
| `as_query_engine()` | One question → one written answer |
| `as_chat_engine()` | A conversation that remembers earlier messages |

Source: [^huggingface-nd-unit2] ("What are components in LlamaIndex?")

**How the answer is written** (`response_mode`) when several nodes are found:

| Mode | How | LLM calls |
|---|---|---|
| `refine` | Read one node at a time and improve the answer each time | One per node |
| `compact` (default) | Like `refine`, but joins nodes first | Fewer |
| `tree_summarize` | Summarize groups, then summarize the summaries | Good for detailed answers |

Source: [^huggingface-nd-unit2] ("What are components in LlamaIndex?")

**Three questions for evaluation:** Is the answer supported by the documents (**faithfulness**)? Does it fit the question (**relevancy**)? Is it right (**correctness**)?[^huggingface-nd-unit2] ("What are components in LlamaIndex?") The evaluators use an LLM to judge, so treat their scores with care ([20](20-agent-failure-modes-and-evaluation.md)).

### B2. Tools and agents

| Tool type | What it wraps |
|---|---|
| `FunctionTool` | Any Python function |
| `QueryEngineTool` | A query engine, so the agent can search your documents |
| **ToolSpec** | A ready-made set for one service, such as Gmail or an MCP server |
| **Utility tools** | Tools that return too much data. The result is indexed first, and the agent searches it. |

Source: [^huggingface-nd-unit2] ("Using Tools in LlamaIndex")

There are two ready-made agent types. `FunctionAgent` needs a model that supports function calling. `ReActAgent` works with any chat model. `AgentWorkflow` picks one for you. The code follows the course and was not run:[^huggingface-nd-unit2] ("Using Agents in LlamaIndex")

```python
from llama_index.core.agent.workflow import AgentWorkflow
from llama_index.core.tools import QueryEngineTool
from llama_index.core.workflow import Context

guest_tool = QueryEngineTool.from_defaults(
    query_engine=query_engine,
    name="guest_notes",
    description="Answers questions about the party guests from our notes.",
)

def multiply(a: int, b: int) -> int:
    """Multiplies two integers."""
    return a * b

agent = AgentWorkflow.from_tools_or_functions([guest_tool, multiply], llm=llm)

async def main():
    ctx = Context(agent)                                       # the agent's memory
    await agent.run("My name is Bob.", ctx=ctx)
    print(await agent.run("What's my name?", ctx=ctx))         # knows it, because of ctx
```

- **Without `ctx`, every run starts from zero.**[^huggingface-nd-unit2] ("Using Agents in LlamaIndex") It plays the role of `thread_id` in [13](13-langgraph-persistence-and-human-approval.md).
- LlamaIndex is **async**: `await` means "wait for this, and let other work continue meanwhile". In a notebook you can `await` directly. In a script, call `asyncio.run(main())`.

This is **agentic RAG**: the agent decides *whether* to search, and may use another tool instead ([15](15-self-correcting-rag.md)).[^huggingface-nd-unit2] ("Using Agents in LlamaIndex")

**Several agents:** pass a list to `AgentWorkflow(agents=[...], root_agent="calculator")`. The root agent gets the message first. One agent is active at a time, and it can **hand off** to another, based on their names and descriptions.[^huggingface-nd-unit2] ("Using Agents in LlamaIndex") That's the swarm pattern from [18](18-multi-agent-systems.md).

### B3. Workflows: steps that react to events

A LlamaIndex **workflow** gives you control, like a LangGraph graph, but you draw no edges. Each **step** says which **event** it waits for and which event it sends. LlamaIndex works out the connections from the **type hints**.[^huggingface-nd-unit2] ("Creating agentic workflows in LlamaIndex")

**Analogy:** A relay race. Nobody tells runner 2 when to start. They start when they get the baton. Events are the batons.

| | LangGraph | LlamaIndex workflow |
|---|---|---|
| A unit of work | Node | `@step` method |
| A connection | An edge you add | The event type in the type hints |
| A branch or a loop | Conditional edge | A step that can return `EventA \| EventB` |
| Shared data | The state | Data inside events, or `ctx.store` |

This workflow writes a toast and tries again while it's too long, at most three times:

```python
import asyncio
from llama_index.core.workflow import Context, Event, StartEvent, StopEvent, Workflow, step

class DraftReady(Event):
    text: str

class TooLong(Event):
    max_words: int

class ToastWorkflow(Workflow):
    @step
    async def write(self, ctx: Context, ev: StartEvent | TooLong) -> DraftReady:     # two ways in
        tries = await ctx.store.get("tries", default=0)
        await ctx.store.set("tries", tries + 1)
        limit = ev.max_words if isinstance(ev, TooLong) else 12
        words = "To our dear guests and to a long and happy evening with friends".split()
        return DraftReady(text=" ".join(words[:limit]))             # in real life: an LLM call

    @step
    async def check(self, ctx: Context, ev: DraftReady) -> TooLong | StopEvent:      # two ways out
        if len(ev.text.split()) > 6 and await ctx.store.get("tries") < 3:
            return TooLong(max_words=6)                             # loop back to write
        return StopEvent(result=ev.text)                            # finished

async def run_toast():
    print(await ToastWorkflow(timeout=10).run())                    # To our dear guests and to

asyncio.run(run_toast())                                            # in a notebook: await run_toast()
```

Every workflow begins with `StartEvent` and ends with `StopEvent`. `timeout` stops it if it runs too long (in seconds).[^huggingface-nd-unit2] ("Creating agentic workflows in LlamaIndex")

## Build it, part C: the same idea in LangGraph

The course's LangGraph chapter builds a mail assistant: read the email → is it spam? → if yes, file it away; if no, draft a reply → tell the user.[^huggingface-nd-unit2] ("Building Your First LangGraph") You have all the parts for this from [12](12-langgraph-control-flow.md): two LLM calls, one conditional edge, no loop.

One thing to improve: the course finds the category by searching for the word "spam" in the LLM's text.[^huggingface-nd-unit2] ("Building Your First LangGraph") The LLM could write "this doesn't look like spam" and confuse it, so the code needs extra checks. **Structured output** ([00](00-how-llms-work.md)) with a true/false field is safer.

## When to use it

Section 1 says when to choose each framework. Before that, ask whether you need one at all: a simple chain of prompts needs no framework ([01](01-workflows-vs-agents.md)). You also don't have to pick only one. LangChain tools work in smolagents, and a LlamaIndex query engine is just a function you can wrap as a tool anywhere.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| The manager never uses its helper | The managed agent has no description | Say what it does and what input it needs |
| The LLM's code reaches your files | Too many imports are allowed | Allow as few as possible, and use a sandbox |
| Search returns nonsense | Indexing and searching use different embedding models | Use the same one for both |
| A LlamaIndex agent forgets your name | Agents don't remember without a `Context` | Pass the same `ctx` in every run |
| A workflow step never runs | Its type hints are missing or wrong, and they *are* the connections | Check which event each step takes and returns |
| The spam filter flags good mail | The code searches the LLM's text for "spam" | Use structured output with a true/false field |

## Playbook checklist

- [ ] Start with plain code. Add a **framework** once tools, memory or several agents come in.
- [ ] Decide how much **freedom** the LLM needs, and choose the framework to match.
- [ ] smolagents: limit the imports, set `max_steps`, and sandbox anything untrusted.
- [ ] Give each **managed agent** a name and a clear description.
- [ ] LlamaIndex: plan all five RAG stages, **evaluation** included.
- [ ] Wrap a query engine as a **tool** if the agent should decide when to search.
- [ ] Set a `timeout` and a retry limit on every workflow.

## Practice

1. Give the agent in A4 a third tool of your own. Does the LLM pick it at the right time? If not, improve the description.
2. Build the email sorter twice: in LangGraph and as a LlamaIndex workflow. Which is easier to read?
3. In the toast workflow, remove the `< 3` check and make every draft too long. What stops it now?

## Sources

> **Note:** The lesson text was read in the [course repository](https://github.com/huggingface/agents-course), version of 27 November 2026. Quizzes were only skimmed. In December 2026 we ran the smolagents code (version 1.26.0) and the toast workflow (llama-index-workflows 2.26.1) with a scripted stand-in for the LLM. The code in B1 and B2 was not run. The comparison tables, the warning about mixing embedding models and the analogies are partly our own.

[^huggingface-nd-unit2]: Hugging Face. "[Agents Course, Unit 2: Frameworks for AI Agents](https://huggingface.co/learn/agents-course/unit2/introduction)." Hugging Face, n.d. Accessed 2026-12-22.
