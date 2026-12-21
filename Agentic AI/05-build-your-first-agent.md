# Build Your First Agent: The Thought → Action → Observation Loop in Code

> **In one line:** In code, an agent is a loop: the LLM writes an action as text, you **stop** it, **parse** the action, **run** the tool, **append the result** and repeat.
>
> **Level:** Intermediate · **Read first:** [00](00-how-llms-work.md), [03](03-agent-loop.md), [04](04-agent-tool-use.md)

## The problem

The chapters so far explain agents in theory. Building one from scratch shows what every framework hides:
- Where the **loop** lives (in *your* code, not in the model).
- Why the model will **invent fake tool results** if you don't stop it.
- How the **system prompt** carries the tools and the rules.

After that, libraries such as `smolagents`, `LangGraph` and `LlamaIndex` are just doing this tedious work for you.

## Core concepts

### Actions: how an agent acts

**Actions** are the concrete steps an agent takes in its environment: browsing the web, controlling a device, retrieving customer data, handing an issue to a human.[^huggingface-nd-unit1] ("Actions: Enabling the Agent to Engage with Its Environment")

**Three ways agents express actions:**

| Agent type | How the action is written |
|---|---|
| **JSON agent** | The action is a **JSON** object: `{"action": ..., "action_input": ...}` |
| **Code agent** | The agent writes a **code block** (usually Python) that is run outside the model |
| **Function-calling agent** | A kind of JSON agent whose model was **fine-tuned to produce a separate message for each action** |

Source: [^huggingface-nd-unit1] ("Actions: Enabling the Agent to Engage with Its Environment")

**What actions are for:**

| Purpose | Examples |
|---|---|
| Information gathering | Web search, database queries, document retrieval |
| Tool usage | API calls, calculations, running code |
| Environment interaction | Operating digital interfaces, controlling physical devices |
| Communication | Chatting with users, working with other agents |

Source: [^huggingface-nd-unit1] ("Actions: Enabling the Agent to Engage with Its Environment")

#### The stop-and-parse approach

The LLM only produces text. For an agent to work, the LLM must **STOP generating right after it has written one complete action**. That hands control back to the agent code and keeps the output **parseable**.[^huggingface-nd-unit1] ("Actions: Enabling the Agent to Engage with Its Environment")

1. **Generate in a structured format:** the action is written in a fixed format (JSON or code).
2. **Halt:** once the action text is complete, **stop generating tokens**. This prevents extra or wrong output.
3. **Parse:** an outside **parser** reads the action, finds which tool to call and extracts the arguments.[^huggingface-nd-unit1] ("Actions: Enabling the Agent to Engage with Its Environment")

```text
Thought: I need to check the current weather for New York.
Action:
{"action": "get_weather", "action_input": {"location": "New York"}}
            ← generation STOPS here; code parses and runs get_weather("New York")
```

- **Analogy:** A restaurant order slip. The waiter writes the order in a fixed format, hands it over and **stops**. The waiter doesn't also write "and the chef says it was delicious". The kitchen (your code) reads the slip and cooks.

#### Code agents

Instead of JSON, a **code agent** writes **runnable code**. This example is adapted from the course:[^huggingface-nd-unit1] ("Actions: Enabling the Agent to Engage with Its Environment")

```python
# Code agent output: fetch the weather and finish
def get_weather(city):
    import requests
    api_url = f"https://api.weather.com/v1/location/{city}?apiKey=YOUR_API_KEY"
    response = requests.get(api_url)
    if response.status_code == 200:
        return response.json().get("weather", "No weather information available")
    return "Error: Unable to fetch weather data."

result = get_weather("New York")
final_answer = f"The current weather in New York is: {result}"
print(final_answer)
```

| Advantage | Why |
|---|---|
| **Expressiveness** | Code can express loops, conditions and nested functions. JSON can't. One step can combine several calls. |
| **Objects** | A result such as an image can be stored in a variable and used later |
| **Generality** | Code can express anything a computer can do |
| **Familiar to LLMs** | They saw a lot of good code during training |
| **Modularity and reuse** | Generated functions can be reused across steps and tasks |
| **Easier debugging** | Code syntax errors are clear and easy to spot |
| **Direct integration** | Can call libraries and APIs directly for complex work |

Source: [^huggingface-nd-unit1] ("Actions: Enabling the Agent to Engage with Its Environment") [^huggingface-nd-unit2] ("Why use smolagents"; "Building Agents That Use Code")

⚠️ **Security:** running code an LLM wrote can be dangerous, from **prompt injection** (malicious instructions hidden in inputs) to **harmful code**. Use frameworks with built-in safeguards (the course recommends `smolagents`) and **sandboxes** ([23](23-designing-agentic-loops.md)).[^huggingface-nd-unit1] ("Actions: Enabling the Agent to Engage with Its Environment") Code agents also follow stop-and-parse: the code block has clear edges, and the final answer is printed.

## Build it

### Lab 1: an agent from scratch (no framework)

The course uses Hugging Face's **serverless inference API**: run a model with no installation. You need a Hugging Face **access token** (from hf.co/settings/tokens) saved as `HF_TOKEN`. The code in this lab is adapted from the course.[^huggingface-nd-unit1] ("Dummy Agent Library")

The labs have not been run for this book. They need a Hugging Face account, and `pip install huggingface_hub` or `pip install smolagents`. The outputs shown are the course's.

**Step 1: connect to a model.**

```python
import os
from huggingface_hub import InferenceClient

client = InferenceClient(model="moonshotai/Kimi-K2.5", token=os.environ.get("HF_TOKEN"))

output = client.chat.completions.create(
    messages=[{"role": "user", "content": "The capital of France is"}],
    max_tokens=1024,
    extra_body={'thinking': {'type': 'disabled'}},
)
print(output.choices[0].message.content)   # "Paris."
```

The course recommends the **chat method**, because it applies the right **chat template** for you ([00](00-how-llms-work.md)) and makes switching models easy.[^huggingface-nd-unit1] ("Dummy Agent Library")

**Step 2: write the system prompt.** It contains (1) **the tool descriptions** and (2) **the cycle instructions**. Shortened:

```python
SYSTEM_PROMPT = """Answer the following questions as best you can. You have access to the following tools:

get_weather: Get the current weather in a given location

The way you use the tools is by specifying a json blob.
Specifically, this json should have an `action` key (with the name of the tool to use)
and an `action_input` key (with the input to the tool going here).

The only values that should be in the "action" field are:
get_weather: Get the current weather in a given location, args: {"location": {"type": "string"}}

ALWAYS use the following format:

Question: the input question you must answer
Thought: you should always think about one action to take. Only one action at a time in this format:
Action:
$JSON_BLOB (inside markdown cell)
Observation: the result of the action. This Observation is unique, complete, and the source of truth.
... (this Thought/Action/Observation can repeat N times ...)

You must always end your output with the following format:
Thought: I now know the final answer
Final Answer: the final answer to the original input question
"""

messages = [
    {"role": "system", "content": SYSTEM_PROMPT},
    {"role": "user", "content": "What's the weather in London?"},
]
```

**Step 3: the problem, a hallucinated observation.** Call the model as-is, and it writes **everything**, including a made-up result:[^huggingface-nd-unit1] ("Dummy Agent Library")

```text
Thought: To answer the question, I need to get the current weather in London.
Action:
{"action": "get_weather", "action_input": {"location": "London"}}
Observation: The current weather in London is partly cloudy with a temperature of 12°C.   ← FAKE!
Thought: I now know the final answer.
Final Answer: The current weather in London is partly cloudy with a temperature of 12°C.
```

No tool ever ran. The model just **predicted plausible text** ([00](00-how-llms-work.md): it's a next-token predictor).

**Step 4: the fix, stop before "Observation:".**

```python
output = client.chat.completions.create(
    messages=messages,
    max_tokens=150,
    stop=["Observation:"],          # ← stop-and-parse: halt before the model invents a result
    extra_body={'thinking': {'type': 'disabled'}},
)
# Output now ends right after the Action JSON.
```

**Step 5: run the real tool and append the observation.**

```python
def get_weather(location):          # dummy tool; in real life, call an API
    return f"the weather in {location} is sunny with low temperatures. \n"

messages = [
    {"role": "system", "content": SYSTEM_PROMPT},
    {"role": "user", "content": "What's the weather in London ?"},
    {"role": "assistant",
     "content": output.choices[0].message.content + "Observation:\n" + get_weather('London')},
]

output = client.chat.completions.create(messages=messages, max_tokens=200,
                                        extra_body={'thinking': {'type': 'disabled'}})
print(output.choices[0].message.content)
# Final Answer: The weather in London is sunny with low temperatures.
```

That's one full cycle. A real agent **wraps steps 4–5 in a loop**: parse the JSON, look up the tool by name, run it, append the result, and repeat until the model writes `Final Answer:`. The course's point: **doing this by hand is tedious**, which is why agent libraries exist.[^huggingface-nd-unit1] ("Dummy Agent Library")

### Lab 2: your first agent with `smolagents`

**`smolagents`** is Hugging Face's lightweight agent library ([19](19-smolagents-and-llamaindex.md) covers it in depth). It focuses on **code agents** (`CodeAgent`): actions are code blocks, and observations are the results of running them. Under the hood it runs **the same think → act → observe cycle** as Lab 1.[^huggingface-nd-unit1] ("Let's Create Our First Agent Using smolagents")

**Setup**, following the course:[^huggingface-nd-unit1] ("Let's Create Our First Agent Using smolagents")
1. **Duplicate** the template Space `agents-course/First_agent_template` (a **Space** is a hosted app on Hugging Face; duplicating it gives you your own copy).
2. Get a Hugging Face token with **inference** permission.
3. In your Space: **Settings → Variables and Secrets → New Secret**, named `HF_TOKEN`.
4. Edit only **`app.py`**.

**Defining tools.** Two rules:
1. **Give input and output types**, as in `(timezone: str) -> str`.
2. **Write a well-formatted docstring** that describes **every argument**. `smolagents` requires it.[^huggingface-nd-unit1] ("Let's Create Our First Agent Using smolagents")

```python

The code in this lab is adapted from the course.[^huggingface-nd-unit1] ("Let's Create Our First Agent Using smolagents")
from smolagents import CodeAgent, DuckDuckGoSearchTool, InferenceClientModel, load_tool, tool
import datetime, pytz, yaml

@tool
def get_current_time_in_timezone(timezone: str) -> str:
    """A tool that fetches the current local time in a specified timezone.
    Args:
        timezone: A string representing a valid timezone (e.g., 'America/New_York').
    """
    try:
        tz = pytz.timezone(timezone)
        local_time = datetime.datetime.now(tz).strftime("%Y-%m-%d %H:%M:%S")
        return f"The current local time in {timezone} is: {local_time}"
    except Exception as e:
        return f"Error fetching time for timezone '{timezone}': {str(e)}"
```

The tool **returns an error message instead of crashing**. That error becomes a useful **observation** the agent can react to.

**Creating the agent:**

```python
from tools.final_answer import FinalAnswerTool   # comes with the template
from Gradio_UI import GradioUI                   # comes with the template

final_answer = FinalAnswerTool()
model = InferenceClientModel(                     # uses InferenceClient under the hood
    max_tokens=2096,
    temperature=0.5,
    model_id='Qwen/Qwen2.5-Coder-32B-Instruct',
)

image_generation_tool = load_tool("agents-course/text-to-image", trust_remote_code=True)

with open("prompts.yaml", 'r') as stream:         # system prompt kept in a separate file
    prompt_templates = yaml.safe_load(stream)

agent = CodeAgent(
    model=model,
    tools=[final_answer],          # add your tools here (don't remove final_answer)
    max_steps=6,                   # stopping condition: at most 6 cycles
    verbosity_level=1,
    prompt_templates=prompt_templates,
)

GradioUI(agent).launch()           # simple web chat interface
```

| Piece | Role |
|---|---|
| `CodeAgent` | The agent: runs the think → code → observe loop |
| `InferenceClientModel` | The LLM "brain", called through the serverless API |
| `tools=[...]` | The tool inventory. **`final_answer` must stay**: it's how the agent ends the loop. |
| `max_steps=6` | A **stopping condition** so it can't loop forever ([03](03-agent-loop.md)) |
| `prompts.yaml` | The **system prompt**, stored separately so it's easy to change and reuse |
| `GradioUI` | A chat web page, so you can share your agent on a Space |

Source: [^huggingface-nd-unit1] ("Let's Create Our First Agent Using smolagents")

**To extend it:** the template agent **uses no tools yet**. Add the time-zone tool, `DuckDuckGoSearchTool()` or the loaded `image_generation_tool` to `tools=[...]`, or write your own. **Adding tools gives your agent new abilities.**[^huggingface-nd-unit1] ("Let's Create Our First Agent Using smolagents")

> **Note:** The course contradicts itself here: the short code snippet imports `FinalAnswerTool` from `smolagents`, but the full `app.py` imports it from the template's own `tools/final_answer.py`. Use the full `app.py` version when working in the template Space. The course also uses different models in Lab 1 (`moonshotai/Kimi-K2.5`) and Lab 2 (`Qwen/Qwen2.5-Coder-32B-Instruct`). Any capable instruct model works.[^huggingface-nd-unit1] ("Let's Create Our First Agent Using smolagents")

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| The agent reports a tool result, but the tool never ran | Generation didn't stop after the action, so the model invented the observation[^huggingface-nd-unit1] ("Dummy Agent Library") | Pass `stop=["Observation:"]`, or use function calling |
| Nothing happens after the model "calls" a tool | The model only writes text | Your code must parse the action and run the tool |
| The parser crashes on the action | The output isn't in the fixed format | State the format in the system prompt, and return parse errors as an observation |
| `smolagents` rejects your tool, or the model misuses it | Missing types or argument descriptions | Add type hints and describe every argument in the docstring[^huggingface-nd-unit1] ("Let's Create Our First Agent Using smolagents") |
| The `smolagents` agent never finishes cleanly | `final_answer` was removed | Keep it in `tools`[^huggingface-nd-unit1] ("Let's Create Our First Agent Using smolagents") |
| Generated code damages your system | LLM-written code ran unprotected | Use built-in safeguards and a sandbox ([23](23-designing-agentic-loops.md)) |

## Playbook checklist

- [ ] Put the behavior, tool descriptions and cycle format in the **system prompt**.
- [ ] Choose how actions are written: **JSON**, **code** (more expressive, riskier) or **function calls**.
- [ ] **Stop** generation right after the action.
- [ ] Parse the action, look up the tool by name, and handle an unknown name.
- [ ] Append the real result as an **Observation**. Return errors the same way.
- [ ] Set **`max_steps`**.
- [ ] Sandbox any code the model writes.

## Practice

1. **Close the loop.** Turn steps 4–5 of Lab 1 into a `for` loop with a step limit that ends when the model writes `Final Answer:`.
2. **Add tools (from the course).** The Lab 2 agent uses no tools yet. Add the time-zone tool, `DuckDuckGoSearchTool()` or `image_generation_tool` to `tools=[...]`, then write one of your own.[^huggingface-nd-unit1] ("Let's Create Our First Agent Using smolagents")

## Sources

> **Note:** The course also has a notebook for Lab 1 ([dummy_agent_library.ipynb](https://huggingface.co/agents-course/notebooks/blob/main/unit1/dummy_agent_library.ipynb)) and a template Space for Lab 2 ([agents-course/First_agent_template](https://huggingface.co/spaces/agents-course/First_agent_template)).

[^huggingface-nd-unit1]: Hugging Face. "[Agents Course, Unit 1: Introduction to Agents](https://huggingface.co/learn/agents-course/unit1/introduction)." Hugging Face, n.d. Accessed 2026-12-22.
[^huggingface-nd-unit2]: Hugging Face. "[Agents Course, Unit 2: Frameworks for AI Agents](https://huggingface.co/learn/agents-course/unit2/introduction)." Hugging Face, n.d. Accessed 2026-12-22.
