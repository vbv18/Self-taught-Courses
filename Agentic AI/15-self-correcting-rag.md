# Self-Correcting RAG: Check the Documents Before You Answer

> **In one line:** Basic RAG trusts whatever it finds. Corrective RAG grades each document first, and searches the web when the documents aren't good enough.
>
> **Level:** Intermediate · **Read first:** [07](07-agent-memory.md) (embeddings and vector stores), [12](12-langgraph-control-flow.md) (conditional edges)

## The problem

[01](01-workflows-vs-agents.md) introduced **RAG** (Retrieval-Augmented Generation): retrieve documents, then answer from them. The basic version is one straight line:

```mermaid
flowchart LR
    Q([Question]) --> R[Retrieve documents] --> G[Generate answer] --> A([Answer])
```

It has no way to notice a problem. If the search returns the wrong documents, the LLM still gets them and may write a confident wrong answer. In practice you need to ask:

- Do I need to search at all for this question?
- Are the documents I found any good?
- If not, should I drop them, rewrite the question, or look somewhere else?

**Analogy:** Two students write a report. One copies from the first three library books they grab. The other skims each book, puts back the useless ones and goes online if something is missing. Corrective RAG is the second student.

## Core concepts

### 1. Active RAG

**Active RAG** means an LLM helps decide **when and where to search**, based on what has been found or written so far. LangChain's video covers one method in detail, **CRAG** (Corrective RAG). It names a second one, **Self-RAG**, but doesn't explain it.[^langchain-2024-crag] (0:53–1:01)

### 2. How much does the LLM control?

| Level | What the LLM decides | Example |
|---|---|---|
| **One step** | The text of the answer | Basic RAG |
| **Routing** | Which source to use | "Search the documents or the graph database?" |
| **State machine** | Which step comes next, **from the options you allow** | Corrective RAG |
| **Agent** | Whether to search, with which words, and how many times | Agentic RAG (see [section 4](#4-agentic-rag)) |

Source: [^langchain-2024-crag] (1:32–2:13)

A **state machine** is a set of steps with fixed rules for moving between them, which is exactly what a LangGraph graph is. The LLM gets choices, but it can't invent new paths. That makes it easier to trust and debug than a free-running agent.[^langchain-2024-crag] (2:13)

### 3. CRAG: the idea

1. **Retrieve** documents.
2. **Grade** each one: is it relevant to the question?
3. **Decide:** if the documents are good, answer. If not, search the web and use those results.[^langchain-2024-crag] (3:09)

The video's version differs a little from the paper:

| | CRAG paper (as the video describes it) | The video's version |
|---|---|---|
| Web search happens when... | **No** document is good enough | **Any** document is irrelevant |
| Web results... | Are used in place of the bad documents | Are **added** to the good documents |
| Extra step | "Knowledge refinement" of the documents | Skipped. The question is **rewritten** for web search instead. |

Source: [^langchain-2024-crag] (3:09–4:57)

### 4. Agentic RAG

*This section follows Unit 2 of the Hugging Face Agents Course.*[^huggingface-nd-unit2] ("Building Agentic RAG Systems")

Corrective RAG still follows paths you drew. In **agentic RAG**, search is simply a **tool**. The agent decides whether to use it, reads the results, and may search again with better words.

**Analogy:** Basic RAG is a vending machine: one button, one item. An agent is a librarian who asks what you mean, checks two shelves and comes back with the right book.

Basic RAG has two limits. It searches only **once**, and it looks for text that resembles **the user's exact question**. An agent can get past both:

| Strategy | What the agent does | Example: "Plan a luxury superhero party" |
|---|---|---|
| **Query reformulation** | Rewrites the question as a good search | "luxury superhero party decoration ideas" |
| **Query decomposition** | Splits one question into several | Search decoration, music and catering separately |
| **Query expansion** | Tries several wordings of the same thing | "hero theme gala", "comic costume ball" |
| **Multi-step retrieval** | Uses one result to choose the next search | Finds a DJ's name, then searches for their prices |
| **Reranking** | Scores the results again with a slower, more accurate model (a **cross-encoder** reads question and document *together*) | Moves the best three ideas to the top |
| **Source integration** | Combines several places | Your own files + the web |
| **Result validation** | Checks the results before using them | What corrective RAG does |

Source: [^huggingface-nd-unit2] ("Building Agentic RAG Systems")

Two ways to search work well together: by **meaning** (embeddings, [07](07-agent-memory.md)) and by **matching words** (for example **BM25**). Word matching is good at names and codes, such as "invoice 4711".

More freedom also costs more: extra LLM calls, and results that are harder to predict. Have a **fallback** for when no search works.[^huggingface-nd-unit2] ("Building Agentic RAG Systems") To build it, wrap your search as a tool: in LangGraph ([12](12-langgraph-control-flow.md), Example 5), or in smolagents or LlamaIndex ([19](19-smolagents-and-llamaindex.md)).

## How it works

The work starts with **flow engineering**, which means designing the steps before writing prompts. Spend ten minutes drawing the flow and noting **how each step changes the state**.[^langchain-2024-crag] (2:51; 8:16) After that, the code is mostly filling in functions.

```mermaid
flowchart LR
    S([START]) --> R[retrieve] --> G[grade_documents]
    G -.->|all relevant| A[generate]
    G -.->|any irrelevant| T[transform_query] --> W[web_search] --> A
    A --> E([END])
```

| Step | Reads | Changes |
|---|---|---|
| `retrieve` | `question` | `documents` |
| `grade_documents` | `question`, `documents` | Removes bad `documents`, sets `needs_web` |
| `transform_query` | `question` | `search_query` |
| `web_search` | `search_query` | Adds to `documents` |
| `generate` | `question`, `documents` | `answer` |

## Build it

The video indexes three blog posts in **Chroma** (a vector database) with OpenAI embeddings, and searches the web with **Tavily** (a search service for AI apps).[^langchain-2024-crag] (5:22; 7:30) To keep this version short, both are replaced by simple stand-ins. Swap in real ones later: the graph stays the same.

```python
from typing import Literal, TypedDict
from langchain_openai import ChatOpenAI
from langgraph.graph import END, START, StateGraph
from pydantic import BaseModel, Field

model = ChatOpenAI(model="gpt-4o-mini", temperature=0)      # 0 = as consistent as possible

DOCS = ["Agent memory: short-term memory is the context window.",
        "Agent memory: long-term memory is an external vector store.",
        "Memory foam mattresses adapt to your body."]        # shares a word, but is irrelevant

def vector_search(query: str) -> list[str]:                 # stand-in for Chroma
    words = set(query.lower().split())
    return [d for d in DOCS if words & set(d.lower().replace(":", "").split())]

def search_web(query: str) -> list[str]:                    # stand-in for Tavily
    return [f"(web result for: {query})"]
```

**The grader** returns a fixed yes/no, so plain Python can act on it ([structured output](00-how-llms-work.md)):

```python
class Grade(BaseModel):
    relevant: Literal["yes", "no"] = Field(description="Does the document help answer the question?")

grader = model.with_structured_output(Grade)

class RAGState(TypedDict):
    question: str
    search_query: str
    documents: list[str]
    needs_web: bool
    answer: str

def retrieve(state: RAGState):
    return {"documents": vector_search(state["question"])}

def grade_documents(state: RAGState):
    good = []
    for doc in state["documents"]:
        grade = grader.invoke(f"Question: {state['question']}\nDocument: {doc}\n"
                              f"Is the document relevant to the question?")
        if grade.relevant == "yes":
            good.append(doc)
    # Search the web if anything was dropped, or if nothing was found at all
    needs_web = not good or len(good) < len(state["documents"])
    return {"documents": good, "needs_web": needs_web}

def transform_query(state: RAGState):
    prompt = f"Rewrite this question as a good web search query. Reply with the query only.\n"
    return {"search_query": model.invoke(prompt + state["question"]).content}

def web_search(state: RAGState):
    return {"documents": state["documents"] + search_web(state["search_query"])}

def generate(state: RAGState):
    context = "\n".join(state["documents"])
    prompt = (f"Answer using only this context. If the answer isn't there, say you don't know.\n"
              f"Context:\n{context}\n\nQuestion: {state['question']}")
    return {"answer": model.invoke(prompt).content}

def decide(state: RAGState) -> Literal["transform_query", "generate"]:
    return "transform_query" if state["needs_web"] else "generate"

graph = StateGraph(RAGState)
for function in (retrieve, grade_documents, transform_query, web_search, generate):
    graph.add_node(function.__name__, function)
graph.add_edge(START, "retrieve")
graph.add_edge("retrieve", "grade_documents")
graph.add_conditional_edges("grade_documents", decide)
graph.add_edge("transform_query", "web_search")
graph.add_edge("web_search", "generate")
graph.add_edge("generate", END)

rag = graph.compile()
result = rag.invoke({"question": "how does agent memory work"})
print(result["documents"])      # the mattress is gone, and a web result was added
print(result["answer"])
```

**What happens in this run:** the search matches all three documents on the word "memory". The grader drops the mattress, which sets `needs_web`. The question is rewritten, a web result is added, and the LLM answers from good material only.

> **Note:** The video searches the web when a document is graded irrelevant.[^langchain-2024-crag] (7:30) If the search finds **no** documents, nothing is graded, so that rule alone would go straight to answering. The code above also checks for an empty list.

## When to use it

| Use | When | Avoid when |
|---|---|---|
| **Basic RAG** | Your documents nearly always hold the answer | Wrong documents often come back |
| **Corrective RAG** | Search quality varies and a wrong answer is costly | You can't afford one grading call per document |
| **Agentic RAG** | Questions need several searches or sources | You need predictable cost and steps |

Corrective RAG is closer to a workflow than to an agent, because the LLM only chooses between paths you drew ([01](01-workflows-vs-agents.md)).

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| A confident answer from the wrong documents | Nothing checks what the search returned | Grade each document and drop the irrelevant ones |
| Your code can't act on "It's somewhat related" | The grader answers in free text | Ask for a fixed yes/no with structured output |
| Answers are slow and expensive | One grading call runs per document | Use a small, cheap model for grading |
| Web results miss the point | The user's chat message was used as the query | Rewrite the question first |
| No documents found, yet the LLM still answers | An empty list has nothing to grade | Treat "nothing found" like "nothing relevant" |

## Playbook checklist

- [ ] Draw the flow first: list the steps and how each one changes the state.
- [ ] Grade documents with **structured output**, then decide in plain code.
- [ ] Handle the **empty result** as well as the bad one.
- [ ] Rewrite the question before a web search.
- [ ] Pick the grading model by cost, not only by quality.
- [ ] Give the agent a **fallback** if search is a tool it controls.

## Practice

1. Change `decide` to follow the **paper's** rule: search the web only if **no** document is relevant.
2. Add a check after `generate`: does the answer really follow from the documents? If not, try again. (Remember the limit from [12](12-langgraph-control-flow.md).)

## Sources

> **Note:** The video's title promises Self-RAG, but only CRAG is built. The CRAG paper was not read directly. The party examples and the remarks on word matching and cost are our own. The code was rewritten for LangGraph 1.3.3 and run with a stand-in for the LLM.

[^huggingface-nd-unit2]: Hugging Face. "[Agents Course, Unit 2: Frameworks for AI Agents](https://huggingface.co/learn/agents-course/unit2/introduction)." Hugging Face, n.d. Accessed 2026-12-22.
[^langchain-2024-crag]: LangChain. "[Self-reflective RAG with LangGraph: Self-RAG and CRAG](https://youtu.be/pbAd8O1Lvm4)." LangChain, 2024-02-07. Video.
