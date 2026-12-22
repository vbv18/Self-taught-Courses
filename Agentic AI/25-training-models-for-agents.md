# Training Models for Agents

> **In one line:** Prompting changes what a model is told. Training changes the model itself, so that it calls tools better or improves from past attempts.
>
> **Level:** Expert · **Read first:** [04](04-agent-tool-use.md), [10](10-reflection.md)

## The problem

Prompting has limits. The instructions and examples must fit in the context window every time, and nothing in the model changes afterwards. If an agent must call tools well by default, or learn from its own history, you can train that behavior into the model.

## Core concepts

### 1. TALM and Toolformer: teaching a model to call APIs

**TALM** (Tool Augmented Language Models) and **Toolformer** **fine-tune** a language model (train an existing model further on new examples) so it learns to call external **tool APIs** on its own.[^weng-2023-agents] (§Component Three: Tool Use)

- **How the training data is built:** the system tries **adding API calls** to training text. A call is **kept in the training data only if it improves the model's output**.[^weng-2023-agents] (§Component Three: Tool Use) For example, it might make the next words easier to predict. **[citation needed]**
- **Analogy:** A student who tries using a calculator on each homework problem and keeps the habit only where it actually helped them get the answer right.

```text
Made-up illustration:  The Eiffel Tower is 330 meters tall, about [Calculator(330 * 3.28) → 1082] 1082 feet.
           ^ kept in training data, because the API result helped produce the right number
```

### 2. Chain of Hindsight (CoH): learning from a ranked history

Reflection by prompting ([10](10-reflection.md)) leaves the model unchanged. CoH **fine-tunes** the model instead.[^weng-2023-agents] (§Self-Reflection)

- The model is shown a **sequence of its past outputs, each with feedback**, sorted from worst to best. It learns to **continue the trend** and produce an even better output.[^weng-2023-agents] (§Self-Reflection)
- Each training example contains: a prompt `x`, several answers `y_i`, a **human rating** `r_i` for each, and written **hindsight feedback** `z_i` ("this one is better because…"). They are ordered by rating, so the best comes last.[^weng-2023-agents] (§Self-Reflection)
- Training is **supervised fine-tuning** (learning from labeled examples). The loss (error to minimize) is computed only on the **final, best output**, so the model learns to produce the best answer after seeing the feedback.[^weng-2023-agents] (§Self-Reflection)
- Two extra tricks:
  - **Regularization:** the model also keeps practicing on its original pre-training data, so it doesn't forget general skills.
  - **Masking 0–5% of past tokens at random**, so the model doesn't just copy the earlier answers.[^weng-2023-agents] (§Self-Reflection)
- Training data came from WebGPT comparisons, summarization from human feedback, and a human-preference dataset.[^weng-2023-agents] (§Self-Reflection)
- **Analogy:** A student shown three graded drafts of an essay (C, then B, then A, each with the teacher's comments) learns what makes the next one an A+.

```text
[Prompt x]
Answer 1 (rated 2/5): ...   Feedback: too vague.
Answer 2 (rated 4/5): ...   Feedback: better, but missing an example.
Answer 3 (best):      ...   <- the model learns to produce this
```

### 3. Algorithm Distillation (AD): learning to learn across episodes

AD applies the CoH idea to **reinforcement learning**. An **episode** is one full run of a task. Instead of one task's improving answers, the model sees the **learning history across many episodes**: how an RL agent got better over time.[^weng-2023-agents] (§Self-Reflection)

- **Idea:** if you show a model the full **learning curve** of an RL algorithm, it can learn the *process of improving*, not just one good policy. A **policy** is the rule an agent uses to choose actions. This is done with **behavioral cloning** (copying the actions in the recorded data).[^weng-2023-agents] (§Self-Reflection)
- **Setup:** train a separate RL "source policy" for each task. During training, sample a random task and a chunk of its multi-episode history.[^weng-2023-agents] (§Self-Reflection)
- **Key finding:** you need **2–4 episodes of context** to learn a near-optimal **in-context RL** algorithm, meaning one that improves just from what's in its prompt.[^weng-2023-agents] (§Self-Reflection)
- **Results:** AD was compared with:
  - **ED (expert distillation):** copying only the expert's final, already-good behavior.
  - **The source policy (UCB):** the original algorithm whose learning history was recorded.
  - **RL²:** a stronger method used as an upper bound, because it needs **online RL** (learning while interacting live).

  AD got **close to RL²** while using only **offline RL** (learning from recorded data). It also **learned much faster** than the other baselines.[^weng-2023-agents] (§Self-Reflection)
- **Analogy:** CoH is like studying one essay's drafts. AD is like watching a whole season of a beginner's games to learn *how a player improves*, then improving the same way yourself.

### The methods compared

| Method | Type | Key idea | Needs training? |
|---|---|---|---|
| TALM, Toolformer | Tool use | Learn from text with useful API calls added | **Yes** (fine-tuning) |
| Chain of Hindsight | Reflection | Learn from a ranked history of outputs + feedback | **Yes** (fine-tuning) |
| Algorithm Distillation | Reflection | Learn from multi-episode RL learning histories | **Yes** |

## When to use it

- **Start with prompting** and in-prompt reflection ([10](10-reflection.md)). They need no training data and can change in minutes.
- **Consider training** when you have many rated examples, the task is stable and prompting has stopped helping.
- **The tradeoff:** training needs data, compute and a new round for every change. In return, the behavior no longer takes up space in the prompt.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| The model copies earlier answers instead of improving them | Feedback sequences repeat many words | Mask a few past tokens at random, as CoH does |
| The model loses general skills | It overfits to the new data | Keep practicing on the pre-training data, as CoH does |
| In-context RL doesn't appear | The history is too short | Fit 2–4 episodes in the context |
| Better prompts don't make the model itself better | Prompts don't change weights. CoH and AD do, through training | Choose the method by what must change |

## Practice

1. Write one CoH training example for a task you know: a prompt, three answers from worst to best, and feedback on each.

## Sources

> **Note:** The TALM, Toolformer, Chain of Hindsight and Algorithm Distillation papers were not read directly. Their results are cited through Weng.

[^weng-2023-agents]: Lilian Weng. "[LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)." Lil'Log, 2023-06-23. Accessed 2026-12-22.
