# Designing Agentic Loops

> **In one line:** A coding agent can solve many problems by trying again and again, if you give it a clear goal, the right tools and a safe place to work.

*Before this note:* [03 — Autonomous Agents and Tool Design](03-agent-loop.md) (tools in a loop) and [21 — Guardrails and Human Oversight](21-guardrails-and-human-oversight.md).

## Why it matters

Other chapters cover how to **build** agents. This one is about **using** a coding agent well. A **coding agent**, such as Claude Code or OpenAI's Codex CLI, can write code, **run it**, see the errors and fix them.[^willison-2025-loops]

Simon Willison argues that **designing agentic loops** is a critical new skill. The agent supplies the effort. You design the setup.[^willison-2025-loops]

## Core concepts

### 1. Agents as brute-force problem solvers

Willison's definition: an LLM agent is something that **"runs tools in a loop to achieve a goal"**.[^willison-2025-loops]

**Brute force** means trying many options until one works. If you can turn your problem into **a clear goal** plus **tools that can move toward it**, a coding agent can often get there this way.[^willison-2025-loops]

- **Analogy:** Trying every key on a big key ring. It's dull, but it works if you can tell when the door opens and wrong keys do no harm.
- **Example:** "Make this test pass." The agent edits, runs the test, reads the error and repeats.

An agentic loop has four parts to design:

```mermaid
flowchart LR
    G[1. Clear goal<br/>and success check] --> A[Agent tries something]
    T[2. Right tools] --> A
    S[3. Safe environment] --> A
    C[4. Limited credentials] --> A
    A --> Q{Goal met?}
    Q -->|No: read the result| A
    Q -->|Yes| D([Done])
```

### 2. YOLO mode: fast but dangerous

By default, coding agents **ask your approval for almost every command**. This is safer but tedious, and it makes brute force much less effective, since the loop keeps stopping for you.[^willison-2025-loops] (§The joy of YOLO mode)

**YOLO mode** ("you only live once") is Willison's name for the setting where **everything is approved automatically**. In Claude Code, the option is `--dangerously-skip-permissions`.[^willison-2025-loops] (§The joy of YOLO mode)

- **Analogy:** Letting a robot vacuum run while you're out. It gets far more done, but first you pick the valuables up off the floor.

Why it's dangerous: an agent's most powerful tool is "run this command in the **shell**" (the text interface that controls a computer). A rogue agent can do **anything you could do** there. It might simply decide badly, or fall for **prompt injection** ([chapter 21](21-guardrails-and-human-oversight.md)). Willison quotes Solomon Hykes: *"An AI agent is an LLM wrecking its environment in a loop."*[^willison-2025-loops] (§The joy of YOLO mode)

**Three main risks:**

| Risk | Example |
|---|---|
| **Damaging commands** | Deletes or corrupts files you care about |
| **Exfiltration** (stealing data) | Sends out source code, or secrets stored in **environment variables** (settings that programs can read) |
| **Using your machine to attack others** | Joins a **DDoS** (flooding a site with traffic) or hides where an attack came from |

Source: [^willison-2025-loops] (§The joy of YOLO mode)

### 3. Three ways to run it

| Option | How it works | Willison's view |
|---|---|---|
| **1. Sandbox** | Limit which files, secrets and network connections the agent can reach, for example with **Docker** (which runs programs in isolated *containers*) | A reasonable risk for most people, even though **container escapes** (breaking out of the container) exist |
| **2. Someone else's computer** | Run it on a cloud machine such as **GitHub Codespaces** | His **favorite**. Worst case: code in that environment leaks, or bad code is pushed to the linked repository |
| **3. Take the risk** | Run it anyway, avoid sources of malicious instructions and hope to catch mistakes in time | What **most people** do |

Source: [^willison-2025-loops] (§The joy of YOLO mode)

**Control the network.** Anthropic's documentation, quoted in the post, advises running this mode **in a container without internet access**. If the agent needs some access, allow only a **list of trusted hosts**. Then stolen data has far fewer places to go.[^willison-2025-loops] (§The joy of YOLO mode)

> **Note:** Coding agents also include their own sandboxing. In September 2025, Willison hadn't found its documentation convincing enough to trust it.[^willison-2025-loops] (§The joy of YOLO mode) This changes quickly, so check the current docs.

### 4. Pick the right tools

**Think in shell commands.** You can add tools through **MCP** ([chapter 04](04-agent-tool-use.md)), but Willison usually finds commands more productive, because coding agents are very good at running them.[^willison-2025-loops] (§Picking the right tools for the loop)

**Document them in `AGENTS.md`,** a file of instructions that coding agents read. One example is often enough. His was for `shot-scraper`, his screenshot tool:[^willison-2025-loops] (§Picking the right tools for the loop)

```markdown
To take a screenshot, run:

shot-scraper http://www.example.com/ -w 800 -o example.jpg
```

From this, the agent works out how to change the URL and file name by itself.[^willison-2025-loops] (§Picking the right tools for the loop)

- **Analogy:** Show a new colleague one filled-in form and they can fill in the next.

**Use well-known tools.** Good models already know many of them. "Use playwright python" (browser automation) or "use ffmpeg" (audio and video) is often enough. Because the agent is **in a loop**, it can usually recover from early mistakes.[^willison-2025-loops] (§Picking the right tools for the loop)

**Expect installs.** With network access, the agent may download packages from **PyPI** or **NPM** (public libraries of Python and JavaScript code). Run it where those installs can't break your main computer.[^willison-2025-loops] (§Picking the right tools for the loop)

### 5. Give out tightly limited credentials

**Credentials** are secrets that give access, such as passwords and **API keys**. The best choice is to give **none**, since much work doesn't need them. When it does:[^willison-2025-loops] (§Issuing tightly scoped credentials)

1. **Use test or staging environments.** **Staging** is a copy of the real system for trying things out, so damage stays contained.
2. **Set a tight budget limit** on any credential that can spend money.

- **Analogy:** Give a teenager a prepaid card with a small balance, not your credit card.

**Willison's real example:** he wanted to study slow start-up times for an app hosted on Fly.io. Claude Code needed to edit, deploy and time the app repeatedly. So he:[^willison-2025-loops] (§Issuing tightly scoped credentials)
1. Created a **separate organization** just for this test.
2. Set a **$5 budget**.
3. Issued an API key for that organization. On Fly, such a key can only create or change apps **inside it**.
4. Let Claude Code run freely.

The results themselves weren't remarkable, but this project showed him that designing the loop is an important skill.[^willison-2025-loops] (§Issuing tightly scoped credentials)

## How it works: when to design a loop

Look for two things: **clear success criteria**, and a solution that needs **trial and error**. A strong sign is thinking *"ugh, I'm going to have to try a lot of variations here."*[^willison-2025-loops] (§When to design an agentic loop)

| Problem | What the agent repeats | How it knows it worked |
|---|---|---|
| **Debugging** | Investigate and change code | The failing test passes |
| **Slow SQL query** | Add and drop **indexes** (lookup structures that speed up searches) in an isolated database | The measured time drops |
| **Upgrading dependencies** (the libraries your code uses) | Upgrade and fix what breaks. Give it the release notes | The test suite passes |
| **Shrinking a Docker container** | Try base images and edit the Dockerfile | It's smaller **and** tests still pass |

Source: [^willison-2025-loops] (§When to design an agentic loop)

**The common theme is automated tests.** A good test suite hugely increases what you get from a coding agent, because it tells the loop whether it's getting closer. If you don't have one, LLMs are good at helping you write it.[^willison-2025-loops] (§When to design an agentic loop)

## Examples / hands-on

A loop plan you can copy *(made-up, using the post's advice)*:

```text
Goal:         Cut the /report query to under 200 ms. All tests must still pass.
Check:        run ./benchmark.sh, then pytest
Tools:        psql, benchmark.sh (one example of each in AGENTS.md)
Environment:  Docker container, no internet
Data:         copy of the database with fake customers
Credentials:  test database only
Limits:       stop after 20 attempts, then report what was tried
```

**Check yourself:** which of these suits an agentic loop?
- (a) Design a logo that your team likes.
- (b) Upgrade 30 libraries in a project with strong tests.
- (c) Upgrade 30 libraries in a project with no tests.

*Answers:* (b) fits well. (a) is weak, because a person must judge every attempt. (c) isn't ready: write tests first.

## Common mistakes & misconceptions

- **Running YOLO mode on your main computer with real secrets.** It's common, but it's the riskiest option.
- **"It's only writing code, so it's harmless."** It can run any shell command.
- **Using your normal API keys.** Make separate ones with limited access and a budget.
- **A vague goal.** "Make it better" gives the loop nothing to check.
- **Long tool instructions.** One good example is often enough.
- **"A container makes it perfectly safe."** It lowers the risk but doesn't remove it. Limit network access and secrets too.

## Key takeaways

- An agent **runs tools in a loop to achieve a goal**. Your job is to design that loop.
- **YOLO mode** makes brute force effective, but risks damage, stolen data and misuse of your machine.
- Reduce the risk with a **sandbox** or **someone else's computer**, and restrict the network.
- Prefer **shell commands**, with a short example in **`AGENTS.md`**.
- Give **no credentials** if you can. Otherwise use **staging** access and a **tight budget**.
- Best fit: **clear success criteria plus trial and error**.
- **Automated tests** make coding agents far more useful.

## Sources

> **Note:** Willison calls this a very new area,[^willison-2025-loops] (§This is still a very fresh area) so expect the advice to develop. Examples marked *made-up* are not from the post.

[^willison-2025-loops]: Simon Willison. "[Designing agentic loops](https://simonwillison.net/2025/Sep/30/designing-agentic-loops/)." simonwillison.net, 2025-09-30. Accessed 2026-12-22.
