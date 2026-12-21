# Agent Tool Use: Kinds of Tools, Key Systems and Tool Selection

> **In one line:** Tool use lets an LLM do what it can't do alone (math, live data, running code, calling other AI models) by **choosing a tool, filling in its arguments and using the result**. Research has done this through routing, fine-tuning, function calling and LLM-led planning.

*Before this note:* [02 — Agent Architecture and Planning](02-agent-architecture.md). For **how to design** tools well (clear names, formats, poka-yoke), see [06 — Autonomous Agents and Tool Design](06-writing-effective-tools.md), then [06 — Writing Effective Tools](06-writing-effective-tools.md) for the details.

## Why it matters

> Tool use is "a remarkable and distinguishing characteristic of human beings." — Lilian Weng[^weng-2023-agents] (§Component Three: Tool Use)

We build tools to go beyond our physical and mental limits. The article shows a photo of a **sea otter cracking a shell with a rock**: tool use extends what a creature can do. The same goes for LLMs. Their knowledge is frozen in their weights, they can't reliably do exact arithmetic and they can't see today's news. Tools fill these gaps.[^weng-2023-agents] (§Component Three: Tool Use)

This note covers the **main approaches to giving LLMs tools**, from early research to function calling in products, and how to **measure** tool use.

## Core concepts

### What tools do, and the main kinds

A system doesn't *need* tools to be an agent. But on its own, a model can usually do **only one kind of action**: an LLM writes text, an image generator makes images. Tools make an agent **far more capable**.[^huyen-2025-agents] (§Tools)

Tools do two jobs:
- **Perceive the environment** → **read-only actions** (look things up).
- **Act on the environment** → **write actions** (change things).[^huyen-2025-agents] (§Tools)

The set of tools an agent has is its **tool inventory**. More tools mean more abilities, but also make it **harder for the model to understand and use them all well** (see [Tool selection](#tool-selection-choosing-the-tool-inventory)).[^huyen-2025-agents] (§Tools)

- **Analogy:** A new employee's access badge. Read-only access lets them look at the files. Write access lets them change or delete things, so you think harder before giving it.

Chip Huyen sorts tools into **three categories**:

| Category | What it does | Examples |
|---|---|---|
| **Knowledge augmentation** (also called *context construction*) | Gives the model information it doesn't have | Text/image retrievers, SQL executor, internal people search, inventory API, Slack retrieval, email reader, **web browsing** |
| **Capability extension** | Makes up for the model's built-in weaknesses | Calculator, calendar, timezone/unit converter, translator, **code interpreter**, text-to-image model, image captioner, transcription, OCR |
| **Write actions** | Change things in the world | Edit or delete a database table, reply to an email, start a bank transfer |

Source: [^huyen-2025-agents] (§Tools)

**OpenAI's guide sorts tools in a similar way:** **data** tools (get information), **action** tools (change something) and **orchestration** tools, where **another agent is used as a tool**, such as a refund agent or a research agent ([18](18-multi-agent-systems.md)).[^openai-nd-agents] (p. 9) Two more tips from it:
- **No API?** Some older systems have none. A **computer-use model** can operate them through the screen, as a person would.[^openai-nd-agents] (p. 9)
- **Define each tool once and reuse it.** Well-documented, tested tools can be shared by many agents, which avoids duplicates.[^openai-nd-agents] (p. 9)

#### Knowledge augmentation and web browsing

Many of these tools give the model your **organization's private information and processes**. Others reach **public information**, especially on the internet.

**Web browsing** (Huyen's umbrella term for any internet tool: browsers, search APIs, news APIs, GitHub APIs, social-media APIs) stops a model from **going stale**. A model is stale when its **training data is out of date**. Without browsing, it can't tell you today's weather, news, stock prices or flight status.[^huyen-2025-agents] (§Knowledge augmentation)

⚠️ The internet can also expose your agent to "**the cesspools of the internet**". Choose internet APIs carefully.[^huyen-2025-agents] (§Knowledge augmentation)

#### Capability extension

- **Math:** models are bad at arithmetic. Ask one for 199,999 ÷ 292 and it will likely get it wrong. With a calculator it's trivial. It's **far cheaper to add a tool than to train the model to be good at arithmetic**.[^huyen-2025-agents] (§Capability extension)
- **Code interpreter:** run code, return results, analyze failures. This lets agents work as coding assistants, data analysts and research assistants. ⚠️ Automatic code execution brings the risk of **code-injection attacks** (malicious code slipped in through inputs), so **proper security measures are essential**.[^huyen-2025-agents] (§Capability extension)
- **Becoming multimodal:** a **multimodal** model handles several kinds of data (text, images, audio). Tools can make a text-only model act multimodal:
  - Text → image: use a text-to-image model. **ChatGPT generates images by using DALL-E as a tool.**
  - Image → text: image captioning. Audio → text: transcription. PDFs → text: **OCR** (optical character recognition, which reads text from images).
  - Also: a code interpreter for charts, a LaTeX compiler for math equations, a browser to render HTML.[^huyen-2025-agents] (§Capability extension)

**Evidence that tools help:** **Chameleon** (Lu et al., 2023), a GPT-4 agent with **13 tools** (knowledge retrieval, a query generator, an image captioner, a text detector, Bing search), **beat GPT-4 alone** on several benchmarks, as cited in Huyen:[^huyen-2025-agents] (§Capability extension)
- **ScienceQA** (science questions): **+11.37%** over the best published few-shot result.
- **TabMWP** (math word problems over tables): **+17%** accuracy.

#### Write actions

Write actions let a system automate whole processes. For example, a full **customer-outreach workflow**: research prospects, find contacts, draft and send emails, read replies, follow up, extract orders and update the database.[^huyen-2025-agents] (§Write actions)

But giving AI the power to change things is risky. *"Just as you shouldn't give an intern the authority to delete your production database, you shouldn't allow an unreliable AI to initiate bank transfers."*[^huyen-2025-agents] (§Write actions) You need:
- **Trust** in the system's abilities and its security.
- **Protection from bad actors** who try to manipulate the agent into harmful actions.

> **Sidebar: agents and security.** AI can cause harm without a physical body: manipulating markets, stealing copyrighted work, violating privacy, reinforcing bias, spreading misinformation. These risks are real and must be taken seriously. But Huyen argues this doesn't mean AI should *never* act in the real world. With good enough security, we may trust autonomous AI as we trust machines in other fields. And humans fail too.[^huyen-2025-agents] (§Write actions)

### MRKL: a router plus expert modules

**MRKL** ("Modular Reasoning, Knowledge and Language") is a **neuro-symbolic** design. It mixes **neural** parts (deep-learning models) with **symbolic** parts (exact, rule-based programs).[^weng-2023-agents] (§Component Three: Tool Use)

- It has a set of **"expert" modules**, such as a calculator, a currency converter or a weather API.
- A general-purpose LLM acts as a **router**: it sends each question to the best expert.[^weng-2023-agents] (§Component Three: Tool Use)

- **Analogy:** A hospital front desk (the LLM) that sends you to the right specialist (the expert modules), like the routing pattern in [chapter 08](08-workflow-patterns.md).

```mermaid
flowchart LR
    Q([Query]) --> R[LLM router]
    R --> C[Calculator<br/>symbolic]
    R --> W[Weather API]
    R --> X[Currency converter]
    R --> N[Another neural model]
```

**Experiment and lesson:** the researchers fine-tuned an LLM (**7B Jurassic1-large**, a model with 7 billion parameters) to call a **calculator**. **Word problems** ("Sam has 3 boxes of 12 eggs…") were **harder than plain math** ("3 × 12"). The model often **failed to pull the right numbers (arguments) out of the text**.[^weng-2023-agents] (§Component Three: Tool Use)

**Takeaway:** a tool can be perfectly reliable, but the agent still has to **know *when* to use it and *how*** (which arguments to pass). That depends on the LLM's ability.[^weng-2023-agents] (§Component Three: Tool Use)

### ChatGPT plugins and function calling: tool use in products

These were practical examples of LLMs with tools:[^weng-2023-agents] (§Component Three: Tool Use)
- **ChatGPT plugins:** tools provided by **other developers**.
- **OpenAI API function calling:** tools **you define yourself**. You describe a function (name, parameters), the model replies with a structured request to call it, your code runs it and sends back the result.

```python
# You describe the tool...
tools = [{"name": "get_weather",
          "description": "Get current weather for a city",
          "parameters": {"city": {"type": "string"}}}]

# ...the model answers with a structured call like:
# {"name": "get_weather", "arguments": {"city": "Tokyo"}}
# Your code runs get_weather("Tokyo") and returns the result to the model.
```

To write tool definitions that models use well, see [06](06-writing-effective-tools.md).

#### Under the hood: tools are just text in the prompt (Hugging Face course)

**An LLM can't run anything.** It only reads and writes text. "Giving an agent a tool" really means two things:
1. **Telling the LLM the tool exists**, by describing it as text in the **system message**.
2. **Teaching the LLM to write a tool call as text** when it needs one, such as `call weather_tool('Paris')`.

Then the **agent code** (not the LLM) reads that text, **runs the real tool**, and **adds the result to the conversation** as a new message. The LLM reads the result and writes a natural answer. The user usually never sees the tool steps, so it *looks* as if the LLM used the tool itself.[^huggingface-nd-unit1] ("What are Tools?")

```mermaid
sequenceDiagram
    participant U as User
    participant A as Agent code
    participant L as LLM
    participant T as Weather tool
    U->>A: What's the weather in Paris?
    A->>L: system msg (tool descriptions) + question
    L-->>A: text: call weather_tool('Paris')
    A->>T: runs weather_tool('Paris')
    T-->>A: "18°C, cloudy"
    A->>L: conversation + tool result
    L-->>A: "It's 18°C and cloudy in Paris."
    A-->>U: final answer
```

**A good tool has:**
- A **clear objective**. It should **complement what the LLM is bad at**: a calculator for arithmetic, web search for up-to-date facts. Without a weather tool, an LLM asked for today's weather may simply **hallucinate** one.
- A **text description** of what it does.
- A **callable** (the code that actually runs).
- **Arguments with types**.
- *(Optional)* **outputs with types**.[^huggingface-nd-unit1] ("What are Tools?")

Common examples: **web search**, **image generation**, **retrieval** from an outside source, and **API interfaces** (GitHub, YouTube, Spotify and so on).[^huggingface-nd-unit1] ("What are Tools?")

**Describing a tool precisely.** The LLM must know **exactly what the tool does and what inputs it expects**. That's why tool descriptions use precise formats such as code signatures or JSON. Any precise, consistent format works. Example, a simple calculator:[^huggingface-nd-unit1] ("What are Tools?")

```python
def calculator(a: int, b: int) -> int:
    """Multiply two integers."""
    return a * b
```

As text for the system prompt:

```text
Tool Name: calculator, Description: Multiply two integers., Arguments: a: int, b: int, Outputs: int
```

Writing these by hand for every tool is **fragile** (easy to forget a detail or be inconsistent). The Python code already contains everything: the **name**, the **docstring** (description) and the **type hints** (inputs and output). So you can **generate the description automatically** with Python's `inspect` module, wrapped in a `@tool` **decorator** (a function that wraps another function to add behavior):[^huggingface-nd-unit1] ("What are Tools?")

```python
import inspect

def tool(func):
    """Turn a typed, documented Python function into a Tool."""
    sig = inspect.signature(func)
    arguments = [(p.name, p.annotation.__name__) for p in sig.parameters.values()]
    outputs = sig.return_annotation.__name__
    return Tool(name=func.__name__, description=func.__doc__,
                func=func, arguments=arguments, outputs=outputs)

class Tool:
    def __init__(self, name, description, func, arguments, outputs):
        self.name, self.description, self.func = name, description, func
        self.arguments, self.outputs = arguments, outputs

    def to_string(self):                       # text for the system prompt
        args = ", ".join(f"{n}: {t}" for n, t in self.arguments)
        return (f"Tool Name: {self.name}, Description: {self.description}, "
                f"Arguments: {args}, Outputs: {self.outputs}")

    def __call__(self, *args, **kwargs):       # actually run the tool
        return self.func(*args, **kwargs)

@tool
def calculator(a: int, b: int) -> int:
    """Multiply two integers."""
    return a * b

print(calculator.to_string())
# Tool Name: calculator, Description: Multiply two integers., Arguments: a: int, b: int, Outputs: int
```

The code above is shortened from the course's version, which also handles missing type hints and docstrings. The course notes its implementation is "fictional but closely resembles" real libraries.[^huggingface-nd-unit1] ("What are Tools?") The generated text is then **injected into the system prompt**. All that matters to the LLM is the tool's **name, purpose, inputs and outputs**, not how it's implemented. That's why **type hints, docstrings and sensible names** matter.

**MCP (Model Context Protocol)** is an **open protocol** that standardizes **how apps give tools to LLMs**. It offers a growing list of **ready-made integrations**, makes it easy to **switch LLM providers**, and includes **best practices for keeping data secure**. Any framework that supports MCP can use tools defined in the protocol, so you **don't re-implement the same tool for every framework**.[^huggingface-nd-unit1] ("What are Tools?")

- **Analogy:** USB for AI tools. Build the plug once, and it fits any device that has the port.

**How function calling works in general** (Chip Huyen: "a tool is a function", so using a tool is *function calling*). APIs differ in the details, but the steps are:[^huyen-2025-agents] (§Function calling)

1. **Create a tool inventory.** Declare every tool the model might use. Each has an **entry point** (the function name), **parameters**, and **documentation** (what it does and what parameters it needs).
2. **Choose which tools the agent may use for this query.** Different queries need different tools, so many APIs let you pass a tool list per query. Many also have a setting:
   - `required`: the model **must use at least one** tool.
   - `none`: the model **must not use** any tool.
   - `auto`: the model **decides**.
3. **The model picks tools and parameters.** Some APIs **guarantee only valid function names** are generated, but **not correct parameter values**.[^huyen-2025-agents] (§Function calling)

**Example.** Query: *"How many kilograms are 40 pounds?"* The model may answer with a tool call instead of text (pseudocode representative of many APIs):[^huyen-2025-agents] (§Function calling)

```python
response = ModelResponse(
    finish_reason='tool_calls',          # "I want to call a tool"
    message=chat.Message(
        content=None,
        role='assistant',
        tool_calls=[ToolCall(
            function=Function(arguments='{"lbs":40}', name='lbs_to_kg'),
            type='function')]))
# Your code then runs lbs_to_kg(lbs=40) and uses the result to answer the user.
```

**Don't forget the last trip back to the model.** After your code runs the tool, send the model the **original question, its own tool call and the result**. Only then can it write the final answer. This example is shortened from Schmid's article:[^schmid-2025-patterns] (§Tool Use Pattern)

```python
if call.name == "get_current_temperature":
    result = get_current_temperature(**call.args)      # ** passes location="London"
    answer = llm(question, call, result)               # second LLM call writes the reply
else:
    print(f"Error: unknown function {call.name}")      # never assume the name is valid
```

> **Note:** Schmid's code has a bug. It has one star, `*function_call.args`. That passes the argument's *name* (`"location"`) instead of its value (`"London"`). His placeholder function ignores its input, so the mistake doesn't show. Use `**`.[^schmid-2025-patterns] (§Tool Use Pattern)

**Tip:** always have the system **report the parameter values it uses for each function call**, and **check them**. Wrong values are a common, quiet failure (see [20](20-agent-failure-modes-and-evaluation.md)).[^huyen-2025-agents] (§Function calling)

> **Note:** Weng's article is from June 2023. ChatGPT plugins were retired in 2024. **[citation needed]** Function calling, also called tool use, is now a standard feature of the major LLM APIs. **[citation needed]** Open standards such as **MCP**, described above, connect models to third-party tools.[^huggingface-nd-unit1] ("What are Tools?")

### HuggingGPT: an LLM that manages other AI models

**HuggingGPT** uses **ChatGPT as a task planner**. It picks AI models from the **HuggingFace** platform (a large public library of AI models) based on their descriptions, runs them and summarizes the results.[^weng-2023-agents] (§Component Three: Tool Use)

- **Analogy:** A film producer who doesn't do the camera work, sound or effects themselves. They break the film into jobs, hire specialists, gather their work and present the final cut.
- This is the **orchestrator-workers** pattern from [chapter 08](08-workflow-patterns.md), with AI models as the workers.

```mermaid
flowchart LR
    U([User request]) --> P[1. Task planning<br/>LLM splits into tasks]
    P --> S[2. Model selection<br/>LLM picks models]
    S --> E[3. Task execution<br/>expert models run]
    E --> G[4. Response generation<br/>LLM summarizes]
    G --> Out([Answer to user])

Adapted from: [^weng-2023-agents] (§Component Three: Tool Use)
```

**The four stages:**

| Stage | What happens | Detail |
|---|---|---|
| **1. Task planning** | The LLM parses the request into tasks | Each task has 4 attributes: **task type, ID, dependencies** (which earlier tasks it needs) and **arguments**. Uses **few-shot examples** (a few samples in the prompt) to guide it. |
| **2. Model selection** | The LLM assigns each task to an expert model | Framed as a **multiple-choice question** from a list of candidates. Because of the **limited context length**, the list is first **filtered by task type**. Output is strict JSON: `{"id": ..., "reason": ...}`. |
| **3. Task execution** | The chosen expert models run and log results | The LLM is told to answer the user directly first, then describe the process, and give full file paths if results include files. |
| **4. Response generation** | The LLM summarizes all results for the user | |

Source: [^weng-2023-agents] (§Component Three: Tool Use)

**Example walkthrough (made-up, to show the stages):** *"Describe this image and read the description out loud."*
1. Planning → task 1: image-to-text; task 2: text-to-speech (**depends on** task 1).
2. Selection → an image-captioning model for task 1, a speech model for task 2.
3. Execution → caption: "a dog on a beach", then an audio file of that sentence.
4. Response → "The image shows a dog on a beach. Here is the audio: /files/output.wav".

**Challenges Weng lists for HuggingGPT:**[^weng-2023-agents] (§Component Three: Tool Use)
- **Efficiency:** many LLM rounds plus many model calls make it **slow**.
- **Long context:** it needs a **long context window** to handle complicated task content.
- **Stability:** both the LLM's outputs and the external model services can be unreliable.

### API-Bank: measuring how well LLMs use tools

**API-Bank** is a **benchmark** (a standard test) for tool-augmented LLMs (Li et al., 2023, as cited in Weng). It contains:[^weng-2023-agents] (§Component Three: Tool Use)
- **53** commonly used API tools: search engines, a calculator, a calendar, smart-home control, health-data management and more.
- A complete tool-augmented LLM **workflow**.
- **264** annotated dialogues with **568** API calls.

The LLM first uses an **API search engine** to find the right API, then reads its **documentation** to call it correctly.

At each step, the LLM is tested on three decisions:[^weng-2023-agents] (§Component Three: Tool Use)
1. **Should** I call an API at all?
2. **Which** API, and with **what inputs**? (If the inputs are wrong, it may need to try again.)
3. **How do I respond** based on the result? (Revise and call again, or answer?)

**Three difficulty levels:**

| Level | Skill tested | Example |
|---|---|---|
| **Level 1** | **Call** an API, given its description | "What's the weather in Delhi?" with the weather API already described |
| **Level 2** | **Retrieve** the right API (search and read docs), then call it | Find which of 53 tools handles calendars, then use it |
| **Level 3** | **Plan** beyond retrieve-and-call, for unclear requests needing several calls | "Schedule a group meeting" or "Book flight, hotel and restaurant for a trip" |

Source: [^weng-2023-agents] (§Component Three: Tool Use)

- **Analogy:** a driving test. Level 1: drive a car with the controls explained. Level 2: find the right car in a garage and work out its controls. Level 3: plan and drive a multi-stop road trip.

### Tool selection: choosing the tool inventory

Which tools to give an agent depends on the **environment**, the **task** and **the AI model** powering it. There is **no foolproof guide**. Research uses very different inventory sizes:[^huyen-2025-agents] (§Tool selection)

| System | Number of tools |
|---|---|
| **Toolformer** (fine-tuned GPT-J) | 5 |
| **Chameleon** | 13 |
| **Gorilla** (Patil et al., 2023) | Prompted to pick the right call among **1,645 APIs** |

Source: [^huyen-2025-agents] (§Tool selection)

**The trade-off:** more tools mean more abilities, but **the harder it is to use them all well**, just as it's harder for a person to master a huge toolbox. Every tool also adds a **description that takes up context space**, and they may not all fit.[^huyen-2025-agents] (§Tool selection)

- **Analogy:** A chef with 5 good knives cooks faster than one searching through a drawer of 200 gadgets.

**How to decide (experiment and analyze):**[^huyen-2025-agents] (§Tool selection)
1. **Compare** the agent's performance with **different tool sets**.
2. Run an **ablation study**: remove one tool at a time and measure how much performance drops. **If removing a tool doesn't hurt, remove it.**
3. **Find tools the agent often gets wrong.** If prompting and even fine-tuning can't fix it, **change the tool** (make it simpler).
4. **Plot how often each tool is called** to see which are used most and least.

```python
# Ablation study sketch: which tools actually matter?
baseline = evaluate(agent, tools=ALL_TOOLS)
for tool in ALL_TOOLS:
    score = evaluate(agent, tools=[t for t in ALL_TOOLS if t != tool])
    print(tool, "drop:", baseline - score)   # ~0 drop -> candidate for removal
```

**What Chameleon found:**[^huyen-2025-agents] (§Tool selection)
- **Different tasks need different tools.** ScienceQA used knowledge-retrieval tools much more than TabMWP (table math).
- **Different models prefer different tools.** GPT-4 used a **wider range** of tools than ChatGPT. ChatGPT favored **image captioning**, while GPT-4 favored **knowledge retrieval**.

**Tip for choosing a framework:** check **which planners and tools it supports**. Frameworks focus on different tool categories. For example, AutoGPT focuses on social-media APIs (Reddit, X, Wikipedia), while **Composio** focuses on enterprise APIs (Google Apps, GitHub, Slack). Since your needs will change, also check **how easy it is to add new tools**.[^huyen-2025-agents] (§Tool selection)

#### Can agents build new tools?

People get more productive by building **more powerful tools from simpler ones**. Can AI do the same?
- **Tool transitions** (Chameleon): study *after tool X, how likely is the agent to call tool Y?* If two tools are often used together, they can be **combined into one bigger tool**. An agent that knows this could build more complex tools itself.[^huyen-2025-agents] (§Tool selection)
- **Voyager** (Wang et al., 2023) has a **skill manager** that tracks new **skills** (tools) the agent creates. Each skill is a **piece of code**. When a new skill proves useful (for example, it helped finish a task), it goes into a **skill library** (like a tool inventory) to reuse on later tasks. *(Huyen's post spells it "Vogager", a typo.)*[^huyen-2025-agents] (§Tool selection)

```mermaid
flowchart LR
    T[Agent writes new code<br/>to solve a task] --> C{Did it help<br/>finish the task?}
    C -->|Yes| L[(Skill library)]
    C -->|No| X[Discard]
    L -->|retrieve for later tasks| T
```

Adapted from: [^huyen-2025-agents] (§Tool selection)

## How it works: the approaches compared

| Approach | How the model learns tools | Who decides which tool? | Example |
|---|---|---|---|
| **MRKL** | Router LLM, often prompted or fine-tuned | LLM router → expert module | Calculator, weather API |
| **TALM / Toolformer** | **Fine-tuning** on text with useful API calls inserted | The model, while it writes | Calculator inserted mid-sentence |
| **Function calling / plugins** | Tool descriptions given in the API request | The model, in a structured response | `get_weather(city)` |
| **HuggingGPT** | Prompting with few-shot examples | LLM as planner + model selector | Image → caption → speech |
| **API-Bank** | *(benchmark, not a method)* | — | Tests call / retrieve / plan |

Source: [^weng-2023-agents] (§Component Three: Tool Use) [^huyen-2025-agents] (§Function calling)

## Common mistakes & misconceptions

- **"A reliable tool makes a reliable agent."** MRKL showed the weak point is often the **LLM choosing and filling in the tool call**, not the tool.
- **"Tool use always means fine-tuning."** Toolformer and TALM fine-tune, but function calling and HuggingGPT work through prompting.
- **Ignoring cost and speed.** Orchestrating many models (HuggingGPT) means many calls. It is slow and needs a long context.
- **Testing only Level 1.** Real users ask Level-3 questions that need retrieval *and* planning.
- **"More tools = better agent."** Extra tools make choosing harder and take up context. Use ablation studies to cut tools that don't help.
- **Giving write access too easily.** Read-only tools are low risk. Write actions (deleting data, sending money) need trust, security and often human approval. See [21](21-guardrails-and-human-oversight.md) for rating each tool's risk.
- **Assuming valid function names mean correct calls.** APIs may guarantee real function names, but not correct parameter values. Log and check them.

## Key takeaways

- Tools give LLMs **fresh information, exact computation, code execution and access to other models**. There are three kinds: **knowledge augmentation, capability extension and write actions** (read-only vs. write).
- **Tool selection** is experimental: compare tool sets, run **ablations**, fix or replace tools the model struggles with. Agents can even **grow a skill library** (Voyager).
- **MRKL:** an LLM router plus expert modules. Knowing **when and how** to call a tool is the hard part.
- **TALM / Toolformer:** fine-tune on text where inserted API calls **improve output quality**.
- **Function calling:** you describe tools, the model returns a structured call, your code runs it. The LLM never runs tools itself: tools are **text descriptions in the system prompt** (auto-generated from name, docstring and type hints), and **MCP** standardizes them across frameworks.
- **HuggingGPT:** an LLM plans, **selects models**, runs them and summarizes (orchestrator-workers). It is slow, needs a long context and can be unstable.
- **API-Bank:** 53 tools, 264 dialogues, 568 calls. It tests **call → retrieve → plan** (Levels 1–3).

## Sources

> **Note:** The research papers behind this chapter (MRKL, TALM, Toolformer, HuggingGPT, API-Bank, Chameleon, Gorilla, Voyager) were not read directly. Their results are cited through Weng and Huyen.

[^huggingface-nd-unit1]: Hugging Face. "[Agents Course, Unit 1: Introduction to Agents](https://huggingface.co/learn/agents-course/unit1/introduction)." Hugging Face, n.d. Accessed 2026-12-22.
[^huyen-2025-agents]: Chip Huyen. "[Agents](https://huyenchip.com/2025/01/07/agents.html)." huyenchip.com, 2025-01-07. Accessed 2026-12-22.
[^openai-nd-agents]: OpenAI. "[A Practical Guide to Building Agents](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)." OpenAI, n.d. Accessed 2026-12-22.
[^schmid-2025-patterns]: Philipp Schmid. "[Zero to One: Learning Agentic Patterns](https://www.philschmid.de/agentic-pattern)." philschmid.de, 2025-05-05. Accessed 2026-12-22.
[^weng-2023-agents]: Lilian Weng. "[LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)." Lil'Log, 2023-06-23. Accessed 2026-12-22.
