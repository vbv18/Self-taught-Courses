# Control Flow in LangGraph: Sequential, Parallel, Conditional and Iterative Graphs

> **In one line:** Write each step as a Python function, then draw arrows between the functions. The arrows alone decide whether steps run in a line, side by side, by choice or in a loop.

*Before this note:* [08 — Workflow Patterns](08-workflow-patterns.md) (the patterns you'll build here), [11 — LangChain vs. LangGraph](11-langchain-vs-langgraph.md) (why LangGraph exists) and [06 — Writing Effective Tools](06-writing-effective-tools.md) (for the last section).

## Why it matters

Chapters [08](08-workflow-patterns.md) and [09](09-planning.md) explain four basic control flows. (**Control flow** means the order in which steps run.) This chapter builds each one in working Python, then combines two of them into a chatbot that uses tools.

| Control flow | Question it answers | Pattern from [08](08-workflow-patterns.md) | Main LangGraph feature |
|---|---|---|---|
| **Sequential** | What comes next? | Prompt chaining | `add_edge` |
| **Parallel** | What can run at the same time? | Parallelization | Several edges from one node, plus a **reducer** |
| **Conditional** | Which *one* path should we take? | Routing | `add_conditional_edges` |
| **Iterative** (looping) | Is it good enough, or do we try again? | Evaluator-optimizer | A conditional edge, plus an edge going **back** |

## Core concepts

### 1. Graph, nodes and edges

A **workflow** is a series of tasks done in the right order to reach a goal. An **LLM workflow** is one where some of those tasks need an LLM. LangGraph draws the workflow as a **graph**:[^campusx-2025-concepts] (5:43; 23:00)

- A **node** is one task. Behind the scenes it's just a **Python function**. Nodes say **what** to do.[^campusx-2025-concepts] (23:00)
- An **edge** is an arrow between nodes. Edges say **when** to do it.
- `START` and `END` are **dummy nodes** that mark where the graph begins and finishes.

**Analogy:** A metro map. Stations are nodes, tracks are edges, and the map shows where you can go next.

**Before you code, draw the flow on paper.** The video's example is a website for practicing **UPSC essays** (UPSC is India's civil-services exam):[^campusx-2025-concepts] (23:38)

```mermaid
flowchart TD
    S([START]) --> T[Generate topic] --> W[Student writes essay]
    W --> C[Check clarity of thought] --> F[Final score out of 15]
    W --> D[Check depth of analysis] --> F
    W --> L[Check language] --> F
    F -.->|10 or more| OK[Congratulate] --> E([END])
    F -.->|below 10| FB[Give feedback]
    FB -.->|wants to retry| W
    FB -.->|stops| E
```

Adapted from: [^campusx-2025-concepts] (23:38)

This one graph has all four flows: steps in a **line**, three checks in **parallel**, a pass/fail **condition** and a retry **loop**.

### 2. State: the shared notebook

**State** is the data your workflow needs, which changes as the workflow runs. Every node can read it and update it.[^campusx-2025-concepts] (30:53)

**Analogy:** A shared notebook passed from desk to desk. Each person reads it, adds their part and passes it on.

You define it first, usually as a **`TypedDict`**: a Python dictionary where you declare the keys and their types. A Pydantic model (a class that checks data types) also works.[^campusx-2025-concepts] (30:53) [14](14-langgraph-state-and-messages.md) compares them.

```python
from typing import TypedDict

class EssayState(TypedDict):
    topic: str
    essay: str
    score: int
```

**How to choose the keys:** list everything the workflow receives, calculates along the way and returns at the end.

### 3. Partial updates: return only what you changed

A node receives the **whole state**. It should return a dictionary with **only the keys it changed**. This is a **partial update**, and LangGraph merges it into the state.

**Analogy:** Hand in a sticky note saying "score: 8", not a rewritten copy of the whole notebook.

```python
def grade(state: EssayState):
    return {"score": 8}          # only this key; topic and essay stay as they are
```

> The sequential video changes the state and returns all of it. That works in a straight line but **fails in parallel graphs** (Example 2). The parallel video then recommends partial updates everywhere, so this note uses them from the start.[^campusx-2025-sequential] (7:17) [^campusx-2025-parallel] (20:25–21:50)

### 4. Reducers: replace or add?

By default, a new value **replaces** the old one. Sometimes that loses data you need.[^campusx-2025-concepts] (36:07)

- **Chatbot:** the user says "My name is Nitish", then later asks "What's my name?" If each message replaces the last, the name is gone.[^campusx-2025-concepts] (39:57)
- **Essay site:** a student wants to compare attempts 1, 2 and 3. With replacement, only attempt 3 survives.

A **reducer** is a function that tells LangGraph **how to combine the old value with the update**. Each key can have its own.[^campusx-2025-concepts] (36:07)

**Analogy:** Replacing is a whiteboard you wipe before writing. Adding is a diary where each entry goes below the last.

```python
import operator
from typing import Annotated, TypedDict

class EssayHistory(TypedDict):
    essay: str                                       # default: replace
    all_essays: Annotated[list[str], operator.add]   # reducer: add to the list
```

- `Annotated[type, reducer]` attaches the reducer to the key.
- `operator.add` is the `+` sign as a function. For lists, `[8] + [7]` gives `[8, 7]`.
- So a node must return a **list**, even for one item: `{"all_essays": [essay]}`.

### 5. What happens when the graph runs

LangGraph's way of running graphs is inspired by **Google Pregel**, a system for processing very large graphs.[^campusx-2025-concepts] (45:03)

1. **Define** the state, nodes and edges.[^campusx-2025-concepts] (44:38–48:18)
2. **Compile** with `graph.compile()`. This checks the graph's structure.
3. **Invoke** with `.invoke(initial_state)`. The first node receives the state and runs.
4. **Message passing:** the node's update is merged, and the state travels along the edges to the next node or nodes.
5. **Supersteps:** the work happens in rounds. One round can hold **several nodes running in parallel**, which is why it's called a *super*step.
6. **Stop** when no node is active and no message is on its way.

In the essay graph, "write essay" is one superstep. The **three checks together** are the next one.

You never call the nodes yourself. LangGraph does it by following the edges.

> **Note:** The video says compiling catches a node that isn't connected to anything.[^campusx-2025-concepts] (46:13–46:31) Our test, LangGraph 1.3.3: it **doesn't**. The node is silently never run. Compiling does catch an edge to a node that doesn't exist, and a missing `START` edge. So **look at the drawing of your graph** too.

## How it works: the same steps every time

```mermaid
flowchart LR
    A[1. Define<br/>the state] --> B[2. Write node<br/>functions] --> C[3. Add nodes<br/>and edges] --> D[4. Compile] --> E[5. Invoke]
```

**Setup**, following the video:[^campusx-2025-sequential] (2:43)

```bash
python -m venv myenv              # a separate space for this project's libraries
myenv\Scripts\activate            # Windows. On Mac/Linux: source myenv/bin/activate
pip install langgraph langchain langchain-openai python-dotenv
```

Put `OPENAI_API_KEY=...` in a file named `.env`, and don't upload that file to GitHub. Every example below uses these imports:

```python
import operator
from typing import Annotated, Literal, TypedDict

from dotenv import load_dotenv
from langchain_openai import ChatOpenAI
from langgraph.graph import StateGraph, START, END
from pydantic import BaseModel, Field

load_dotenv()                              # reads OPENAI_API_KEY from .env
model = ChatOpenAI(model="gpt-4o-mini")    # the videos' model; any chat model works
```

**LangChain and LangGraph work together here:** LangChain supplies the model, and LangGraph runs the flow.

## Examples / hands-on

The examples are adapted from the CampusX videos and their GitHub code.[^campusx-2025-tutorials] Prompts are shortened, and all nodes use partial updates.

### Example 1. Sequential: one step after another

**Analogy:** A recipe. You can't bake the cake before mixing the batter.

**First, without an LLM: a BMI calculator.** (BMI, or body mass index, is weight divided by height squared.)[^campusx-2025-sequential] (7:17)

```mermaid
flowchart LR
    S([START]) --> A[calculate_bmi] --> B[label_bmi] --> E([END])
```

```python
class BMIState(TypedDict):
    weight_kg: float
    height_m: float
    bmi: float
    category: str

def calculate_bmi(state: BMIState):
    return {"bmi": round(state["weight_kg"] / state["height_m"] ** 2, 2)}

def label_bmi(state: BMIState):
    bmi = state["bmi"]                       # written by the previous node
    if bmi < 18.5:
        return {"category": "Underweight"}
    elif bmi < 25:
        return {"category": "Normal"}
    elif bmi < 30:
        return {"category": "Overweight"}
    return {"category": "Obese"}

graph = StateGraph(BMIState)
graph.add_node("calculate_bmi", calculate_bmi)   # (node name, function)
graph.add_node("label_bmi", label_bmi)

graph.add_edge(START, "calculate_bmi")
graph.add_edge("calculate_bmi", "label_bmi")
graph.add_edge("label_bmi", END)

workflow = graph.compile()
print(workflow.invoke({"weight_kg": 80, "height_m": 1.73}))
# {'weight_kg': 80, 'height_m': 1.73, 'bmi': 26.73, 'category': 'Overweight'}
```

You pass state **in**, and you get the final state **out**.

**To see your graph**, put `workflow` on the last line of a Jupyter cell. In a normal `.py` file, use `print(workflow.get_graph().draw_mermaid())` and paste the text into a Mermaid viewer.

**Now with an LLM: prompt chaining.** Title → outline → blog.[^campusx-2025-sequential] (36:55)

```python
class BlogState(TypedDict):
    title: str
    outline: str
    content: str

def create_outline(state: BlogState):
    prompt = f"Generate a detailed outline for a blog on the topic: {state['title']}"
    return {"outline": model.invoke(prompt).content}     # .content = just the text

def create_blog(state: BlogState):
    prompt = (f"Write a detailed blog titled '{state['title']}' "
              f"using this outline:\n{state['outline']}")
    return {"content": model.invoke(prompt).content}

graph = StateGraph(BlogState)
graph.add_node("create_outline", create_outline)
graph.add_node("create_blog", create_blog)
graph.add_edge(START, "create_outline")
graph.add_edge("create_outline", "create_blog")
graph.add_edge("create_blog", END)

result = graph.compile().invoke({"title": "Rise of AI in India"})
print(result["outline"])      # the middle step is still available
print(result["content"])
```

**A benefit of state:** the final result includes the **outline**, not only the blog. A simple LangChain chain would return just the last output.[^campusx-2025-sequential] (36:55)

> **Note:** For one straight line, LangGraph is **overkill**. It's worth learning here because the next three flows use the same steps.

### Example 2. Parallel: several steps at once

**Analogy:** Three cooks make the starter, main course and dessert at the same time. The waiter serves when all three are ready.

**When can steps run in parallel?** When none of them needs another's result. A cricket batter's three statistics all come from the same inputs, so they can.[^campusx-2025-parallel] (2:27)

```mermaid
flowchart LR
    S([START]) --> A[calculate_sr] --> M[summary]
    S --> B[calculate_bpb] --> M
    S --> C[calculate_boundary_percent] --> M
    M --> E([END])
```

```python
class BatsmanState(TypedDict):
    runs: int
    balls: int
    fours: int
    sixes: int
    sr: float                  # strike rate: runs per 100 balls
    bpb: float                 # balls per boundary (a boundary is a four or a six)
    boundary_percent: float    # share of runs that came from boundaries
    summary: str

def calculate_sr(state: BatsmanState):
    return {"sr": state["runs"] / state["balls"] * 100}

def calculate_bpb(state: BatsmanState):
    return {"bpb": state["balls"] / (state["fours"] + state["sixes"])}

def calculate_boundary_percent(state: BatsmanState):
    boundary_runs = state["fours"] * 4 + state["sixes"] * 6
    return {"boundary_percent": boundary_runs / state["runs"] * 100}

def summary(state: BatsmanState):
    return {"summary": f"Strike rate {state['sr']}, balls per boundary {state['bpb']}, "
                       f"boundary percent {state['boundary_percent']}"}

graph = StateGraph(BatsmanState)
graph.add_node("summary", summary)
for name, function in [("calculate_sr", calculate_sr), ("calculate_bpb", calculate_bpb),
                       ("calculate_boundary_percent", calculate_boundary_percent)]:
    graph.add_node(name, function)
    graph.add_edge(START, name)          # fan-out: START leads to all three
    graph.add_edge(name, "summary")      # fan-in: all three lead to summary
graph.add_edge("summary", END)

result = graph.compile().invoke({"runs": 100, "balls": 50, "fours": 6, "sixes": 4})
print(result["summary"])
# Strike rate 200.0, balls per boundary 5.0, boundary percent 48.0
```

There's **no special "parallel" command**. Several edges leaving one node are enough. (**Fan-out** means splitting into branches. **Fan-in** means joining them again.)

**The classic error.** If each node returns the **whole state**, you get:[^campusx-2025-parallel] (17:18)

```text
InvalidUpdateError: At key 'runs': Can receive only one value per step.
```

**Why?** No node changed `runs`, but all three sent it back. LangGraph sees three updates to one key at the same moment and can't tell which is right. **Fix:** return only the keys you calculated.[^campusx-2025-parallel] (20:25)

**Now with LLMs: the essay grader.** Three LLM calls judge one essay on different points. It needs two more ideas:[^campusx-2025-parallel] (24:16)

1. **Structured output.** You need a number to calculate an average. Asked in plain text, an LLM may sometimes write "seven" instead of `7`. A schema fixes the format ([00](00-how-llms-work.md), section 10).[^campusx-2025-parallel] (24:16)
2. **A reducer.** Three nodes write to the same `individual_scores` list at the same moment.[^campusx-2025-parallel] (29:18)

```python
class Evaluation(BaseModel):
    feedback: str = Field(description="Detailed feedback for the essay")
    score: int = Field(description="Score out of 10", ge=0, le=10)   # from 0 to 10

evaluator = model.with_structured_output(Evaluation)    # always returns an Evaluation

class UPSCState(TypedDict):
    essay: str
    language_feedback: str
    analysis_feedback: str
    clarity_feedback: str
    individual_scores: Annotated[list[int], operator.add]   # merges parallel writes
    overall_feedback: str
    avg_score: float

def evaluate(aspect: str, essay: str) -> Evaluation:
    return evaluator.invoke(f"Evaluate the {aspect} of this essay. Give feedback "
                            f"and a score out of 10.\n{essay}")

def evaluate_language(state: UPSCState):
    out = evaluate("language quality", state["essay"])
    return {"language_feedback": out.feedback, "individual_scores": [out.score]}

def evaluate_analysis(state: UPSCState):
    out = evaluate("depth of analysis", state["essay"])
    return {"analysis_feedback": out.feedback, "individual_scores": [out.score]}

def evaluate_thought(state: UPSCState):
    out = evaluate("clarity of thought", state["essay"])
    return {"clarity_feedback": out.feedback, "individual_scores": [out.score]}

def final_evaluation(state: UPSCState):
    prompt = ("Summarize this feedback:\n"
              f"Language: {state['language_feedback']}\n"
              f"Analysis: {state['analysis_feedback']}\n"
              f"Clarity: {state['clarity_feedback']}")
    scores = state["individual_scores"]
    return {"overall_feedback": model.invoke(prompt).content,   # normal model: plain text
            "avg_score": sum(scores) / len(scores)}             # plain Python does the math

graph = StateGraph(UPSCState)
graph.add_node("final_evaluation", final_evaluation)
for function in (evaluate_language, evaluate_analysis, evaluate_thought):
    graph.add_node(function.__name__, function)
    graph.add_edge(START, function.__name__)
    graph.add_edge(function.__name__, "final_evaluation")
graph.add_edge("final_evaluation", END)

result = graph.compile().invoke({"essay": "India in the Age of AI ..."})
print(result["individual_scores"], result["avg_score"])
```

How the scores merge: `[8] + [7] + [6]` → `[8, 7, 6]`.

> **Note:** Our test, LangGraph 1.3.3:
> - Without the reducer, this graph doesn't quietly lose scores. It stops with the same `InvalidUpdateError`.
> - The order of the merged list may not match the order of your edges. An average doesn't care. If you need to know **which score is which**, store each in its own key.

**When one branch is longer than another.** Say one branch has a single node `c`, and the other has two, `b` then `b2`. Both lead to `d`. Pass the last nodes as a **list**, so that `d` waits for all of them:[^langchain-2026-academy] (module-4)

```python
class StepsState(TypedDict):
    steps: Annotated[list[str], operator.add]

graph = StateGraph(StepsState)
for name in ("b", "b2", "c", "d"):
    graph.add_node(name, lambda state, name=name: {"steps": [name]})
graph.add_edge(START, "b")
graph.add_edge(START, "c")
graph.add_edge("b", "b2")
graph.add_edge(["b2", "c"], "d")        # wait for BOTH
graph.add_edge("d", END)

print(graph.compile().invoke({"steps": []}))      # {'steps': ['b', 'c', 'b2', 'd']}
```

> **Note:** Our test, LangGraph 1.3.3: with two separate edges (`b2 → d` and `c → d`), `d` runs **twice**: once after `c`, and again after `b2`.

If you don't know the number of branches in advance, use `Send` ([14](14-langgraph-state-and-messages.md), section 7).

### Example 3. Conditional: choose one path

**Analogy:** A fork in the road. A parallel graph sends cars down every road. A conditional graph reads the sign and takes **one**. It's the **if-else** of workflows.[^campusx-2025-conditional] (2:41)

**Without an LLM: solve a quadratic equation**, ax² + bx + c = 0.[^campusx-2025-conditional] (4:38) First calculate the **discriminant**, b² − 4ac. It tells you what kind of answers (**roots**) exist:

| Discriminant | Result |
|---|---|
| Above 0 | Two different real roots |
| Equal to 0 | One repeated root |
| Below 0 | No real roots |

```mermaid
flowchart LR
    S([START]) --> Q[show_equation] --> D[calculate_discriminant]
    D -.->|above 0| R[real_roots] --> E([END])
    D -.->|equals 0| P[repeated_roots] --> E
    D -.->|below 0| N[no_real_roots] --> E
```

Dotted arrows are **conditional edges**: only one is followed on each run.

```python
class QuadState(TypedDict):
    a: int                     # must not be 0
    b: int
    c: int
    equation: str
    discriminant: float
    result: str

def show_equation(state: QuadState):
    return {"equation": f"{state['a']}x² {state['b']:+}x {state['c']:+}"}   # :+ shows the sign

def calculate_discriminant(state: QuadState):
    return {"discriminant": state["b"] ** 2 - 4 * state["a"] * state["c"]}

def real_roots(state: QuadState):
    root_d = state["discriminant"] ** 0.5
    r1 = (-state["b"] + root_d) / (2 * state["a"])
    r2 = (-state["b"] - root_d) / (2 * state["a"])
    return {"result": f"The roots are {r1} and {r2}"}

def repeated_roots(state: QuadState):
    return {"result": f"The only (repeated) root is {-state['b'] / (2 * state['a'])}"}

def no_real_roots(state: QuadState):
    return {"result": "No real roots"}

# The router: NOT a node. It reads the state and returns the NAME of the next node.
def check_condition(state: QuadState) -> Literal["real_roots", "repeated_roots", "no_real_roots"]:
    if state["discriminant"] > 0:
        return "real_roots"
    elif state["discriminant"] == 0:
        return "repeated_roots"
    return "no_real_roots"

graph = StateGraph(QuadState)
graph.add_node("show_equation", show_equation)
graph.add_node("calculate_discriminant", calculate_discriminant)
graph.add_node("real_roots", real_roots)
graph.add_node("repeated_roots", repeated_roots)
graph.add_node("no_real_roots", no_real_roots)

graph.add_edge(START, "show_equation")
graph.add_edge("show_equation", "calculate_discriminant")
graph.add_conditional_edges("calculate_discriminant", check_condition)   # the branch
graph.add_edge("real_roots", END)
graph.add_edge("repeated_roots", END)
graph.add_edge("no_real_roots", END)

workflow = graph.compile()
print(workflow.invoke({"a": 4, "b": -5, "c": -4})["equation"])   # 4x² -5x -4
print(workflow.invoke({"a": 2, "b": 4, "c": 2})["result"])       # The only (repeated) root is -1.0
print(workflow.invoke({"a": 2, "b": 4, "c": 4})["result"])       # No real roots
```

**The recipe for a branch:**
1. Write a **router function** that takes the state and returns the next node's name.
2. List the possible names in its return type with **`Literal`** (a type that allows only the listed values). LangGraph uses this to draw the right arrows.
3. Connect it with `add_conditional_edges(from_node, router)`.

LangGraph has a second way to branch, called `Command`. The video mentions it but leaves it for later.[^campusx-2025-conditional] (24:05) [14](14-langgraph-state-and-messages.md) covers it.

**Now with an LLM: reply to a customer review.** A happy customer gets a thank-you. An unhappy one gets a **diagnosis** first, so the reply fits the problem.[^campusx-2025-conditional] (24:20)

```mermaid
flowchart LR
    S([START]) --> F[find_sentiment]
    F -.->|positive| P[positive_response] --> E([END])
    F -.->|negative| D[run_diagnosis] --> N[negative_response] --> E
```

```python
class Sentiment(BaseModel):
    sentiment: Literal["positive", "negative"] = Field(description="Sentiment of the review")

class Diagnosis(BaseModel):
    issue_type: Literal["UX", "Performance", "Bug", "Support", "Other"] = Field(
        description="The category of issue mentioned in the review")
    tone: Literal["angry", "frustrated", "disappointed", "calm"] = Field(
        description="The emotional tone expressed by the user")
    urgency: Literal["low", "medium", "high"] = Field(
        description="How urgent or critical the issue appears to be")

sentiment_model = model.with_structured_output(Sentiment)
diagnosis_model = model.with_structured_output(Diagnosis)

class ReviewState(TypedDict):
    review: str
    sentiment: Literal["positive", "negative"]
    diagnosis: dict
    response: str

def find_sentiment(state: ReviewState):
    out = sentiment_model.invoke(f"Find the sentiment of this review:\n{state['review']}")
    return {"sentiment": out.sentiment}

def check_sentiment(state: ReviewState) -> Literal["positive_response", "run_diagnosis"]:
    return "positive_response" if state["sentiment"] == "positive" else "run_diagnosis"

def positive_response(state: ReviewState):
    prompt = f"Write a warm thank-you message for this review:\n{state['review']}"
    return {"response": model.invoke(prompt).content}

def run_diagnosis(state: ReviewState):
    out = diagnosis_model.invoke(f"Diagnose this negative review:\n{state['review']}")
    return {"diagnosis": out.model_dump()}         # Pydantic object -> plain dict

def negative_response(state: ReviewState):
    d = state["diagnosis"]
    prompt = (f"You are a support assistant. The user had a '{d['issue_type']}' issue, "
              f"sounded '{d['tone']}' and the urgency is '{d['urgency']}'. "
              f"Write an empathetic, helpful resolution message.")
    return {"response": model.invoke(prompt).content}

graph = StateGraph(ReviewState)
for function in (find_sentiment, positive_response, run_diagnosis, negative_response):
    graph.add_node(function.__name__, function)

graph.add_edge(START, "find_sentiment")
graph.add_conditional_edges("find_sentiment", check_sentiment)
graph.add_edge("positive_response", END)
graph.add_edge("run_diagnosis", "negative_response")
graph.add_edge("negative_response", END)

result = graph.compile().invoke({"review": "I've been trying to log in for over an hour. "
                                           "The app keeps freezing. This bug is unacceptable."})
print(result["diagnosis"])
# In the video's run: {'issue_type': 'Bug', 'tone': 'frustrated', 'urgency': 'high'}
```

**The design idea to copy:** the LLM **classifies**, and plain Python **chooses the path**. Because `Literal` allows only two sentiments, the router never has to understand a sentence like "I think it's mostly negative".

### Example 4. Iterative: repeat until it's good enough

**Analogy:** A writer and a strict editor. Draft, critique, rewrite, and again, until the editor is happy **or the deadline arrives**.

**The problem:** an LLM's first draft of a social media post is often dull. So generate it, judge it and improve it in a loop.[^campusx-2025-iterative]

```mermaid
flowchart LR
    S([START]) --> G[generate] --> V[evaluate]
    V -.->|approved, or limit reached| E([END])
    V -.->|needs_improvement| O[optimize]
    O --> V
```

```python
class TweetEvaluation(BaseModel):
    evaluation: Literal["approved", "needs_improvement"]
    feedback: str = Field(description="Strengths and weaknesses of the tweet")

tweet_evaluator = model.with_structured_output(TweetEvaluation)

class TweetState(TypedDict):
    topic: str
    tweet: str
    evaluation: Literal["approved", "needs_improvement"]
    feedback: str
    iteration: int
    max_iteration: int                                       # the safety limit
    tweet_history: Annotated[list[str], operator.add]        # keeps every draft
    feedback_history: Annotated[list[str], operator.add]

def generate(state: TweetState):
    tweet = model.invoke(f"Write a short, original, funny tweet about {state['topic']}. "
                         f"No question-answer format. Max 280 characters.").content
    return {"tweet": tweet, "tweet_history": [tweet]}

def evaluate_tweet(state: TweetState):
    out = tweet_evaluator.invoke(
        "You are a ruthless Twitter critic. Judge this tweet on originality, humor, "
        "punchiness, virality and format. Reject it if it uses question-answer format "
        f"or is over 280 characters.\nTweet: {state['tweet']}")
    return {"evaluation": out.evaluation, "feedback": out.feedback,
            "feedback_history": [out.feedback]}

def optimize(state: TweetState):
    tweet = model.invoke(f"Improve this tweet about {state['topic']}.\n"
                         f"Tweet: {state['tweet']}\nFeedback: {state['feedback']}").content
    return {"tweet": tweet, "tweet_history": [tweet],
            "iteration": state["iteration"] + 1}             # count every round

def route_evaluation(state: TweetState) -> Literal["stop", "retry"]:
    if state["evaluation"] == "approved" or state["iteration"] >= state["max_iteration"]:
        return "stop"
    return "retry"

graph = StateGraph(TweetState)
graph.add_node("generate", generate)
graph.add_node("evaluate", evaluate_tweet)
graph.add_node("optimize", optimize)

graph.add_edge(START, "generate")
graph.add_edge("generate", "evaluate")
graph.add_conditional_edges("evaluate", route_evaluation,
                            {"stop": END, "retry": "optimize"})   # answer -> next node
graph.add_edge("optimize", "evaluate")                            # this edge makes the loop

result = graph.compile().invoke({"topic": "Indian Railways", "iteration": 1, "max_iteration": 5})
for draft in result["tweet_history"]:
    print("-", draft)
print(result["evaluation"])      # check this: it may have stopped at the limit
```

**What's new:**
- **There's no loop command.** A loop is a conditional edge plus a normal edge going **back**.
- **The path map.** The third argument, `{"stop": END, "retry": "optimize"}`, translates the router's answer into a node. The router can then return words that describe the *decision*, not node names.
- **Two ways to stop.** "Approved" is the goal. `max_iteration` is the safety net. A strict evaluator and a weak writer could otherwise go around **forever**.[^campusx-2025-iterative] (12:28–13:03)
- **History.** `tweet` is replaced each round. `tweet_history` uses a reducer to keep every draft.

**Good practice from the video:**[^campusx-2025-iterative] (5:45–8:25)
- Use a **different model for each role**: a strong writer to generate, a careful judge to evaluate. The demo uses similar models only to keep things simple.
- **Spell out the evaluation criteria.** The clearer they are, the better the final result.
- In a real product, add a **human approval** step before posting ([21](21-guardrails-and-human-oversight.md)).

> **Note:** We changed two small things from the video's code.[^campusx-2025-iterative] Its router returns `"approved"` even when it stops at the limit, which hides a rejected tweet. Here it returns `stop`/`retry`, and you check `evaluation` at the end.
>
> Our test, LangGraph 1.3.3: LangGraph has its own emergency limit, but a runaway loop only hit it after about **10,000 steps**. With paid LLM calls, that's far too late. Always set your own.

### Example 5. Putting it together: a chatbot that uses tools

A chatbot can talk but can't *do* anything. **Tools** (functions the LLM may ask to run) fix that. The video adds three: a **calculator**, **web search** and a **stock price** lookup.[^campusx-2025-tools] (2:59; 15:24–15:40) The graph is just a **condition** plus a **loop**.

```mermaid
flowchart LR
    S([START]) --> C[chat_node<br/>LLM that knows the tools]
    C -.->|asks for a tool| T[tools<br/>ToolNode]
    C -.->|normal answer| E([END])
    T --> C
```

LangGraph gives you two ready-made parts:

| Part | Job | Analogy |
|---|---|---|
| **`ToolNode`** | A node that holds all your tools. It reads the LLM's request (tool name and inputs), runs the right tool and returns the result. | The workshop |
| **`tools_condition`** | A router. If the LLM asked for a tool, go to `"tools"`. If not, go to `END`. | The sign on the door |

Source: [^campusx-2025-tools] (11:15)

**The LLM doesn't run the tool.** It only writes a request, such as "call `calculator` with 2, 3 and mul". `ToolNode` does the running.[^campusx-2025-tools] (11:15)

```python
from langchain_core.messages import BaseMessage, HumanMessage
from langchain_core.tools import tool
from langgraph.graph.message import add_messages
from langgraph.prebuilt import ToolNode, tools_condition

@tool
def calculator(first_num: float, second_num: float,
               operation: Literal["add", "sub", "mul", "div"]) -> dict:
    """Do one arithmetic operation on two numbers.

    For 'sub' and 'div', first_num comes first: first_num - second_num.
    """
    if operation == "div" and second_num == 0:
        return {"error": "Cannot divide by zero. Use a second_num other than 0."}
    results = {"add": lambda: first_num + second_num, "sub": lambda: first_num - second_num,
               "mul": lambda: first_num * second_num, "div": lambda: first_num / second_num}
    return {"result": results[operation]()}

@tool
def get_stock_price(symbol: str) -> dict:
    """Get the latest price of one stock in US dollars.

    symbol is the ticker, e.g. 'AAPL' for Apple. It is not the company name.
    """
    prices = {"AAPL": 227.76, "TSLA": 323.0}      # fake data, so you can run it offline
    if symbol not in prices:
        return {"error": f"Unknown symbol '{symbol}'. Use a ticker such as 'AAPL'."}
    return {"symbol": symbol, "price_usd": prices[symbol]}

tools = [calculator, get_stock_price]
llm_with_tools = model.bind_tools(tools)          # tell the LLM which tools exist

class ChatState(TypedDict):
    messages: Annotated[list[BaseMessage], add_messages]   # reducer made for chat messages

def chat_node(state: ChatState):
    return {"messages": [llm_with_tools.invoke(state["messages"])]}

graph = StateGraph(ChatState)
graph.add_node("chat_node", chat_node)
graph.add_node("tools", ToolNode(tools))          # must be called "tools" (see below)
graph.add_edge(START, "chat_node")
graph.add_conditional_edges("chat_node", tools_condition)
graph.add_edge("tools", "chat_node")              # back to the LLM, NOT to END

chatbot = graph.compile()
question = "What is Apple's stock price, and how much would 50 shares cost?"
result = chatbot.invoke({"messages": [HumanMessage(question)]})
print(result["messages"][-1].content)
```

The tools follow the rules from [06](06-writing-effective-tools.md), which explains **why** these names, types and messages are clear. In the video, the stock tool calls the **Alpha Vantage** API (you need your own free key), and search uses LangChain's ready-made `DuckDuckGoSearchRun`.[^campusx-2025-tools] (2:59; 15:40)

**Why must `tools` go back to `chat_node`?** The video first connects `tools` to `END`. Two things go wrong:[^campusx-2025-tools]

1. **Raw output.** The user sees technical JSON instead of "Apple's stock price is $227.76".
2. **No multi-step tasks.** "Find the price, then multiply by 50" needs two tools, one after the other. The graph ends after the first.

With the edge going back, the LLM sees the result and chooses its next step:

| Step | Node | What happens |
|---|---|---|
| 1 | `chat_node` | Asks for `get_stock_price("AAPL")` |
| 2 | `tools` | Returns `227.76` |
| 3 | `chat_node` | Now asks for `calculator(227.76, 50, "mul")` |
| 4 | `tools` | Returns `11388.0` |
| 5 | `chat_node` | Has everything, so it writes the final answer → `END` |

This is the **agent loop** from [03](03-agent-loop.md). You drew the graph, but the **LLM decides** at run time how many rounds to make and which tool to use.

**Practical tips** from the video:[^campusx-2025-tools]
- **Trace it.** In **LangSmith** (a tool that records each step) you can see every LLM call, tool call and `tools_condition` decision.
- **In a chat app, filter the messages.** The video's app first showed raw tool output to the user. The fix was to display only `AIMessage` objects (written by the LLM), not `ToolMessage` objects (written by tools).[^campusx-2025-tools] (30:34)
- **Show which tool is running**, so the user knows what the wait is for.

> **Note:** Our test, LangGraph 1.3.3:
> - Name the node **exactly `"tools"`**. That's the name `tools_condition` returns. Any other name gives an "unknown target" error.
> - If the LLM sends a wrong input or an unknown tool name, `ToolNode` returns a readable error, so the LLM can **try again**. But if **your own code** crashes inside a tool, the whole graph stops. Catch expected problems and return a clear error message.

### Customizing the tool loop: four small changes

Because you drew the loop yourself, you can change it. LangChain's videos show these four.[^langchain-2024-force] [^langchain-2024-direct] [^langchain-2024-format] [^langchain-2024-steps] Each one is a small edit to Example 5.

**Analogy:** Example 5 is a standard kitchen. Here you move one shelf or add one door. You don't build a new house.

| You want to... | Change |
|---|---|
| Always use a certain tool **first** | Add a first node that writes the tool request itself |
| Show a tool's result **directly**, with no LLM rewriting it | Add a second tool node that goes to `END` |
| Get the final answer in a **fixed format** | Give the LLM a "response" schema as an extra tool |
| Control **what the LLM sees** | Shorten the messages before the call |

**1. Force a tool first.** Useful when every question needs a search anyway. This node makes the request **without an LLM call**, so it's fast and free:[^langchain-2024-force] (0:00; 2:18)

```python
from langchain_core.messages import AIMessage

@tool
def search(query: str) -> str:
    """Search the web."""
    return f"Results for: {query}"                # fake search, so you can run it offline

def first_step(state: ChatState):
    question = state["messages"][-1].content
    request = {"name": "search", "args": {"query": question}, "id": "first-search"}
    return {"messages": [AIMessage(content="", tool_calls=[request])]}   # looks like an LLM reply

search_llm = model.bind_tools([search])

def search_chat(state: ChatState):
    return {"messages": [search_llm.invoke(state["messages"])]}

graph = StateGraph(ChatState)
graph.add_node("first_step", first_step)
graph.add_node("chat_node", search_chat)
graph.add_node("tools", ToolNode([search]))
graph.add_edge(START, "first_step")               # new entry point
graph.add_edge("first_step", "tools")             # always
graph.add_conditional_edges("chat_node", tools_condition)
graph.add_edge("tools", "chat_node")
search_first = graph.compile()
```

**2 and 3. Two more exits from the loop.** Here the LLM can set `return_direct` to skip its own summary, or call `WeatherReport` to answer in a fixed format:[^langchain-2024-direct] (0:18–0:42) [^langchain-2024-format] (0:49–1:46)

```python
class WeatherReport(BaseModel):
    """Give the final answer to the user in this format."""
    temperature: float
    notes: str

@tool
def lookup(query: str, return_direct: bool = False) -> str:
    """Look something up. Set return_direct=True if the user wants the raw result."""
    return f"Raw result for: {query}"             # return_direct is only a signal for the router

format_llm = model.bind_tools([lookup, WeatherReport])

def format_chat(state: ChatState):
    return {"messages": [format_llm.invoke(state["messages"])]}

def route(state: ChatState) -> Literal["tools", "final_tools", "__end__"]:   # "__end__" is END
    calls = state["messages"][-1].tool_calls
    if not calls or calls[0]["name"] == "WeatherReport":
        return "__end__"                          # plain answer, or the finished report
    return "final_tools" if calls[0]["args"].get("return_direct") else "tools"

graph = StateGraph(ChatState)
graph.add_node("chat_node", format_chat)
graph.add_node("tools", ToolNode([lookup]))
graph.add_node("final_tools", ToolNode([lookup]))  # same tool, different exit
graph.add_edge(START, "chat_node")
graph.add_conditional_edges("chat_node", route)
graph.add_edge("tools", "chat_node")               # normal: back to the LLM
graph.add_edge("final_tools", END)                 # direct: straight to the user
flexible = graph.compile()
```

The report is in `result["messages"][-1].tool_calls[0]["args"]`. If a tool should **always** return directly, you don't need this: use `@tool(return_direct=True)` with LangChain's ready-made agent.[^langchain-2024-direct] (1:12)

**4. Choose what the LLM sees.** A long chat costs more and can distract the model.[^langchain-2024-steps] (0:50–1:13) Filter the messages inside the node. The state still keeps everything:

```python
from langchain_core.messages import trim_messages

def short_memory_chat(state: ChatState):
    recent = trim_messages(state["messages"], max_tokens=20, token_counter=len,   # len = count messages
                           strategy="last", start_on="human", include_system=True)
    return {"messages": [llm_with_tools.invoke(recent)]}
```

You could also delete old messages, or summarize them instead of dropping them. [14](14-langgraph-state-and-messages.md) shows how.

> **Note:** Our test, langchain-core 1.9.5: `start_on="human"` stops the cut from landing between a tool request and its result. But if one question leads to more messages than the limit, the **question itself is cut** and the LLM gets almost nothing. Set the limit well above your longest tool loop.

> **Note:** The early-2024 videos rebuild LangChain's `AgentExecutor`, a ready-made loop that was hard to customize. That's a main reason LangGraph was made.[^langchain-2024-intro] (0:50–1:58) [^langchain-2024-executor] They use `ToolExecutor`[^langchain-2024-chatexecutor] (1:24) and `set_entry_point("x")` (the same as `add_edge(START, "x")`). Newer versions use `ToolNode` instead, and `create_agent` from `langchain.agents` for a ready-made loop. **[citation needed]**

### Try it yourself

1. **Homework from the sequential video:** add a third node, `evaluate_blog`, that gives the blog a whole-number score based on its outline. Which key must you add to the state?[^campusx-2025-sequential] (48:13)
2. **Extend it:** if that score is below 7, go back to `create_blog`. Which two things must you add so it can't loop forever?
3. **Homework from the tools video:** add a tool of your own to the chatbot.[^campusx-2025-tools]

<details>
<summary>Hints</summary>

1. Add `score: int`. Use structured output, so you always get a number.
2. A counter that goes up each round, and a limit that the router checks.
3. Write it with `@tool`, add it to `tools`, and use the checklist in [06](06-writing-effective-tools.md).

</details>

## Choosing the right control flow

```mermaid
flowchart TD
    Q1{Does step B need<br/>step A's result?} -->|No| P[Parallel]
    Q1 -->|Yes| Q2{Does the result decide<br/>which step comes next?}
    Q2 -->|No| S[Sequential]
    Q2 -->|Yes| Q3{Could it go back to<br/>an earlier step?}
    Q3 -->|No| C[Conditional]
    Q3 -->|Yes| I[Iterative + a limit]
```

Real workflows **mix** them, like the essay site in section 1.

## Common mistakes & misconceptions

- **Returning the whole state from parallel nodes.** You get `InvalidUpdateError`. Return only the changed keys.
- **Returning the whole state when a key has a reducer.** With `operator.add`, the old list is added to itself, so items appear **twice**. This happens even in a sequential graph.
- **Returning a single item where the reducer expects a list.** Write `[score]`, not `score`.
- **Confusing parallel with conditional.** Both drawings have branches. Parallel takes **all** of them, and conditional takes **one**.
- **Adding the router as a node.** It's only a function that you pass to `add_conditional_edges`.
- **Looping without a limit.** Always count the rounds and stop.
- **Connecting `tools` to `END`.** The user sees raw output, and multi-step tasks fail.
- **Putting API keys in the code.** Anyone who sees the code can use them. Keep them in `.env`.
- **Using LangGraph for a single LLM call.** `model.invoke(prompt)` is enough.

## Key takeaways

- **Nodes** are Python functions (**what** to do). **Edges** are arrows (**when** to do it). **State** is the shared data.
- Every graph is built the same way: **state → nodes → edges → compile → invoke**.
- **Sequential:** `add_edge`. **Parallel:** several edges from one node. **Conditional:** `add_conditional_edges` with a router. **Iterative:** a conditional edge plus an edge back.
- Return **partial updates** everywhere. They work in every kind of graph.
- A **reducer** adds to a key instead of replacing it. You need one when parallel nodes write the same key, or to keep history.
- Let the LLM **classify** with structured output, and let plain Python **choose the path**.
- Every loop needs **a goal and a limit**.
- A tool-using agent is a **condition plus a loop**: `chat_node` ⇄ `ToolNode`, with `tools_condition` deciding when to stop.
- You can **customize that loop**: force a first tool, return a result directly, fix the answer format, or trim the messages.
- *Next:* [13](13-langgraph-persistence-and-human-approval.md) gives this chatbot a memory and an approval step. [14](14-langgraph-state-and-messages.md) goes deeper into the state.

## Sources

> **Note:** The CampusX videos were read from auto-generated captions (Hindi, English and Bengali) and checked against the GitHub code. The tests marked "Our test" were small runs in December 2026.

[^campusx-2025-concepts]: CampusX. "[LangGraph Core Concepts \| Agentic AI using LangGraph \| Video 4 \| CampusX](https://youtu.be/D5KhiCDM9XQ)." CampusX, 2025-07-09. Video.
[^campusx-2025-conditional]: CampusX. "[Conditional Workflows in LangGraph \| Agentic AI using LangGraph \| Video 7 \| CampusX](https://youtu.be/I-dvZqTz-Wc)." CampusX, 2025-07-16. Video.
[^campusx-2025-iterative]: CampusX. "[Iterative Workflows in LangGraph \| Agentic AI using LangGraph \| Video 8 \| CampusX](https://youtu.be/7CbSqrovcsE)." CampusX, 2025-07-21. Video.
[^campusx-2025-parallel]: CampusX. "[Parallel Workflows in LangGraph \| Agentic AI using LangGraph \| Video 6 \| CampusX](https://youtu.be/O6ryuSpqdOw)." CampusX, 2025-07-14. Video.
[^campusx-2025-sequential]: CampusX. "[Sequential Workflows in LangGraph \| Agentic AI using LangGraph \| Video 5 \| CampusX](https://youtu.be/bAWujyAl1Kk)." CampusX, 2025-07-11. Video.
[^campusx-2025-tools]: CampusX. "[Tools in LangGraph \| Agentic AI using LangGraph \| CampusX](https://youtu.be/_UuUigoM9MA)." CampusX, 2025-08-24. Video.
[^campusx-2025-tutorials]: CampusX. "[langgraph-tutorials](https://github.com/campusx-official/langgraph-tutorials)." Commit d700de2, 2025-12-16.
[^langchain-2024-chatexecutor]: LangChain. "[LangGraph: Chat Agent Executor](https://youtu.be/Un-88uJKdiU)." LangChain, 2024-01-17. Video.
[^langchain-2024-direct]: LangChain. "[LangGraph: Dynamically Returning a Tool Output Directly](https://youtu.be/rabXcLaAlqE)." LangChain, 2024-01-17. Video.
[^langchain-2024-executor]: LangChain. "[LangGraph: Agent Executor](https://youtu.be/9dXp5q3OFdQ)." LangChain, 2024-01-17. Video.
[^langchain-2024-force]: LangChain. "[LangGraph: Force-Calling a Tool](https://youtu.be/o5Hw9V5ntxw)." LangChain, 2024-01-17. Video.
[^langchain-2024-format]: LangChain. "[LangGraph: Respond in a Specific Format](https://youtu.be/P1aDaYkZzNg)." LangChain, 2024-01-17. Video.
[^langchain-2024-intro]: LangChain. "[LangGraph: Intro](https://youtu.be/5h-JBkySK34)." LangChain, 2024-01-17. Video.
[^langchain-2024-steps]: LangChain. "[LangGraph: Managing Agent Steps](https://youtu.be/xJ6ipunO16E)." LangChain, 2024-01-17. Video.
[^langchain-2026-academy]: LangChain. "[langchain-academy](https://github.com/langchain-ai/langchain-academy)." Commit c91e13b, 2026-11-24.
