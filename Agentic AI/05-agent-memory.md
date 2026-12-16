# Agent Memory

> **In one line:** An agent's short-term memory is whatever fits in its prompt. Its long-term memory is an outside database of **embeddings** (number lists that capture meaning), searched quickly for the most similar items.

*Before this note:* [04 — Agent Architecture and Planning](04-agent-architecture-and-planning.md).

## Why it matters

An LLM on its own remembers nothing between calls. It also can only "see" a limited amount of text at once, called its **context window**. An agent working on a long task, or talking to the same user over weeks, needs a way to:
- keep the important details of the current task in view, and
- store and later find information from long ago.

The article explains agent memory by comparing it with **human memory**, then shows the technology behind long-term memory: **vector search**.

## Core concepts

### 1. What memory is

> "Memory can be defined as the processes used to acquire, store, retain, and later retrieve information." — Lilian Weng

So memory isn't just storage. It covers **getting information in, keeping it and finding it again**.

### 2. Types of human memory

```mermaid
flowchart TD
    Mem[Human memory] --> S[Sensory memory<br/>up to a few seconds]
    Mem --> STM[Short-term / working memory<br/>~7 items, 20–30 seconds]
    Mem --> LTM[Long-term memory<br/>days to decades, ~unlimited]
    S --> S1[Iconic: sight]
    S --> S2[Echoic: sound]
    S --> S3[Haptic: touch]
    LTM --> E[Explicit / declarative<br/>facts & events you can state]
    LTM --> I[Implicit / procedural<br/>skills & routines]
    E --> E1[Episodic: events<br/>'my 10th birthday party']
    E --> E2[Semantic: facts<br/>'Paris is in France']
    I --> I1['how to ride a bike']
```

| Type | How long | Capacity | Everyday example |
|---|---|---|---|
| **Sensory** | Up to a few seconds | Brief impressions of what you see, hear or touch | The afterimage of a camera flash |
| **Short-term / working** | About 20–30 seconds | About **7 items** (Miller, 1956) | Holding a phone number in your head while you dial |
| **Long-term: explicit, episodic** | Days to decades | Basically unlimited | Remembering your first day at school |
| **Long-term: explicit, semantic** | Days to decades | Basically unlimited | Knowing water boils at 100 °C |
| **Long-term: implicit, procedural** | Days to decades | Basically unlimited | Typing without looking at the keys |

**Explicit (declarative)** memories are ones you can consciously recall and put into words. **Implicit (procedural)** memories are skills you do without thinking.

### 3. Mapping human memory to an LLM agent

| Human memory | In an LLM agent | What that means |
|---|---|---|
| **Sensory memory** | **Embedding representations** of raw inputs | Turning text, images and so on into vectors the model can work with |
| **Short-term memory** | **In-context learning** | Everything inside the current prompt. It is **short and limited** by the model's **context window** (the maximum text a Transformer can read at once). |
| **Long-term memory** | **External vector store** | A separate database the agent can **query at any time** with fast retrieval |

> A **Transformer** is the neural-network design behind modern LLMs. It reads the whole prompt at once using **attention** (each word looks at every other word), which is why prompt length is limited.

- **Analogy:** Short-term memory is the **whiteboard** in a meeting room: useful but small, and wiped when you leave. Long-term memory is the **filing cabinet** down the hall: huge, but you have to go and search it.

#### What an agent needs to remember: context awareness

CampusX calls this trait **context awareness**: the agent's ability to **understand, keep and use relevant information** throughout a multi-step task, which can run for days. Memory is how it's built. Without it, you ask a hiring agent *"how many people applied?"* four days later, and it replies *"applied to what?"*

| Kind of context | Example (hiring agent) |
|---|---|
| **The original goal** (always available) | "Hire a remote backend engineer, 2–4 years of experience" |
| **Progress so far, and the conversation with the human** | "JD finalized and posted on LinkedIn", plus the chat history |
| **State of the environment** | "8 applications so far", "the ad budget runs out in 2 days" |
| **Tool responses** | Resume parser: "Candidate B has 3 years of Django + AWS". Calendar: "free at 2 pm". |
| **User preferences** | "The company prefers remote candidates", "this recruiter likes questions in a Google Doc" |
| **Policies and guardrails** | "Never send an offer without approval", "never use paid-ad platforms on your own" |

The video splits these into two familiar types. A human analogy:
- **Short-term memory** is information about the **current session**. *Human:* "I'm shooting a video on this topic and must finish before my 4 pm meeting." *Agent:* the resume parser's output for this run.
- **Long-term memory** is information that persists **across sessions**. *Human:* where I live, where my parents live, what my job is. *Agent:* the guardrail "never send an offer letter without asking", or the user's preferences.

The memory component also does **state tracking**: what's done and what's still left ([04](04-agent-architecture-and-planning.md)). [10](10-langchain-vs-langgraph.md) shows how LangGraph stores this state.

### 4. The technology: embeddings and vector stores

**Embedding:** a list of numbers (a **vector**) that represents the meaning of a piece of text. Texts with similar meanings get similar vectors.

```text
"I love dogs"      -> [0.81, 0.12, 0.55, ...]
"Puppies are great" -> [0.79, 0.15, 0.52, ...]   (close: similar meaning)
"Tax filing deadline" -> [0.02, 0.91, 0.10, ...]   (far: different meaning)
```

**Vector store / vector database:** a database that holds many embeddings and can quickly find the ones most similar to a query.

**How similar? The inner product.** The **inner product** (dot product) of two vectors multiplies them number by number and adds up the results. A higher value means "more similar" (for embeddings built for this).

**MIPS (Maximum Inner Product Search):** finding the stored vectors with the **largest inner product** with the query, which means the most relevant memories.

```python
import numpy as np

memory_texts = ["User likes dogs", "User's tax deadline is April 15", "User adopted a puppy"]
memory_vecs  = np.array([[0.8, 0.1, 0.5],
                         [0.0, 0.9, 0.1],
                         [0.7, 0.2, 0.6]])        # in reality: embed(text)

query_vec = np.array([0.8, 0.1, 0.6])             # embed("What pet does the user have?")

scores = memory_vecs @ query_vec                  # inner product with every memory
top = np.argsort(scores)[::-1][:2]                # exact MIPS: best 2
print([memory_texts[i] for i in top])             # dog/puppy memories come first
```

This **exact** search compares the query with *every* stored vector. That gets slow with millions of memories.

### 5. Making it fast: Approximate Nearest Neighbor (ANN)

**ANN search** gives up **a little accuracy for a huge speedup**. It usually returns the top *k* most similar items (**k-nearest neighbors**), but may sometimes miss one.

- **Analogy:** To find a book in a huge library, you don't check every shelf. You go to the right section first. Now and then the book is shelved in the wrong section and you miss it, but you're almost always much faster.

The article lists five common ANN algorithms:

| Algorithm | Core idea in simple words | Analogy |
|---|---|---|
| **LSH** (Locality-Sensitive Hashing) | A **hash function** (turns an input into a short code) built so **similar items usually land in the same bucket**. Only check items in the query's bucket. | Sorting mail by postcode, then only searching your postcode's pile |
| **ANNOY** (Approximate Nearest Neighbors Oh Yeah) | Builds many **random projection trees**. Each split cuts the space with a random **hyperplane** (a flat dividing "wall"). Leaves hold the data points. It searches all trees and combines the results. Like KD-trees but **more scalable**. | Many different "20 questions" games played at once, then comparing the answers |
| **HNSW** (Hierarchical Navigable Small World) | Stacked layers of **"small world" graphs**, where any point is reachable in a few hops. Search starts at a random node in the **top (sparse) layer**, moves toward the query and **drops down a layer** when it can't get closer. The bottom layer holds all the data. | Travel: flight to the right country, then train to the city, then walk to the street |
| **FAISS** (Facebook AI Similarity Search) | Assumes distances in high dimensions roughly follow a **Gaussian** (bell-curve) distribution, so data **clusters**. Uses **vector quantization** (grouping vectors into clusters, each with a center). Search finds the right clusters roughly, then searches finely inside them. | Find the right neighborhood first, then check house by house |
| **ScaNN** (Scalable Nearest Neighbors) | Improves quantization with **anisotropic vector quantization**: it compresses vectors so that **inner products stay as close as possible to the originals**, instead of just snapping each vector to its nearest cluster center. | Compressing a photo while protecting the parts you'll actually compare |

The article includes a chart comparing MIPS algorithms by **recall@10**, the share of the true top-10 results the method actually finds (Google Blog, 2020). It also points to [ann-benchmarks.com](https://ann-benchmarks.com) for more comparisons.

## How it works: memory in an agent loop

```mermaid
flowchart LR
    U([New input]) --> E[Embed input]
    E --> S[(Vector store<br/>long-term memory)]
    S -->|ANN / MIPS: top-k<br/>relevant memories| P[Build prompt<br/>short-term memory]
    U --> P
    P --> L[LLM]
    L --> Out([Response / action])
    L -->|save important info| E2[Embed & store] --> S
```

1. A new input arrives.
2. It is **embedded** and used to **search long-term memory** for the most relevant items.
3. Those items are added to the **prompt** (short-term memory) together with the input.
4. The LLM responds or acts.
5. Important new information is **embedded and saved** back into long-term memory.

For a full working example of agent memory, see the **Generative Agents** case study in [07](07-agent-case-studies-and-challenges.md). It adds a **memory stream**, scoring by **recency, importance and relevance**, and **reflection**.

## Letting the agent manage its own memory

**MemGPT** is a research project from Berkeley. Its idea: give the LLM **tools** to save and search its own memories. LangChain's videos build a Discord chatbot this way.

**Analogy:** A good waiter remembers "nut allergy" for every visit (core) and can check an old notebook for "what did they order in March?" (recall).

| | **Core memories** | **Recall memories** |
|---|---|---|
| What | A few key facts about the user | Many details from past chats |
| Example | "Likes swimming" | "Planned a Sacramento trip for July 4" |
| Loaded | **All of them, every time** | Only the most **similar** ones, found by vector search |
| Tools | Store, or overwrite an old one | Save, search |

How one message is handled:
1. **Load** this user's memories *before* the LLM runs, so it starts with context.
2. The LLM may **search** for more, **save** something new, or use other tools.
3. It replies.

**Design tips from the videos:**
- **Don't load everything, and don't load too little.** Too many memories distract the LLM. Too few leave out the one that matters. Searching by meaning and taking the top few (one video uses 10) is the middle way.
- **Allow updates.** People change their minds. Let the agent overwrite a memory, not only add new ones.
- **Save small, stable facts.** "Is learning Python" is worth keeping, "is tired today" isn't. Put one fact in each memory, and first check that it isn't already there ([19](19-long-term-memory-agent.md), section 2, shows how).
- **Save the date** with each memory. "A trip next week" means nothing a month later.
- **Your code chooses the user, never the LLM.** Otherwise one user could reach another's memories.
- **Test it.** Run sample conversations and check that at least the expected number of memories is saved.

To build this in Python, see [15](15-langgraph-persistence-and-human-approval.md), sections 4 and 5. [19](19-long-term-memory-agent.md) builds an agent that keeps facts (semantic memory) and your instructions (procedural memory) apart.

> **Memory can also improve reasoning.** The coding-contest agent in [07](07-agent-case-studies-and-challenges.md) recalls similar *solved* problems as examples. The paper calls this **episodic** memory.

## Common mistakes & misconceptions

- **"A bigger context window means the agent has long-term memory."** No. Context is short-term: it's wiped after the call and is still limited in size.
- **"Vector search is the same as reading everything."** The article notes that retrieval's **representation power is not as strong as full attention**. The model sees only the retrieved pieces, not everything at once.
- **"ANN always finds the best match."** It is *approximate*. It trades a little accuracy for speed.
- **Mixing up the memory types.** Episodic = events, semantic = facts, procedural = skills.
- **Saving everything.** More memories make the right one harder to find. Save what will matter later.

## Key takeaways

- Memory = **acquiring, storing, retaining and retrieving** information.
- Human memory types: **sensory → short-term (~7 items, 20–30 s) → long-term (explicit: episodic/semantic; implicit: procedural)**.
- **Context awareness** needs memory of the **goal, progress and chat, environment state, tool results, user preferences and guardrails**: short-term for this session, long-term across sessions.
- In agents: sensory ≈ **embeddings**, short-term ≈ **in-context learning** (limited by the context window), long-term ≈ **external vector store**.
- **Embeddings** turn meaning into vectors. **MIPS** finds the vectors with the largest inner product with the query.
- **ANN** algorithms (**LSH, ANNOY, HNSW, FAISS, ScaNN**) trade a little accuracy for a big speedup.
- Agents can **manage their own memory** with tools: a few **core** facts always loaded, many **recall** details found by search.

## Sources

- [LLM Powered Autonomous Agents — Lilian Weng, Lil'Log (June 23, 2023)](https://lilianweng.github.io/posts/2023-06-23-agent/) — "Component Two: Memory"
- [What is Agentic AI? — CampusX, "Agentic AI using LangGraph" Video 2 (YouTube, June 27, 2025)](https://youtu.be/GWnSsjT4V68): context awareness, short- vs. long-term memory examples
- From LangChain's [LangGraph (Python)](https://www.youtube.com/playlist?list=PLfaIDFEXuae16n2TWUkKq5PgJ0w6Pkwtg) playlist (YouTube, 2024): [MemGPT Discord Agent in LangGraph Cloud](https://youtu.be/ORAecR4hXsQ) and the two semantic-search videos, [1](https://youtu.be/HfJ4h380J_U) and [2](https://youtu.be/-BKqJim5o-0). The MemGPT paper was not read directly.
- [Long Term Memory in LangGraph — CampusX (YouTube, January 2026)](https://youtu.be/KrXBcokM3Tc): the "small, stable facts" tip, from the prompts in its [code](https://github.com/campusx-official/memory-in-llms). The captions couldn't be opened.
- Referenced by the article: Google Blog, "Announcing ScaNN: Efficient Vector Similarity Search" (2020); Weaviate Blog, "Why is Vector Search so fast?" (2022). *(Not read directly.)*
