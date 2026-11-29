# Agentic-Content-Creator

A content writer built from AI agents. It picks blog or LinkedIn, does its own research, flags anything it can't back up, and keeps revising until you're happy.

![CI](https://github.com/Surya0070305/agentic-content-creator/actions/workflows/ci.yml/badge.svg)

## What it does

You type a request such as *"Write a blog post about electric vehicles in Indian cities"*. The system then:

1. **Checks the request.** Length limits, toxicity, PII (emails and phone numbers), prompt injection and NSFW content are screened with Guardrails AI.
2. **Routes it.** An LLM router decides whether you want a **blog post**, a **LinkedIn post**, or whether the request is **unclear** (another platform, both at once, or no format named).
3. **Researches and drafts.** The chosen agent searches recent news with SerpAPI, reads the top articles with Trafilatura, and writes a draft based on what it found.
4. **Checks the draft.** The output is screened again for toxicity, PII and NSFW content, and scored for **faithfulness** with RAGAS (how well the claims are backed by the sources it retrieved).
5. **Waits for you.** The draft, its faithfulness score and any warnings appear in the UI. You approve it or ask for changes. Feedback goes back to the same agent, up to 5 revisions.

## Business impact

- **Time saved:** on average, a researched blog post takes a writer about 3.5 hours by hand, and a LinkedIn post about 45 minutes. With this app, either one takes about 15 minutes on average, human review included.
- **Less manual effort:** research, reading the sources and writing the first draft are automated. The person only reviews and approves.
- **Trustworthy output:** blog drafts score 0.93 to 1.0 for faithfulness. Anything below 0.8 is flagged, so less time goes on fact-checking.
- **Predictable cost:** revisions are capped at 5, so no request can run up an open-ended API bill. On average, a first draft costs about $0.03 (about 1 cent of `gpt-4o-mini` tokens plus one SerpAPI search), and even a post that uses all 5 revisions stays under $0.15.
- **LinkedIn quality:** grounding rules took LinkedIn faithfulness from 0.6 to 0.8, so posts stick to real, sourced facts.

> [!NOTE]
> **The time and cost figures are average estimates, not measurements.** They will vary from one creator to another, depending on how much research they usually do, how quickly they write and review, and how many revisions they ask for.
>
> - **Manual times** are typical figures for writers who research their own posts.
> - **API costs** are worked out from `gpt-4o-mini` list prices, the 3-article × 6,000-token research cap and SerpAPI's paid-plan price per search.
>
> Langfuse traces show the exact token use and cost for each run.

### What it takes off a creator's plate

- **No more tab-hopping for research.** The agent finds recent news and reads the articles itself, so the creator doesn't have to search, open and skim a dozen sources.
- **No blank page.** Every request starts from a sourced first draft, not an empty editor.
- **No rewriting for each platform.** Blog and LinkedIn have their own agents, each writing in the length and style that fits the platform.
- **Fewer made-up facts.** Claims are checked against the sources, and weak drafts are flagged before they reach an audience.
- **Less risk of posting something harmful.** Toxic language, NSFW content and personal data (emails, phone numbers) are screened on the way in and on the way out.
- **No endless back-and-forth.** Feedback goes straight to the agent that wrote the draft, and the 5-revision cap keeps each request short.
- **The creator stays in charge.** Nothing is final until a person approves it, so the agents speed up the work without taking over the creator's voice or judgment.

## Architecture

```mermaid
flowchart TD
    U(["User request"])

    subgraph S1["1. Check the request"]
        I["Input checks<br/>length, toxicity, PII,<br/>prompt injection, NSFW"]
    end

    subgraph S2["2. Route it"]
        O{"Orchestrator<br/>blog or LinkedIn?"}
    end

    subgraph S3["3. Research and draft"]
        B["Blog agent"]
        L["LinkedIn agent"]
    end

    subgraph MCP["MCP servers (separate processes)"]
        BS[("Blog server<br/>port 8000")]
        LS[("LinkedIn server<br/>port 8001")]
    end

    subgraph S4["4. Check the draft"]
        C["Output checks<br/>safety + RAGAS faithfulness"]
    end

    subgraph S5["5. Human review"]
        R{"Approve the draft?"}
    end

    D(["Final post"])
    STOP(["Run stops and the app<br/>shows the reason"])

    U --> I
    I -->|passed| O
    O -->|blog| B
    O -->|LinkedIn| L
    B -.->|MCP call| BS
    L -.->|MCP call| LS
    B -->|draft| C
    L -->|draft| C
    C --> R
    R -->|"yes, or 5 revisions reached"| D
    R -->|"no: feedback goes back<br/>to the same agent"| S3

    I -.->|blocked| STOP
    O -.->|unclear| STOP
    B -.->|agent error| STOP
    L -.->|agent error| STOP

    classDef endOk fill:#d4edda,stroke:#2e7d32,color:#1b5e20
    classDef endStop fill:#fdecea,stroke:#c62828,color:#8e0000
    class D endOk
    class STOP endStop
```

**How to read it:** solid arrows are the normal path. Dotted arrows are calls to the MCP servers and the early exits. Every early exit (blocked input, unclear format, or a failed agent) goes to the red **stop** node, and the app shows why.

- **LangGraph** runs the workflow as a state graph (`LangGraph/routing_graph.py`). A `MemorySaver` checkpointer and `interrupt()` pause the graph for human review.
- **Failures degrade gracefully.** If an agent call fails (server down, tool error, unexpected response), the MCP client returns a clear error such as `Blog agent failed (RuntimeError): …`. The graph then ends the run instead of sending an empty draft to review.
- **The agents run as separate MCP servers** (`Agents/`). Each is a LangChain agent with a `gather_info` research tool, served over streamable HTTP. The graph calls them through `langchain.mcp.MCPAdapter` (`main_server/`).
- **Streamlit** (`app.py`) is the front end: a request screen, a review screen and a final screen.
- **Langfuse** traces the agent runs.
- **OpenAI `gpt-4o-mini`** is the model used for routing, writing, prompt-injection detection and faithfulness scoring.

## Project structure

```
.
├── app.py                         # Streamlit UI
├── Agents/
│   ├── Blog_Agent.py              # Blog MCP server (port 8000), tool: blog_generation
│   └── LinkedIn_Agent.py          # LinkedIn MCP server (port 8001), tool: Post_Generation
├── LangGraph/
│   ├── state.py                   # Shared graph state (TypedDict)
│   ├── input_node.py              # Input validation and guardrails
│   ├── orchestrator_node.py       # LLM router (blog / linkedin / unclear)
│   ├── blog_agent_node.py         # Calls the blog MCP server
│   ├── linkedin_agent_node.py     # Calls the LinkedIn MCP server
│   ├── output_node.py             # Output guardrails + RAGAS faithfulness
│   ├── routing_graph.py           # Graph wiring, review interrupt, revision loop
│   └── Routing_Node.py            # Manual routing test script
├── main_server/
│   ├── Blog_Agent_Tool_Hub.py     # MCP client for the blog agent
│   └── LinkedIN_Agent_Tool_Hub.py # MCP client for the LinkedIn agent
├── config/
│   ├── llm_config.py              # Shared ChatOpenAI client
│   └── extract_helper.py          # Pulls article text out of tool results
├── sample_tests/
│   └── test_01.py                 # Offline unit tests (run in CI)
├── .claude/settings.json          # Claude Code guardrails (blocks .env access, git push)
├── .github/workflows/ci.yml       # GitHub Actions: lint + tests
└── pyproject.toml                 # Dependencies and ruff/pytest config
```

## Getting started

### Prerequisites

- Python 3.12 or 3.13
- [uv](https://docs.astral.sh/uv/)
- API keys for OpenAI, SerpAPI and Langfuse

### 1. Clone and install

```bash
git clone https://github.com/Surya0070305/agentic-content-creator.git
cd agentic-content-creator
uv sync --all-groups
```

### 2. Add your keys

Create a file called `secrets.env` in the project root. It is already in `.gitignore`, so never commit it.

```env
OPEN_AI_KEY=your-openai-key
SERP_API_KEY=your-serpapi-key
LANGFUSE_PUBLIC_KEY=your-langfuse-public-key
LANGFUSE_SECRET_KEY=your-langfuse-secret-key
LANGFUSE_BASE_URL=https://cloud.langfuse.com
```

> **Using an AI coding assistant?** This repo ships `.claude/settings.json`, which stops **Claude Code** from reading or editing `.env` files (including `secrets.env`) and from running `git push`:
>
> ```json
> {
>   "permissions": {
>     "deny": [
>       "Read(**/*.env)",
>       "Edit(**/*.env)",
>       "Bash(cat *.env*)",
>       "Bash(type *.env*)",
>       "Bash(git push:*)"
>     ]
>   }
> }
> ```
>
> These rules only apply to Claude Code. If you use a different assistant, add your own rules to keep your keys out of its context. For example:
>
> | Assistant | Where to exclude files |
> | --- | --- |
> | Cursor | `.cursorignore` |
> | Gemini Code Assist | `.aiexclude` |
> | Gemini CLI | `.geminiignore` |
> | Windsurf / Codeium | `.codeiumignore` |
> | GitHub Copilot | Content exclusion in the repository or organization settings on GitHub |
>
> At a minimum, exclude `secrets.env` and any other `.env` files. Check your tool's documentation for the exact syntax.

### 3. Start the agent servers

Each agent is its own MCP server. Start both from the project root in two separate terminals:

```bash
uv run python Agents/Blog_Agent.py       # http://localhost:8000/mcp
uv run python Agents/LinkedIn_Agent.py   # http://localhost:8001/mcp
```

### 4. Start the app

In a third terminal:

```bash
uv run streamlit run app.py
```

Open the URL Streamlit prints (usually http://localhost:8501).

> **First run:** the first request is slow because the Guardrails validators (toxicity, NSFW, prompt injection) download their models. Later requests are faster.

## Using the app

1. **Request:** describe what you want, between 5 and 50 words, and name the format ("blog post" or "LinkedIn post").
2. **Review:** read the draft and check the faithfulness score and any flagged checks. Click **Approve**, or write feedback and click **Request changes**.
3. **Done:** copy the final post or download it as Markdown, then start a new request.

If the request is blocked by a safety check, the router can't tell the format, or an agent fails (for example, its MCP server isn't running), the app says why and lets you try again.

## Using a different LLM

> **Note:** the project is fixed to **OpenAI `gpt-4o-mini`**. There is no setting for switching providers. To use another model (Claude, Gemini, DeepSeek, a local model, …), change the code in these places:

| File | What it sets up |
| --- | --- |
| `config/llm_config.py` | Router model |
| `Agents/Blog_Agent.py` | Blog agent model |
| `Agents/LinkedIn_Agent.py` | LinkedIn agent model |
| `LangGraph/output_node.py` | RAGAS faithfulness judge |
| `LangGraph/input_node.py` | Prompt-injection guardrail (takes a LiteLLM model string, e.g. `gemini/gemini-2.0-flash`) |

When you swap models:

- **Install the provider's LangChain package**, for example `langchain-anthropic`, `langchain-google-genai` or `langchain-deepseek`. Then replace `ChatOpenAI(...)` with that provider's chat class, or with `init_chat_model("provider:model")`.
- **Add that provider's API key** to `secrets.env`, and update the code that reads `OPEN_AI_KEY`.
- **Pick a model that supports tool calling and structured output.** The agents call a research tool, and the router returns a structured decision.
- **Re-test with a few sample requests.** The prompts were tuned on `gpt-4o-mini`, so output quality and faithfulness scores can change with another model.

## Testing and CI

Run the linter and the offline tests locally:

```bash
uv run ruff check .
uv run pytest sample_tests/test_01.py -m "not integration" -v
```

Tests that need API keys or running MCP servers are marked `integration` and are skipped in CI.

GitHub Actions (`.github/workflows/ci.yml`) runs on every push and pull request to `main`. It installs uv and Python 3.12, syncs dependencies, runs `ruff check`, and then runs the offline tests.

## Limitations and trade-offs

- **Up to 5 revisions per draft.** This caps API cost and prevents endless feedback loops. After the fifth revision, the latest draft is returned as final.
- **Google News only.** Claims come from recent, attributable sources, but topics with little news coverage may produce thinner drafts.
- **Faithfulness is scored against retrieved sources.** RAGAS checks claims against the articles the agent read, not the wider web.
- **Retrieved articles aren't screened for prompt injection.** Sources are limited to Google News and every draft gets human review, so the risk is low. Screening article text is planned for a future release.
- **In-memory sessions.** `MemorySaver` keeps things simple, but sessions are lost when the app restarts. A persistent checkpointer (SQLite or Postgres) would fix this.
- **One format per request.** Asking for a blog post and a LinkedIn post together is routed as unclear.

## Tech stack

| Area | Tools |
| --- | --- |
| Orchestration | LangGraph, LangChain |
| Agent serving | MCP (streamable HTTP) |
| LLM | OpenAI `gpt-4o-mini` |
| Research | SerpAPI (Google News), Trafilatura, tiktoken |
| Safety | Guardrails AI (toxic language, PII, NSFW, prompt injection) |
| Evaluation | RAGAS faithfulness |
| Observability | Langfuse |
| UI | Streamlit |
| Tooling | uv, ruff, pytest, GitHub Actions |

## Future work: image generation

The next update adds a cover image to each post, so a blog post or LinkedIn post comes back with a matching visual.

**Where it stands:** a working prototype, `Agents/image_check.py`, calls the Stability AI **Stable Image Ultra** API and saves the result (`lighthouse.png` is a sample output from a fixed test prompt). It is not connected to the graph or the UI yet.

**Planned steps:**

1. **Image prompt from the draft.** Once a draft is approved, use the LLM to turn its topic and key points into a short image prompt.
2. **Image agent as an MCP server.** Wrap the Stability call as a third MCP server, following the same pattern as the blog and LinkedIn agents.
3. **Graph node.** Add an image node after human review, so images are only generated for approved drafts and no credits are spent on rejected ones.
4. **Format-aware sizing.** Use a wide aspect ratio for blog headers and a square or portrait one for LinkedIn.
5. **Safety checks.** Screen the image prompt with the existing guardrails before sending it.
6. **UI.** Show the image on the final screen, with options to regenerate or download it.

This feature will need a `STABILITY_API_KEY` in `secrets.env`. It isn't required to run the current app.

**Other planned updates:**

- Write logs to a file with Python's `logging` module instead of `print`.
- Screen retrieved articles for prompt injection.
- Send low-faithfulness drafts back to the agent automatically before human review.
- Make the LLM provider configurable instead of fixed to `gpt-4o-mini`.
