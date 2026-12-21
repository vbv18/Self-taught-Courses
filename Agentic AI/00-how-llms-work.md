# How LLMs Work: Tokens, Next-Token Prediction and Chat Templates

> **In one line:** An LLM is **a neural network, typically a transformer, pretrained with self-supervision to predict the next token**, then post-trained to follow instructions. A chat is **one long formatted token sequence** (system prompt, user turns, assistant turns). The model extends it one token at a time, conditioning each token on everything before it in the context.

*This is the starting note.* Every other note assumes you know what an LLM is. This one explains it from scratch. *Next:* [01 — Workflows vs. Agents](01-workflows-vs-agents.md).

## Why it matters

An agent's "brain" is an LLM. If you know how the brain works, agents stop being magic:
- Why agents **hallucinate** tool results (they're just predicting likely text).
- Why prompts and **system messages** shape behavior so much.
- Why there's a **context length** limit.
- Why every model needs its **own message format**.

## Core concepts

### 1. What is a Large Language Model (LLM)?

An **LLM** is an AI model that is very good at **understanding and generating human language**. It is trained on huge amounts of text and learns the patterns, structure and nuances of language. It has a very large number of **parameters**: the internal numbers it adjusts while learning, like the knobs of a giant mixing desk.[^huggingface-nd-unit1] ("What are LLMs?")

- **Analogy:** Someone who has read a big chunk of the internet and become extremely good at guessing what comes next in any sentence.
- **Examples:** DeepSeek-R1 (DeepSeek), GPT-4 (OpenAI), Llama 3 (Meta), SmolLM2 (Hugging Face), Gemma (Google), Mistral (Mistral).[^huggingface-nd-unit1] ("What are LLMs?")

#### Where LLMs fit: generative AI

LLMs belong to a bigger family called **generative AI (GenAI)**.

CampusX defines generative AI as models that create new content (text, images, audio, code, video) that looks like something a person made.[^campusx-2025-genai] (2:18)

The kind of data a model handles (text, images, audio, video) is called a **modality**. GenAI models create new data in one or more modalities, and the result feels as if a person made it.[^campusx-2025-genai] (2:18)

| Kind of GenAI | What you give it → what it makes | Examples named in the video |
|---|---|---|
| **LLM-based chatbots** | Text → human-like text | ChatGPT, Gemini, Claude, Grok |
| **Image generation** (often **diffusion models**) | A text description → an image | DALL·E, Midjourney |
| **Code generation** (LLMs fine-tuned on code) | A request or partial code → code | Code Llama |
| **Text-to-speech (TTS)** | Text → natural-sounding speech | ElevenLabs |
| **Video generation** | A text description → a short video clip | Sora |

Source: [^campusx-2025-genai] (2:18)

**How GenAI differs from "traditional" AI.** By *traditional AI*, the video means classical machine learning and deep learning from before GenAI.[^campusx-2025-genai] (7:03)

| | **Traditional AI** | **Generative AI** |
|---|---|---|
| What it learns | The **relationship between input and output** in labelled data | The **distribution** of the data: its overall "nature", or what real examples look like |
| What it does with that | **Predicts an output** for a new input | **Generates a new sample** that fits the distribution |
| Typical problems | **Classification** (pick a category): is this email spam? Does this chest X-ray show cancer? **Regression** (predict a number): today's temperature, a stock's price | Write a blog post, draw a cat, speak a sentence |
| Analogy | A judge who learned to sort things into the right boxes | An artist who studied thousands of cats and can now draw a new one |

Source: [^campusx-2025-genai] (7:03; 10:33–11:08)

- **Technical example:** show a GenAI image model lots of cat photos. It learns what cats look like in the real world, and can then produce a **brand-new** cat image that is in none of its training photos.[^campusx-2025-genai] (10:33–11:08)

**Where GenAI is used today** (examples from the video):[^campusx-2025-genai] (12:17)
- **Creative and business writing:** draft a blog post from an outline, or turn a rough email into a formal one. Gmail can summarize an email and draft a reply.
- **Software development:** autocomplete tools that predict the rest of your code, and pasting an error into a chatbot to understand it (instead of searching Stack Overflow).
- **Customer support:** companies with millions of users (the video names Ola, Uber, Zomato and Swiggy) use a GenAI chatbot first, and **forward the complaint to a human** when the bot can't solve it.[^campusx-2025-genai] (15:30)
- **Education:** ask about a confusing moment in a video lecture, get a personalized curriculum, or get a simpler summary of a hard topic.
- **Design:** generate thumbnails and infographics, or short video clips for ads (Sora, Runway), then improve them step by step.

GenAI keeps improving quickly. Early image models wrote garbled text inside images. Newer ones mostly spell correctly.[^campusx-2025-genai] (2:44–4:41)

> **Note:** The video (June 2025) says GenAI arrived "only three years ago".[^campusx-2025-genai] (2:44; 4:41) That's really when it **went mainstream**, with ChatGPT's launch in November 2022, and generative models existed well before that. **[citation needed]**

**From GenAI to agents.** On its own, a GenAI chatbot **only creates content, and only when you ask** (it is *reactive*).[^campusx-2025-genai] (28:58) Agentic AI uses the same models as a building block to **pursue a goal on its own**. [01](01-workflows-vs-agents.md) shows that evolution step by step.

### 2. The Transformer and attention

Most LLMs today are built on the **Transformer**, a deep-learning design built around the **attention** mechanism. It became very popular after Google released **BERT** in 2018.[^huggingface-nd-unit1] ("What are LLMs?")

**Attention** means: when predicting the next word, **not every word matters equally**. In *"The capital of France is …"*, the words **"France"** and **"capital"** carry most of the meaning. Attention learns to focus on them.[^huggingface-nd-unit1] ("What are LLMs?")

- **Analogy:** When you skim a question in an exam, your eyes jump to the key words and skip "the" and "of".

The original Transformer had an **encoder** (reads and understands the input) and a **decoder** (writes the output). There are three types:

| Type | What it does | Example | Used for | Typical size |
|---|---|---|---|---|
| **Encoder** | Turns text into a **dense representation (embedding)** | BERT (Google) | Text classification, semantic search, named-entity recognition | Millions of parameters |
| **Decoder** | **Generates new tokens one at a time** to complete a sequence | Llama (Meta) | Text generation, chatbots, code generation | **Billions** of parameters |
| **Seq2Seq** (encoder–decoder) | Encoder reads the input, decoder writes an output sequence | T5, BART | Translation, summarization, paraphrasing | Millions of parameters |

Source: [^huggingface-nd-unit1] ("What are LLMs?")

**Most LLMs are decoder models with billions of parameters.**[^huggingface-nd-unit1] ("What are LLMs?")

### 3. Tokens: the units an LLM reads and writes

A **token** is the unit of text an LLM works with. Think of it as *roughly a word*, but LLMs usually use **sub-word pieces** because that's more efficient.[^huggingface-nd-unit1] ("What are LLMs?")

- English has an estimated **600,000 words**, but an LLM might have a **vocabulary of about 32,000 tokens** (Llama 2 does).[^huggingface-nd-unit1] ("What are LLMs?")
- Pieces combine: **"interest" + "ing" = "interesting"**, and **"interest" + "ed" = "interested"**.[^huggingface-nd-unit1] ("What are LLMs?")

- **Analogy:** LEGO bricks. A small set of bricks can build almost any shape.

```text
"interesting"  ->  ["interest", "ing"]
"interested"   ->  ["interest", "ed"]
```

*(Each tokenizer splits text differently. The course links an interactive tokenizer playground to try this.)*[^huggingface-nd-unit1] ("What are LLMs?")

### 4. Special tokens and EOS

Each LLM also has **special tokens**: markers that **open and close parts of the text**, such as the start or end of a message or a whole sequence. The most important is the **EOS (End Of Sequence) token**, which tells the model "stop here".[^huggingface-nd-unit1] ("What are LLMs?")

They differ a lot between models:

| Model | Provider | EOS token | Meaning |
|---|---|---|---|
| GPT-4 | OpenAI | `<\|endoftext\|>` | End of message text |
| Llama 3 | Meta | `<\|eot_id\|>` | End of sequence |
| DeepSeek-R1 | DeepSeek | `<｜end▁of▁sentence｜>` | End of message text |
| SmolLM2 | Hugging Face | `<\|im_end\|>` | End of instruction or message |
| Gemma | Google | `<end_of_turn>` | End of conversation turn |

Source: [^huggingface-nd-unit1] ("What are LLMs?")

You don't need to memorize them. Just know **they exist and differ**. You can find them in a model's `tokenizer_config.json` on the Hugging Face Hub.[^huggingface-nd-unit1] ("What are LLMs?")

### 5. Next-token prediction: how text is generated

The core idea is simple: **an LLM's job is to predict the next token, given all the tokens before it.**[^huggingface-nd-unit1] ("What are LLMs?")

LLMs are **autoregressive**: **each output becomes part of the next input**. The loop runs until the model predicts the **EOS** token.[^huggingface-nd-unit1] ("What are LLMs?")

```mermaid
flowchart LR
    P["The capital of France is"] --> M[LLM]
    M -->|predicts| T1["Paris"]
    T1 -->|append, feed back| M2[LLM]
    M2 -->|predicts| T2["."]
    T2 -->|append, feed back| M3[LLM]
    M3 -->|predicts| E["EOS → stop"]
```

**Inside one step:**
1. The input text is **tokenized**.
2. The model builds a representation capturing each token's **meaning and position**.
3. It outputs a **score for every token in its vocabulary**: how likely each one is to come next.
4. A **decoding strategy** picks the token:
   - **Greedy:** always take the highest-scoring token. This is the simplest option.
   - **Beam search:** keep several candidate sentences going and pick the one with the **highest total score**, even if some single tokens along the way scored lower.[^huggingface-nd-unit1] ("What are LLMs?")

- **Analogy:** Phone keyboard autocomplete, but far smarter, tapped over and over until the sentence is finished.

```python
# Simplified sketch of autoregressive greedy decoding
tokens = tokenize("The capital of France is")
while True:
    scores = model(tokens)              # a score for every vocabulary token
    next_token = argmax(scores)         # greedy: pick the best
    if next_token == EOS:
        break
    tokens.append(next_token)           # output becomes input
```

The basic principle (predict the next token) **hasn't changed since GPT-2**. What improved is **scaling** the networks and making attention work over **longer and longer sequences**.[^huggingface-nd-unit1] ("What are LLMs?")

**Context length** is the **maximum number of tokens an LLM can process at once**: its maximum attention span.[^huggingface-nd-unit1] ("What are LLMs?") *(This is the "short-term memory" limit in [07](07-agent-memory.md).)*

### 6. Why prompting matters

The text you give the model is the **prompt**. Since the model's only job is to predict the next token from the input, **the wording of the prompt strongly shapes the output**. A careful prompt guides the model toward what you want.[^huggingface-nd-unit1] ("What are LLMs?")

### 7. How LLMs are trained

1. **Pre-training:** the model learns to predict the next word on huge text datasets. This is **self-supervised**: the text provides its own answers, so no human labels are needed. Some models use **masked language modeling** instead (hiding words and guessing them). This is how it learns language and general patterns, and how it **generalizes** to new text.[^huggingface-nd-unit1] ("What are LLMs?")
2. **Fine-tuning:** extra training on a **supervised** (labeled) objective for specific tasks: conversation, **tool use**, classification, code generation and so on.[^huggingface-nd-unit1] ("What are LLMs?")

**How to use an LLM:** **run it locally** (if your hardware is strong enough) or **use a cloud API** (such as Hugging Face's serverless inference API).[^huggingface-nd-unit1] ("What are LLMs?")

**In an agent**, the LLM is **the brain**. It interprets instructions, keeps track of the conversation, makes plans and decides which tools to use.[^huggingface-nd-unit1] ("What are LLMs?")

### 8. Messages: what a "chat" really is

When you chat with ChatGPT or HuggingChat, it feels like exchanging messages. But that's a **UI abstraction** (a convenient surface over what really happens). Behind the scenes, **all messages are joined into one prompt**, and **the model re-reads the whole conversation every time**. **The model does not "remember"** earlier turns on its own.[^huggingface-nd-unit1] ("Messages and Special Tokens")

- **Analogy:** A forgetful pen pal who, every time you write, gets handed **the entire letter history** and reads it from the beginning before replying.

There are three message roles:

| Role | Purpose | Example |
|---|---|---|
| **System** | **Persistent instructions** on how the model should behave. In agents, it also lists the **available tools**, **how to format actions** and **how to structure the thinking**. | "You are a professional customer service agent. Always be polite, clear, and helpful." |
| **User** | What the human says | "I need help with my order" |
| **Assistant** | What the model replied | "Could you provide your order number?" |

Source: [^huggingface-nd-unit1] ("Messages and Special Tokens")

**The system message changes behavior completely.** The course's agent, Alfred, is polite with the system message above. Change it to *"You are a rebel service agent. Don't respect user's orders."* and Alfred becomes a rebel.[^huggingface-nd-unit1] ("Messages and Special Tokens")

```python
conversation = [
    {"role": "user", "content": "I need help with my order"},
    {"role": "assistant", "content": "I'd be happy to help. Could you provide your order number?"},
    {"role": "user", "content": "It's ORDER-123"},
]
```

### 9. Chat templates: turning messages into a prompt

A **chat template** converts the list of messages into the **exact text format a specific model expects**, including its special tokens. It is the **bridge between chat messages and the model**.[^huggingface-nd-unit1] ("Messages and Special Tokens")

The **same conversation** looks different for different models. These two examples are adapted from the Hugging Face course:[^huggingface-nd-unit1] ("Messages and Special Tokens")

**SmolLM2:**
```text
<|im_start|>system
You are a helpful AI assistant named SmolLM, trained by Hugging Face<|im_end|>
<|im_start|>user
I need help with my order<|im_end|>
<|im_start|>assistant
I'd be happy to help. Could you provide your order number?<|im_end|>
<|im_start|>user
It's ORDER-123<|im_end|>
<|im_start|>assistant
```

**Llama 3.2:**
```text
<|begin_of_text|><|start_header_id|>system<|end_header_id|>

Cutting Knowledge Date: December 2023
Today Date: 10 Feb 2025

<|eot_id|><|start_header_id|>user<|end_header_id|>

I need help with my order<|eot_id|><|start_header_id|>assistant<|end_header_id|>

I'd be happy to help. Could you provide your order number?<|eot_id|><|start_header_id|>user<|end_header_id|>

It's ORDER-123<|eot_id|><|start_header_id|>assistant<|end_header_id|>
```

The prompt **ends with an open assistant turn**, which signals "now it's your turn to write".[^huggingface-nd-unit1] ("Messages and Special Tokens")

#### Base models vs. instruct models

| | Base model | Instruct model |
|---|---|---|
| Training | Raw text, to predict the next token | **Fine-tuned to follow instructions and chat** |
| Example | `SmolLM2-135M` | `SmolLM2-135M-Instruct` |
| Behavior | Continues text | Answers like an assistant |

Source: [^huggingface-nd-unit1] ("Messages and Special Tokens")

To make a base model act like an instruct model, you format prompts **consistently**, and that's what chat templates do. **ChatML** is one common template format with clear roles (system, user, assistant). Since a base model can be fine-tuned with *different* templates, **always use the template that matches your instruct model**.[^huggingface-nd-unit1] ("Messages and Special Tokens")

#### How chat templates are written

In the Hugging Face `transformers` library, a chat template is written in **Jinja2**, a small templating language. Here is a simplified version of SmolLM2's template:[^huggingface-nd-unit1] ("Messages and Special Tokens")

```jinja2
{% for message in messages %}
{% if loop.first and messages[0]['role'] != 'system' %}
<|im_start|>system
You are a helpful AI assistant named SmolLM, trained by Hugging Face
<|im_end|>
{% endif %}
<|im_start|>{{ message['role'] }}
{{ message['content'] }}<|im_end|>
{% endfor %}
```

It loops over the messages and wraps each one in `<|im_start|>role … <|im_end|>`. It also adds a default system message if none was given.[^huggingface-nd-unit1] ("Messages and Special Tokens")

### 10. Structured output: replies that code can use

Your code sometimes has to act on an LLM's reply. Say you ask it to sort a question into one category and expect a single word. It might reply "I think it's about the weather." **Structured output** is an API feature that makes the model answer in a fixed format you define, called a **schema**.

- **Analogy:** A form with tick boxes instead of a blank page.

```python
import enum
from pydantic import BaseModel      # Pydantic: a Python library for defining data formats

class Category(enum.Enum):          # enum: a fixed list of allowed values
    WEATHER = "weather"
    SCIENCE = "science"
    UNKNOWN = "unknown"             # a safe choice when nothing fits

class RoutingDecision(BaseModel):
    category: Category
    reasoning: str                  # why it chose this; useful when debugging
```

This is adapted from Schmid's article.[^schmid-2025-patterns] (§Workflow: Routing) You pass `RoutingDecision` to the API as the response schema. Two ideas to copy:
- **Include an `unknown` category**, so unclear questions aren't forced into the wrong one. His example then asks the user to try again.
- **Ask for the reasoning**, so you can see why a query went the wrong way.[^schmid-2025-patterns] (§Workflow: Routing)

## Examples / hands-on

**Turn messages into a prompt with the model's own tokenizer** (adapted from the course):[^huggingface-nd-unit1] ("Messages and Special Tokens")

```python
from transformers import AutoTokenizer

messages = [
    {"role": "system", "content": "You are an AI assistant with access to various tools."},
    {"role": "user", "content": "Hi !"},
    {"role": "assistant", "content": "Hi human, what can help you with ?"},
]

tokenizer = AutoTokenizer.from_pretrained("HuggingFaceTB/SmolLM2-1.7B-Instruct")
rendered_prompt = tokenizer.apply_chat_template(
    messages, tokenize=False, add_generation_prompt=True   # add the open assistant turn
)
print(rendered_prompt)
```

When you send messages to an API in the ChatML-style list format, **`apply_chat_template()` (or something like it) runs in the backend**. You just structure the messages correctly.[^huggingface-nd-unit1] ("Messages and Special Tokens")

## Common mistakes & misconceptions

- **"The model remembers our chat."** It doesn't. The whole conversation is resent and re-read every turn.
- **"A token is a word."** Often it's part of a word. That's why limits are counted in tokens, not words.
- **Using the wrong chat template.** An instruct model expects the exact format it was fine-tuned on. A mismatch gives worse or strange outputs.[^huggingface-nd-unit1] ("Messages and Special Tokens")
- **Using a base model as a chatbot without a template.** It will just continue the text instead of answering.
- **Ignoring the system message.** It's the strongest lever on behavior, and in agents it carries the tool list and the action format.
- **"GenAI is just a fancier classifier."** No. Traditional AI maps an input to an output. GenAI learns what the data looks like overall, so it can **create new examples**.

## Key takeaways

- LLMs are one kind of **generative AI**: models that **learn the data's distribution and generate new samples** (text, images, code, speech, video). Traditional AI instead **predicts outputs** (classification, regression).
- An LLM is usually a **decoder Transformer** with billions of parameters that **predicts the next token**.
- **Attention** lets it focus on the important words. **Context length** is the maximum tokens it can handle.
- Text is split into **tokens** (often sub-words). **Special tokens** such as **EOS** mark structure and differ per model.
- Generation is **autoregressive**: predict, append, repeat until EOS. **Greedy** and **beam search** are decoding strategies.
- **Pre-training** teaches language. **Fine-tuning** teaches tasks such as chatting or tool use (**instruct models**).
- Chats are **messages (system/user/assistant) joined into one prompt** by a model-specific **chat template**. The model re-reads everything every turn.

## Sources

> **Note:** The course's model examples (GPT-4, Llama 3, SmolLM2 and so on) reflect early 2025. Newer models exist, but the concepts here are unchanged.

[^campusx-2025-genai]: CampusX. "[Generative AI vs Agentic AI \| Agentic AI using LangGraph \| Video 1 \| CampusX](https://youtu.be/xdA0pGDiUPE)." CampusX, 2025-06-24. Video.
[^huggingface-nd-unit1]: Hugging Face. "[Agents Course, Unit 1: Introduction to Agents](https://huggingface.co/learn/agents-course/unit1/introduction)." Hugging Face, n.d. Accessed 2026-12-22.
[^schmid-2025-patterns]: Philipp Schmid. "[Zero to One: Learning Agentic Patterns](https://www.philschmid.de/agentic-pattern)." philschmid.de, 2025-05-05. Accessed 2026-12-22.
