# Reflection: Learn From Your Own Mistakes

> **In one line:** Reflection lets an agent look back at what it did, find the errors and do better. It works best with real outside feedback.
>
> **Level:** Intermediate · **Read first:** [03](03-agent-loop.md), [09](09-planning.md)

## The problem

Real tasks need trial and error.[^weng-2023-agents] (§Self-Reflection) An agent that never checks its work repeats the same mistake, or stops with a wrong answer. As Huyen puts it, an agent can *run* without reflection, but it needs reflection to *succeed*.[^huyen-2025-agents] (§Reflection and error correction)

## Core concepts

### What self-reflection is

**Self-reflection** lets an agent **look back at what it did, spot mistakes and do better**.

**Reflection vs. error correction:** two mechanisms that work together. **Reflection** produces insights that **uncover errors**. **Error correction** fixes them.[^huyen-2025-agents] (§Reflection and error correction)

**Where reflection helps:**[^huyen-2025-agents] (§Reflection and error correction)

1. **After receiving the query:** is this request even feasible?
2. **After generating the plan:** does the plan make sense?
3. **After each execution step:** are we on the right track?
4. **After the whole plan has run:** is the task actually done?

**Who does the reflecting?**[^huyen-2025-agents] (§Reflection and error correction)

- The **same agent**, using **self-critique prompts** ("check your work").
- A **separate component**, such as a **specialized scorer**: a model that gives each outcome a concrete score.
- Another **agent** in a multi-agent setup: one agent plans and acts, another evaluates after each step or every few steps.

### Reflexion: learn from failed attempts

**Reflexion** gives the agent **dynamic memory** and **self-reflection** so it improves over several attempts ("trials") (Shinn & Labash, 2023, as cited in Weng).[^weng-2023-agents] (§Self-Reflection) Some terms:

- **Reinforcement learning (RL):** learning by trial and error from a **reward**, a score saying how well it did.
- **Binary reward:** the score is only "success" or "failure".
- **Trajectory:** the full record of one attempt (all thoughts, actions and observations).
- **Heuristic:** a simple rule of thumb for making a decision.

How it works:

1. The agent acts in the ReAct style.
2. After each action, a **heuristic** checks whether the attempt is going badly. If so, the agent may **stop and reset** to start a new trial.
3. The heuristic looks for two failure types:
   - **Inefficient planning:** the attempt takes **too long without success**.
   - **Hallucination:** a run of **identical actions that keep giving the same observation** (the agent is stuck in a loop). *Hallucination* usually means the model confidently making things up. Here it means acting on a false belief.
4. The LLM writes a **reflection** on the failure: what went wrong and what to do next time. It is taught how by **two-shot examples**, two sample pairs of (failed trajectory, ideal reflection) shown in the prompt.
5. **Up to three** reflections are kept in **working memory** and added to the prompt for the next trial.[^weng-2023-agents] (§Self-Reflection)

```mermaid
flowchart LR
    T[Try task<br/>ReAct style] --> H{Heuristic:<br/>too slow or<br/>stuck looping?}
    H -->|No, success| Done([Done])
    H -->|Yes| R[LLM writes a reflection<br/>on what went wrong]
    R --> Mem[(Keep up to 3<br/>reflections)]
    Mem --> T
```

Adapted from: [^weng-2023-agents] (§Self-Reflection)

- **Analogy:** An athlete reviewing game footage after a loss and writing down "next time, defend the left side". The note goes with them into the next game.
- **Finding:** in the AlfWorld experiments, **hallucination was a more common failure than inefficient planning**.[^weng-2023-agents] (§Self-Reflection)

**Reflexion's two modules (as described by Huyen):** reflection is split into an **evaluator** that judges the outcome and a **self-reflection module** that works out what went wrong. The authors use **"trajectory"** to mean a plan. After each evaluation and reflection, the agent proposes a **new trajectory**.[^huyen-2025-agents] (§Reflection and error correction)

**Example (coding):**[^huyen-2025-agents] (§Reflection and error correction)

1. The **evaluator** finds the generated code **fails ⅓ of the test cases**.
2. The **self-reflection module** concludes: "It failed because it didn't handle arrays where **all numbers are negative**."
3. The **actor** writes new code that handles all-negative arrays.

```python
for attempt in range(MAX_TRIES):
    code = llm(f"Write the function.\nLessons so far: {reflections}")
    result = run_tests(code)                       # evaluator
    if result.all_passed:
        break
    reflections.append(llm(f"These tests failed: {result.failures}. "
                           f"Why? What should change?"))   # self-reflection
```

### Three reflection loops, from simple to powerful

LangChain's reflection video builds three versions. The main lesson: **reflection works best when it's grounded**, meaning based on real outside feedback and not only on the model's own opinion.[^langchain-2024-reflection] (4:26–4:50)

| Loop | Where the feedback comes from | Best for |
|---|---|---|
| **1. Basic reflection** | The LLM plays a teacher and criticizes the draft | Quick wins in writing. Gains are limited. |
| **2. Reflexion** (research version) | Self-critique **plus search results** | Researched answers with sources |
| **3. LATS** | Self-critique or real tests, used as a **score** to search many attempts | Hard tasks where quality matters more than speed |

Source: [^langchain-2024-reflection] (0:56; 4:59; 10:25)

**1. Basic reflection** is the evaluator-optimizer loop ([08](08-workflow-patterns.md)), coded in [12](12-langgraph-control-flow.md), Example 4. In the demo, the "teacher" asked for citations, so the essay added some. They were probably **made up**, because nothing in the loop could check them.[^langchain-2024-reflection] (0:56–4:02)

**2. Reflexion for research.** Instead of running tests, this version looks things up:[^langchain-2024-reflection] (4:59–7:17)

1. **Draft** an answer, plus a critique (what is **missing**, what is **unnecessary**) and a few **search queries**.
2. **Run** the searches in parallel.
3. **Revise** using the critique and results, with numbered **citations**.
4. Repeat steps 2 and 3 a fixed number of times.

### LATS: search a tree of attempts

**LATS (Language Agent Tree Search)** doesn't improve a single draft. It grows a **tree** of attempts and spends more effort on promising branches.[^langchain-2024-reflection] (10:25)

- **Analogy:** Exploring a maze with friends. You try several paths, rate how promising each looks, and send more people down the best ones. Now and then you check a neglected path, in case the favorite is a dead end.

1. **Select** the most promising attempt so far.
2. **Expand:** generate several next steps from it (five in the demo).[^langchain-2024-reflection] (15:24)
3. **Reflect and score** each one. Unit tests or other real checks make better scores than opinion.[^langchain-2024-reflection] (10:52; 14:05)
4. **Backpropagate:** pass the scores up to the parent attempts, so whole branches are rated.
5. Repeat until one is solved or the tree is too deep.

```mermaid
flowchart TD
    R[First attempt<br/>score 5] --> A[Attempt A<br/>score 3]
    R --> B[Attempt B<br/>score 8]
    R --> C[Attempt C<br/>score 4]
    B --> B1[B.1<br/>score 6]
    B --> B2[B.2<br/>score 10: solved]
```

**How does it choose a branch?** Always taking the best score could trap it in a path that only *looks* good. So it adds a bonus for branches it has rarely tried. This is the balance between **exploitation** (use what works) and **exploration** (try something new):[^langchain-2024-reflection] (12:44–13:00)

```python
import math

def branch_value(average_score, visits, parent_visits, c=1.0):       # c = how curious to be
    return average_score + c * math.sqrt(math.log(parent_visits) / visits)

print(round(branch_value(0.8, visits=10, parent_visits=12), 2))      # 1.3: good, well explored
print(round(branch_value(0.6, visits=1, parent_visits=12), 2))       # 2.18: weaker but new, so try it
```

LATS is like Tree of Thoughts ([09](09-planning.md)), but its branches are **real actions with real results**.

**When reflection is too slow for users:** run it offline. The better answers it produces can become **training data** for fine-tuning a faster model.[^langchain-2024-reflection] (0:42; 19:53)

### The cost of reflection

Compared to plan generation, reflection is **fairly easy to build** and can give **surprisingly good improvements**. The downside is **latency and cost**:[^huyen-2025-agents] (§Reflection and error correction)

- Thoughts, observations and sometimes actions **use many tokens**, which raises cost and makes users wait longer, especially for tasks with many steps.[^huyen-2025-agents] (§Reflection and error correction)
- To make models follow the format, both ReAct and Reflexion put **many examples in their prompts**. That adds input-token cost and **uses up context space** that other information could have used.[^huyen-2025-agents] (§Reflection and error correction)

## How it works

The methods compared:

| Method | Type | Key idea | Needs training? |
|---|---|---|---|
| Reflexion | Reflection | Reflect on failed trials, keep up to 3 lessons | No |
| LATS | Reflection + search | Grow a tree of attempts, score them, explore the best | No |

## When to use it

- **Use basic reflection when** you want a quick gain in writing quality and can accept a small one.
- **Use Reflexion when** you can run a real check, such as tests or a search, after each attempt.
- **Use LATS when** quality matters more than speed and you can score attempts.
- **Avoid reflection when** users wait for the answer and the first draft is usually good enough. Run it offline instead.[^langchain-2024-reflection] (0:42; 19:53)

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| A polished answer that is still wrong | The model graded itself with no outside feedback[^langchain-2024-reflection] (4:26–4:50) | Use tests, search results or other real checks |
| The revision adds citations that don't exist | The critic asked for sources, and nothing could look them up[^langchain-2024-reflection] (4:02) | Add a search step and cite only its results |
| The agent repeats the same action with the same result | It is stuck on a false belief | Detect repeats, stop, write a reflection and start a new trial[^weng-2023-agents] (§Self-Reflection) |
| Lessons don't carry over to the next attempt | You built ReAct, which reasons *within* one attempt | Use Reflexion, which learns *across* attempts |
| Prompts grow long and costly | Thoughts, observations and examples use many tokens[^huyen-2025-agents] (§Reflection and error correction) | Keep at most three reflections and trim the examples |

## Playbook checklist

- [ ] Choose the **outside check** first: tests, search or a scorer.
- [ ] Decide **when** to reflect: on the query, the plan, each step or the end.
- [ ] Decide **who** reflects: the same agent, a scorer or another agent.
- [ ] Cap the attempts and the number of lessons you keep.
- [ ] Measure quality **and** latency with and without reflection. Keep it only if it pays.

## Sources

> **Note:** The Reflexion and LATS papers were not read directly. The Python sketches are ours.

[^huyen-2025-agents]: Chip Huyen. "[Agents](https://huyenchip.com/2025/01/07/agents.html)." huyenchip.com, 2025-01-07. Accessed 2026-12-22.
[^langchain-2024-reflection]: LangChain. "[Reflection Agents](https://youtu.be/v5ymBTXNqtk)." LangChain, 2024-02-21. Video.
[^weng-2023-agents]: Lilian Weng. "[LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)." Lil'Log, 2023-06-23. Accessed 2026-12-22.
