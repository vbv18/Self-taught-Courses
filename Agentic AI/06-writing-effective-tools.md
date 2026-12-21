# Writing Effective Tools for Agents

> **In one line:** A tool is used by a model that reads, guesses and makes mistakes. Its name, inputs, description, results and errors must tell the agent what to do next.
>
> **Level:** Intermediate · **Read first:** [03](03-agent-loop.md), [04](04-agent-tool-use.md)

## The problem

An agent knows your tool only through **text**: the name, the description, the parameters and whatever the tool sends back. It can't read your source code or ask a colleague. If that text is vague, the agent picks the wrong tool, fills in wrong values or gets stuck after an error.

Better text alone can bring big gains. Anthropic says Claude Sonnet 3.5 reached state-of-the-art results on **SWE-bench Verified** (a benchmark of real GitHub issues) after **precise refinements to tool descriptions**.[^anthropic-2025-tools]

## Core concepts

### Tool definitions are prompts

[04](04-agent-tool-use.md) explains how a tool call works: you describe the tool in the API request, the model answers with a structured request (Anthropic calls it a **tool use block**), and your code runs it.[^anthropic-2024-agents] (§Appendix 2: Prompt engineering your tools)

**Key idea:** give tool definitions **as much prompt-engineering care as your main prompt.**[^anthropic-2024-agents] (§Appendix 2: Prompt engineering your tools)

### ACI vs. HCI

- **HCI (Human-Computer Interface):** how humans use software (buttons, menus). Companies spend a lot of effort on it.
- **ACI (Agent-Computer Interface):** how an *agent* uses tools. Anthropic says to put the **same effort** into ACI.[^anthropic-2024-agents] (§Appendix 2: Prompt engineering your tools)
- **Analogy:** You wouldn't give a new employee a machine with unlabeled buttons. Don't give your agent tools with unclear names either.

### Rule 1: choose formats that are easy for the model

The same action can often be written in several formats, and some are much harder for an LLM:

| Harder for the model | Why | Easier alternative |
|---|---|---|
| File edit as a **diff** | The model must count changed lines for the header *before* writing the new code | Rewrite the whole file |
| Code **inside JSON** | Newlines and quotes need extra **escaping** (`\n`, `\"`) | Code inside Markdown code blocks |

Source: [^anthropic-2024-agents] (§Appendix 2: Prompt engineering your tools)

**Tips from Anthropic:**[^anthropic-2024-agents] (§Appendix 2: Prompt engineering your tools)

- Give the model **enough tokens to "think"** before it commits to an answer. (A **token** is a small chunk of text, about a word or part of a word. More room to think means less chance of writing itself into a corner.)
- Keep formats **close to text that occurs naturally on the internet**, because that is what the model has seen most.
- Avoid **formatting "overhead"**, like counting thousands of lines or escaping code strings.

> **Why formats matter so much:** Lilian Weng lists the **unreliable natural-language interface** as a core agent challenge. Models make formatting errors, so much early agent code (such as AutoGPT) was just parsing output. See [chapter 24](24-agent-case-studies-and-challenges.md).[^weng-2023-agents] (§Challenges)

### Rule 2: make tools obvious

- **Put yourself in the model's shoes.** Is it obvious how to use this tool from its description and parameters alone? If you'd have to think hard, so will the model.[^anthropic-2024-agents] (§Appendix 2: Prompt engineering your tools)
- A good tool definition often includes **example usage**, **edge cases**, **input format requirements** and **clear boundaries from other tools**.[^anthropic-2024-agents] (§Appendix 2: Prompt engineering your tools)
- **Rename parameters and rewrite descriptions** to make them clearer. Write them like a great **docstring** (code documentation) for a **junior developer**. This matters most when many tools look similar.[^anthropic-2024-agents] (§Appendix 2: Prompt engineering your tools)

```python
# Unclear
{"name": "proc", "description": "Processes data", "parameters": {"p": "string"}}

# Clear
{"name": "read_file",
 "description": "Return the full text of one file. Use list_dir first if you "
                "don't know the path. Does not work on folders.",
 "parameters": {"absolute_path": "Absolute path, e.g. /repo/src/app.py"}}
```

### Rule 3: test, then poka-yoke

- **Test how the model uses your tools.** Run many example inputs in a prompt-testing tool such as Anthropic's workbench ([Claude Platform](https://platform.claude.com/workspaces/default/messages/playground)). Look at the mistakes and improve the tools.[^anthropic-2024-agents] (§Appendix 2: Prompt engineering your tools)
- **Poka-yoke your tools.** *Poka-yoke* is a Japanese term for "mistake-proofing". Design things so errors are hard to make, like a USB plug that only fits one way. For tools, change the arguments so that mistakes become **hard or impossible**.[^anthropic-2024-agents] (§Appendix 2: Prompt engineering your tools)

**Real example from Anthropic (SWE-bench agent):** the team spent **more time improving tools than the overall prompt**. The model kept making mistakes with **relative file paths** (like `src/app.py`) after it had moved out of the root directory. The fix was to make the tool **require absolute paths** (like `/repo/src/app.py`). After that, the model used it **flawlessly**.[^anthropic-2024-agents] (§Appendix 2: Prompt engineering your tools)

### A tool is a new kind of contract

- **Deterministic** system: the same input always gives the same output. Normal code works this way.
- **Non-deterministic** system: the same input can lead to different behavior. Agents work this way.

A normal function is a contract between two deterministic systems. `getWeather("NYC")` fetches New York's weather the same way every time. A **tool** is a contract between a **deterministic system and a non-deterministic agent**. Asked *"Should I bring an umbrella today?"*, an agent might:
- call the weather tool,
- answer from general knowledge,
- ask which city you're in, or
- **hallucinate** (make something up) or misunderstand the tool.[^anthropic-2025-tools] (§What is a tool?)

So don't write tools the way you'd write an API for other developers. **Design them for agents.**[^anthropic-2025-tools] (§What is a tool?)

- **Analogy:** A vending machine's internal wiring can assume exact signals. Its front panel can't, because people press odd buttons. A tool is the front panel.
- **Good news:** Anthropic finds that tools that are easy for agents to use are also surprisingly easy for humans to understand.[^anthropic-2025-tools] (§What is a tool?)

### The five places you talk to the agent

This is a map for the rest of the chapter:

| Part | When the agent reads it | Question it must answer |
|---|---|---|
| **Name** | When choosing a tool | Which tool is this? |
| **Description** | When choosing a tool | What does it do, and when should I use it? |
| **Input schema** | When filling in arguments | What exactly do I pass? |
| **Response** | After a successful call | What did I learn, and what can I do next? |
| **Error message** | After a failed call | What went wrong, and how do I fix it? |

### First, choose the right tools

Good names can't rescue a bad set of tools. **More tools don't always give better results.** A common mistake is to **wrap every existing API endpoint** as a tool. (An *endpoint* is one operation a service offers, such as "list users".)[^anthropic-2025-tools] (§Choosing the right tools for agents)

Why this fails: agents have different **affordances** from normal software, meaning they see and use possible actions differently. Computer memory is cheap and plentiful. An agent's **context** (the text it can process at once) is limited.[^anthropic-2025-tools] (§Choosing the right tools for agents)

- **Analogy:** To find a friend in an address book, you jump to the right letter. You don't read every page. A `list_contacts` tool forces the agent to read every page, **token by token** (a *token* is a small chunk of text). `search_contacts` or `message_contact` lets it jump.[^anthropic-2025-tools] (§Choosing the right tools for agents)

Build **a few thoughtful tools for high-impact workflows**, then add more. One tool can **combine several steps** internally:

| Instead of… | Build… | Why it's better |
|---|---|---|
| `list_users` + `list_events` + `create_event` | `schedule_event` | Finds a free time and books it in one call |
| `read_logs` | `search_logs` | Returns only relevant lines, plus some surrounding context |
| `get_customer_by_id` + `list_transactions` + `list_notes` | `get_customer_context` | Gathers recent, relevant customer information at once |

Source: [^anthropic-2025-tools] (§Choosing the right tools for agents)

Each tool still needs **one clear, distinct purpose**. Too many tools, or overlapping ones, distract the agent.[^anthropic-2025-tools] (§Choosing the right tools for agents) **Overlap can matter more than the count:** OpenAI's guide reports that some agents handle **more than 15** clear, distinct tools, while others struggle with **fewer than 10** that overlap.[^openai-nd-agents] (p. 16) To test whether a tool earns its place, use an ablation study ([chapter 04](04-agent-tool-use.md), "Tool selection").

### Tool names: use namespaces

An agent may see **hundreds of tools** from dozens of **MCP servers** (programs that offer tools through the Model Context Protocol, a shared standard; see [chapter 04](04-agent-tool-use.md)). Suppose two servers both offer a tool called `search`. Which one should it use?[^anthropic-2025-tools] (§Namespacing your tools)

**Namespacing** means grouping related tools under a common label in the name.

- **Analogy:** Phone contacts saved as "Ravi Plumber" and "Ravi Office" instead of two entries called "Ravi".

| Group by | Examples |
|---|---|
| **Service** | `asana_search`, `jira_search` |
| **Service + resource** | `asana_projects_search`, `asana_users_search` |

Source: [^anthropic-2025-tools] (§Namespacing your tools)

**Prefix or suffix?** `asana_search` puts the label first (prefix). `search_asana` puts it last (suffix). Anthropic found the choice has a **real effect** on tool-use scores, and the effect **differs between LLMs**. There is no universal winner, so **test both**. Some MCP clients add a prefix for you.[^anthropic-2025-tools] (§Namespacing your tools)

**Match names to how people divide up the work.** Then you need fewer tools, fewer descriptions fill the context, and the agent has fewer chances to go wrong.[^anthropic-2025-tools] (§Namespacing your tools)

### Input schemas: make correct calls easy

An **input schema** is the formal list of a tool's parameters: their names, types, and which are required.

- **Analogy:** A good paper form. "Date of birth (DD/MM/YYYY)" gets better answers than a box labeled "Date".

**Rule 1: use names with only one meaning.** Anthropic's example is `user_id` instead of `user`. With `user`, the agent has to guess: a name, an email or an ID?[^anthropic-2025-tools] (§Prompt-engineering your tool descriptions)

**Rule 2: enforce the rules with a strict data model.** Anthropic says to describe expected inputs clearly *and* enforce them.[^anthropic-2025-tools] (§Prompt-engineering your tool descriptions) A **strict data model** rejects input that doesn't match. In practice that means types, required fields and **enums** (a fixed list of allowed values).

**Rule 3: choose sensible defaults**, especially for parameters that control how much data comes back (see "Large responses" below).

*Made-up example:*

```python
# Vague: what is "user"? What can "fmt" be? How many results?
{"user": {"type": "string"}, "fmt": {"type": "string"}, "n": {"type": "integer"}}

# Clear and strict (JSON Schema, a standard way to describe data)
{
  "type": "object",
  "properties": {
    "user_id": {
      "type": "string",
      "pattern": "^[0-9]{16}$",
      "description": "16-digit user ID, e.g. '1928298149291729'. Not an email or a name. "
                     "If you don't have it, call asana_users_search first."
    },
    "response_format": {
      "type": "string",
      "enum": ["concise", "detailed"],
      "default": "concise",
      "description": "'detailed' adds the IDs needed for follow-up calls."
    }
  },
  "required": ["user_id"],
  "additionalProperties": False        # reject parameters we didn't define
}
```

### Tool descriptions: write for a new hire

Anthropic calls this **one of the most effective ways to improve tools**. Descriptions are loaded into the agent's context, so they steer its behavior.[^anthropic-2025-tools] (§Prompt-engineering your tool descriptions)

- **Analogy:** Explain the tool to someone on their first day. You know many things without noticing that you know them. They don't.[^anthropic-2025-tools] (§Prompt-engineering your tool descriptions)

**Write down what you normally leave unsaid:**

| Hidden knowledge | Example line for the description *(made-up)* |
|---|---|
| **Special query formats** | "Dates use YYYY-MM-DD. Filter by sender with `from:@name`." |
| **Niche terms** | "A *thread* is a message plus all its replies." |
| **How resources relate** | "Each task belongs to one project. Get `project_id` from `asana_projects_search`." |
| **Expected inputs and outputs** | "Returns up to 20 matches, newest first." |

Adapted from: [^anthropic-2025-tools] (§Prompt-engineering your tool descriptions)

**Before and after** *(made-up)*:

```text
❌ search: "Searches Slack."

✅ slack_messages_search:
   "Search Slack messages by keyword. Use this to find past discussions.
    To read every reply in one thread, use slack_thread_read instead.
    Returns up to 20 matches, newest first. If there are too many,
    narrow the search with channel_name or start_date (YYYY-MM-DD)."
```

**Real example: small wording, big effect.** When Anthropic launched Claude's web search tool, Claude kept adding **`2025`** to its search queries for no good reason. This skewed the results. The fix was a **better tool description**, not new code.[^anthropic-2025-tools] (§Analyzing results)

**For MCP servers:** you can also add **tool annotations**. These are labels that show which tools make **destructive changes** or need **open-world access** (they reach outside systems).[^anthropic-2025-tools] (§Prompt-engineering your tool descriptions)

### Responses: return meaning, not raw data

Return only **high-signal** information: things that help the agent decide what to do next.[^anthropic-2025-tools] (§Returning meaningful context from your tools)

| Avoid (low-level) | Prefer (meaningful) |
|---|---|
| `uuid` | `name` |
| `256px_image_url` | `image_url` |
| `mime_type` | `file_type` |

Source: [^anthropic-2025-tools] (§Returning meaningful context from your tools)

A **UUID** is a long random-looking identifier, such as `3f2b8c1e-…`. Agents handle natural names much better. Anthropic found that replacing UUIDs with **meaningful names, or even simple numbers (0, 1, 2…)**, made Claude noticeably more precise at finding information, because it **hallucinated less**.[^anthropic-2025-tools] (§Returning meaningful context from your tools)

- **Analogy:** "The blue house next to the bakery" is easier to pass on correctly than a 36-character plot number.

**But the next call may need an ID.** For example, `search_user(name='jane')` → `send_message(id=12345)`. The solution is a **`response_format`** parameter, so the agent chooses:[^anthropic-2025-tools] (§Returning meaningful context from your tools)

```typescript
enum ResponseFormat {
   DETAILED = "detailed",
   CONCISE = "concise"
}
```

Anthropic's Slack example (one result shown from each):[^anthropic-2025-tools] (§Returning meaningful context from your tools)

```text
detailed (206 tokens)                        concise (72 tokens)
=== Result 1 of 89 ===                       1. #dev - @jane.doe: Found a critical
Channel: #dev (C1234567890)                     bug in the login flow. [Jan 15]
From: @jane.doe (U123456789)
Time: 2024-01-15 10:30:45 UTC
TS: 1705316445.123456
Text: Found a critical bug in the login flow.
```

- **Concise** uses about **⅓ of the tokens**. It's good for reading many messages.[^anthropic-2025-tools] (§Returning meaningful context from your tools)
- **Detailed** includes the channel ID, user ID and `thread_ts` (the thread's identifier). The agent needs `thread_ts` to fetch replies.[^anthropic-2025-tools] (§Returning meaningful context from your tools)
- You can add more formats, similar to **GraphQL**, a query language where the caller picks exactly which fields to receive.[^anthropic-2025-tools] (§Returning meaningful context from your tools)

**XML, JSON or Markdown?** The structure affects results too, and **no single format always wins**. LLMs tend to do better with formats that resemble their training data. Test on your own tasks.[^anthropic-2025-tools] (§Returning meaningful context from your tools)

### Large responses: limit them, then guide the agent

Useful information can still be too much. For any tool that could return a lot, combine these, with **sensible defaults**:

| Technique | Meaning |
|---|---|
| **Pagination** | Return one page at a time |
| **Range selection** | Return only a chosen part, such as lines 100–200 |
| **Filtering** | Return only items that match a condition |
| **Truncation** | Cut the output off at a limit |

Source: [^anthropic-2025-tools] (§Optimizing tool responses for token efficiency)

For scale: **Claude Code limits tool responses to 25,000 tokens by default** (as of the article, September 2025).[^anthropic-2025-tools] (§Optimizing tool responses for token efficiency)

**Never cut off silently.** Say that you did, and suggest a better next step. Anthropic's Stripe example does this well (shortened):[^anthropic-2025-tools] (§Optimizing tool responses for token efficiency)

```text
Found **2,847 transactions** matching your query.
The results are truncated. Showing first 3 results:
  ...table of 3 rows...

**Summary of all 2,847 results:**
- Total Revenue: $458,291.00
- Date Range: Jan 1 - Jan 15, 2024

## To refine these results, you can:
- **Search for specific vendors**: Use `transactions_search(payee: "Acme Corp")`
- **Filter by amount range**: Use `transactions_search(minAmount: 1000, maxAmount: 5000)`
- **Get next page**: Use `transactions_search(query: <query>, page: 2)`
```

It gives the **total**, admits the **cut**, adds a **summary** and shows **exact calls** to try next. You can also tell the agent directly to prefer **many small, targeted searches** over one broad one.[^anthropic-2025-tools] (§Optimizing tool responses for token efficiency)

### Error messages: teach the fix

For an agent, an error message is **an instruction for its next attempt**. Make it **specific and actionable**, not an opaque code or a **traceback** (the raw list of code lines that led to a crash).[^anthropic-2025-tools] (§Optimizing tool responses for token efficiency)

- **Analogy:** "Error 422" on a locked door doesn't help. "This entrance is closed. Use the door on Main Street" does.

In Anthropic's example, the agent passes an **email** where a **user ID** is needed: `user_info(userId: "john.doe@acme.corp")`.[^anthropic-2025-tools] (§Optimizing tool responses for token efficiency)

**❌ Unhelpful:**

```json
{"error": {"code": "RESOURCE_NOT_FOUND", "status": 422, "message": "Invalid value",
           "details": {"field": "userId", "value": "john.doe@acme.corp",
                       "type": "invalid_value"}}}
```

It names the bad field, but not what a good value looks like or where to get one.

**✅ Helpful:**

```text
# Resource Not Found: Invalid `userId`

## Error Summary
Your request to `/api/user/info` failed because the `userId` `john.doe@acme.corp`
does not exist or is in the wrong format.

## Valid User IDs
Examples:
- `1928298149291729`
- `9381719375914731`

## Resolving a User ID
- Call user_search()
```

**The pattern to copy:**

1. **What failed:** the parameter and the value it received.
2. **Why:** doesn't exist, or wrong format.
3. **What a correct value looks like:** a real example.
4. **What to do next:** the exact tool to call.

## How it works

### Prototype, evaluate, improve

You can't fully predict what agents will find easy. So build a first version, measure it and improve it.[^anthropic-2025-tools] (§How to write tools)

```mermaid
flowchart LR
    P[1. Build a<br/>quick prototype] --> G[2. Write realistic<br/>eval tasks]
    G --> R[3. Run agents<br/>on the tasks]
    R --> A[4. Read transcripts<br/>and metrics]
    A --> I[5. Improve names, schemas,<br/>descriptions, errors]
    I --> R
    I --> H[6. Confirm on a<br/>held-out test set]
```

Adapted from: [^anthropic-2025-tools] (§How to write tools)

**1. Build a prototype.** If a coding agent such as Claude Code writes it, give it the docs for the libraries you use. Many sites offer an `llms.txt` file, which is documentation in plain text for LLMs. To try the tools yourself:
- Wrap them in a **local MCP server** and connect it to Claude Code with `claude mcp add <name> <command> [args...]`.
- Or connect it to the Claude Desktop app (Settings > Developer; Desktop extensions go under Settings > Extensions).
- Or pass the tools directly in Anthropic API calls.[^anthropic-2025-tools] (§Building a prototype)

**2. Write realistic tasks.** An **evaluation (eval)** is a set of test tasks with checkable results. Base them on real work and realistic data. Strong tasks may need many tool calls, even dozens.[^anthropic-2025-tools] (§Generating evaluation tasks)

| ❌ Weak | ✅ Strong |
|---|---|
| "Schedule a meeting with jane@acme.corp next week." | Meet Jane next week about the Acme Corp project. Attach the notes from the last planning meeting and book a room. |
| "Search the payment logs for `purchase_complete` and `customer_id=9182`." | Customer 9182 was charged three times for one purchase. Find the log entries and check whether others were affected. |

Adapted from: [^anthropic-2025-tools] (§Generating evaluation tasks)

Weak tasks **give away the answer**: the exact email, the exact log filter. Strong tasks make the agent work it out.

Give each task a **verifiable outcome**. The check can be an exact text match or an LLM judge. Don't fail correct answers over formatting or wording. You can also list the tools you *expect* to be used, but allow for **other valid paths**.[^anthropic-2025-tools] (§Generating evaluation tasks)

**3. Run it in code.** Use a simple agent loop for each task ([chapter 03](03-agent-loop.md)). Ask the agent to write its **reasoning and feedback before** each tool call. This can trigger **chain-of-thought** (step-by-step reasoning, [chapter 09](09-planning.md)) and shows you *why* it chose a tool. With Claude, **interleaved thinking** (thinking between tool calls) does something similar.[^anthropic-2025-tools] (§Running the evaluation)

**4. Read the results.** Besides accuracy, track run time, number of tool calls, tokens used and tool errors. Then look for the cause:[^anthropic-2025-tools] (§Running the evaluation)

| What you see | What to try |
|---|---|
| Many **invalid-parameter errors** | Clearer descriptions or better examples |
| Many **redundant calls** | Adjust page sizes or token limits |
| The **same chain of calls** again and again | Combine them into one tool |
| **Odd values** in arguments (like the added `2025`) | Fix the description |

Source: [^anthropic-2025-tools] (§Analyzing results)

**Read the raw transcripts too**, not only the agent's own explanation. What it **leaves out** can matter more than what it says.[^anthropic-2025-tools] (§Analyzing results)

**5. Let an agent help.** Paste the transcripts into Claude Code and ask it to improve the tools. It can change many at once and keep names and descriptions consistent. Most of Anthropic's advice came from doing this on Anthropic's internal tools.[^anthropic-2025-tools] (§Collaborating with agents)

**6. Check on a held-out test set.** These are tasks you **never** used while improving the tools. They catch **overfitting**, where tools get good at your practice tasks but not at new ones. Anthropic's held-out results were read from charts in the article, so the page text can't confirm them **[citation needed]**:

| Internal tools | Human-written | Claude-optimized |
|---|---|---|
| **Slack** | 67.4% | **80.1%** |
| **Asana** | 79.6% | **85.7%** |

Source: [^anthropic-2025-tools] (§Collaborating with agents)

## Build it

A small tool that puts the ideas together *(made-up code, runs on plain Python)*. It works, but one part is bad on purpose: Practice 1 asks you to fix it.

```python
USERS = {"1928298149291729": {"name": "John Doe", "team": "Payments"}}

TOOL = {
    "name": "asana_users_get",                       # namespaced: service + resource
    "description": (
        "Get one Asana user's profile (name and team). "
        "Needs a user_id. If you only have a name or an email, "
        "call asana_users_search first."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "user_id": {"type": "string",
                        "description": "16-digit ID, e.g. '1928298149291729'."},
            "response_format": {"type": "string", "enum": ["concise", "detailed"],
                                "default": "concise",
                                "description": "'detailed' also returns the user_id."},
        },
        "required": ["user_id"],
        "additionalProperties": False,
    },
}

def user_id_error(user_id: str) -> str:
    """Return the message the agent reads when user_id is wrong."""
    return "Error 422"                               # unhelpful on purpose

def asana_users_get(user_id: str, response_format: str = "concise") -> str:
    user = USERS.get(user_id)
    if user is None:
        return user_id_error(user_id)                # the agent reads this and retries
    text = f"{user['name']} ({user['team']} team)"
    return f"{text}, user_id: {user_id}" if response_format == "detailed" else text

print(asana_users_get("1928298149291729"))           # John Doe (Payments team)
print(asana_users_get("john.doe@acme.corp"))         # Error 422
```

### In LangGraph: your Python function *is* the interface

In LangChain and LangGraph, you rarely write the JSON schema by hand. The **`@tool` decorator** (a line above a function that adds behavior to it) builds it from your code. So ordinary Python choices become what the agent reads:

| You write in Python | The agent sees |
|---|---|
| Function name | Tool **name** |
| **Docstring** (the text in `"""..."""`) | Tool **description**. The LLM uses it to decide **which tool fits**. |
| Parameter names and **type hints** | **Input schema** |
| Returned value | **Response** or **error message** |

Source: [^campusx-2025-tools] (16:02)

**Example: a calculator tool.** The CampusX version (shortened):[^campusx-2025-tools] (15:24) [^campusx-2025-tutorials]

```python
from langchain_core.tools import tool

@tool
def calculator(first_num: float, second_num: float, operation: str) -> dict:
    """
    Perform a basic arithmetic operation on two numbers.
    Supported operations: add, sub, mul, div
    """
    ...   # if/elif for each operation
    return {"error": f"Unsupported operation '{operation}'"}
```

**What it does well:** clear parameter names, a docstring that lists the options, and errors **returned as data** instead of a crash. **What can be clearer:** `operation: str` accepts *any* text, so only the docstring stops the agent from sending `"multiply"` or `"*"`.

**A stricter version** *(our change, using Rule 2 from "Input schemas")*:

```python
from typing import Literal
from langchain_core.tools import tool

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

print(calculator.args_schema.model_json_schema())    # see exactly what the agent gets
```

- **`Literal`** (a type that allows only the listed values) becomes an **enum** in the schema. The allowed values are now a **rule**, not just a request.
- If the agent still sends `"multiply"`, LangGraph's `ToolNode` (the node that runs tools) replies: *"operation: Input should be 'add', 'sub', 'mul' or 'div'. Please fix the error and try again."* You get a useful error message for free. The message is shortened.

> **Note:** Our test, LangGraph 1.3.3: `ToolNode` returned this message for `"multiply"`.
- The docstring says **which number comes first**. Otherwise the agent has to guess for `sub` and `div`.

**Prebuilt or custom?** Check for a ready-made tool first, such as LangChain's `DuckDuckGoSearchRun` for web search. Write your own for your own needs.[^campusx-2025-tools] (2:59)

**Where this fits in a graph:** [chapter 12](12-langgraph-control-flow.md), Example 5, connects these tools to a chatbot.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| The agent chains many small calls or reads everything | You wrapped each API endpoint as a tool | Build tools around tasks, and combine steps that go together[^anthropic-2025-tools] (§Choosing the right tools for agents) |
| The agent picks the wrong tool, or uses the right one badly | The description is treated as documentation, not as a prompt | Rewrite it for a new hire: formats, terms, limits, when not to use it[^anthropic-2025-tools] (§Prompt-engineering your tool descriptions) |
| Wrong values in a parameter such as `user` | The name has several meanings | Use a name with one meaning, such as `user_id`[^anthropic-2025-tools] (§Prompt-engineering your tool descriptions) |
| The agent sends an option that doesn't exist | The options are only listed in the docstring | Put them in the type with `Literal` |
| Context fills up after a few calls | The tool returns everything, just in case | Return `concise` by default. Paginate, filter or truncate with guidance.[^anthropic-2025-tools] (§Optimizing tool responses for token efficiency) |
| The agent repeats a failing call | The error is only a code | Say what failed, why, what is valid and what to do next[^anthropic-2025-tools] (§Optimizing tool responses for token efficiency) |
| A follow-up call fails for lack of an ID | IDs were removed from every response | Offer IDs through a `detailed` format[^anthropic-2025-tools] (§Returning meaningful context from your tools) |
| A naming style or format from a blog post makes results worse | The best choice depends on the model and the task | Test prefix vs. suffix, and JSON vs. XML vs. Markdown, on your own evals[^anthropic-2025-tools] (§Namespacing your tools) |

## Playbook checklist

- [ ] **Name:** does it show the service and resource? Could it be confused with another tool?
- [ ] **Schema:** does each parameter name have only one meaning? Are types, enums and required fields enforced?
- [ ] **Description:** would a new hire know when to use it, and when not to?
- [ ] **Response:** does it use names instead of raw IDs? Is its size limited, with guidance when cut?
- [ ] **Errors:** does each one say what failed, why, what is valid and what to do next?
- [ ] **Eval:** did you measure the change, rather than trust your gut?

## Practice

1. **Fix the error message.** Rewrite `user_id_error` in the example so it follows the four-part pattern from "Error messages": what failed, why, a valid example, and which tool to call next.
2. **Harden a schema.** Take one tool you use. Replace every free-text option with `Literal`, then print `args_schema.model_json_schema()` and check what the agent sees.

## Sources

> **Note:** Examples marked *made-up* are ours, not from the sources.

[^anthropic-2024-agents]: Anthropic. "[Building effective agents](https://www.anthropic.com/research/building-effective-agents)." Anthropic, 2024-12-19. Accessed 2026-12-22.
[^anthropic-2025-tools]: Anthropic. "[Writing effective tools for AI agents](https://www.anthropic.com/research/writing-tools-for-agents)." Anthropic, 2025-09-11. Accessed 2026-12-22.
[^campusx-2025-tools]: CampusX. "[Tools in LangGraph \| Agentic AI using LangGraph \| CampusX](https://youtu.be/_UuUigoM9MA)." CampusX, 2025-08-24. Video.
[^campusx-2025-tutorials]: CampusX. "[langgraph-tutorials](https://github.com/campusx-official/langgraph-tutorials)." Commit d700de2, 2025-12-16.
[^openai-nd-agents]: OpenAI. "[A Practical Guide to Building Agents](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)." OpenAI, n.d. Accessed 2026-12-22.
[^weng-2023-agents]: Lilian Weng. "[LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)." Lil'Log, 2023-06-23. Accessed 2026-12-22.
