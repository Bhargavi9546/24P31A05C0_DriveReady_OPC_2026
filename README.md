# Sweet Crumbs AI Agents: From Chatbot to AI Workforce

A nine-day, step-by-step build of an AI assistant for a small home bakery. It starts as a single LLM prompt and grows into a multi-agent team that talks to customers on Telegram, asks the owner for approval, saves orders to Google Sheets and emails invoices.

Developed as part of the One Person Company AI Agents course (23 Nov – 5 Dec 2026).

## Repository Overview

| Day | Module | Key Concepts |
|:---:|---|---|
| 1 | [LLM fundamentals & bakery bot](./Day-1/) | API calls, token accounting, temperature, system prompts, prompt-injection guard |
| 2 | [Stateful chat & pricing](./Day-2/) | Conversation memory, Python-side pricing, logging decorators, English/Telugu support, JSON extraction |
| 3 | [Chains, CSV evaluation & first agent](./Day-3/) | LCEL chains, CSV test suites, prompt v1 vs. v2, introducing `create_agent` |
| 4 | [Tool-calling order agent](./Day-4/) | Custom tools, Pydantic validation, order logging to CSV and Google Sheets |
| 5 | [Knowledge-base RAG agent](./Day-5/) | ChromaDB vector store, semantic retrieval, isolated per-user session memory |
| 6 | [First multi-agent graph (coffee shop)](./Day-6/) | LangGraph `StateGraph`, shared state, `interrupt()` approval, Python project in VS Code |
| 7 | [Multi-agent bakery with owner approval](./Day-7/) | Sales & Support agent, owner approval, Operations agent, saving only approved orders |
| 8 | [AI workforce with a supervisor](./Day-8/) | Supervisor routing, Sales / Marketing / Operations agents, invoices, `team.log`, recursion limit |
| 9 | [Capstone: Telegram, Google Sheets & Gmail](./Day-9/) | Telegram bot, one-tap owner approval, Sheets with CSV backup, Gmail invoices, async |

Each day's folder has its own README. Practice exercises use a second business: a stationery store (Days 2–4), a coffee shop (Days 5–6) and StyleHub (Day 9).

## How It Grew

```text
Days 1–2   Safe single LLM bot      → prompt rules, memory, Python pricing
Days 3–5   Agent with tools         → chains, tests, tool calling, validation, RAG
Days 6–8   Multi-agent team         → LangGraph, human approval, supervisor
Day 9      Real-world deployment    → Telegram, Google Sheets, Gmail
```

## Getting Started

Requires Python 3.10+ and a free [Groq](https://console.groq.com) API key.

**Days 1–5, 7, 8 (notebooks):**

```bash
cd Day-1                         # or any notebook Day folder
pip install -r requirements.txt
pip install jupyterlab
cp .env.example .env             # add your API key inside .env
jupyter lab
```

Open the notebook and run the cells from top to bottom.

**Day 6 (Python files):**

```bash
cd Day-6
pip install -r requirements.txt
python app.py                    # or: python test_graph.py
```

**Day 9 (Colab capstone):** open `TASK_9.ipynb` in Google Colab, add the secrets below, and run all cells. The last cell starts the Telegram bot.

| Environment Variable | Scope | Description |
|---|---|---|
| `GROQ_API_KEY` | Days 1–8 | Groq API key (required) |
| `GOOGLE_SHEET_ID` | Day 4 | Target Google Sheet ID for order sync (optional) |
| `GOOGLE_SERVICE_ACCOUNT_FILE` | Day 4 | Path to Google service-account JSON key (optional) |
| `GEMINI_API_KEY` | Day 9 | LLM key for the capstone |
| `TELEGRAM_BOT_TOKEN` | Day 9 | Bot token from @BotFather |
| `OWNER_CHAT_ID` | Day 9 | Owner's Telegram chat ID (send `/myid` to the bot) |
| `SHEET_ID` | Day 9 | Google Sheet for approved orders |
| `GMAIL_ADDRESS`, `GMAIL_APP_PASSWORD`, `OWNER_EMAIL` | Day 9 | Gmail invoice copy |

`.env` and credential files are excluded via `.gitignore` so secrets stay local.

## Design Highlights

- **Deterministic pricing:** All totals and discounts are computed in Python; the LLM only communicates the numbers.
- **Fail-closed safety:** If Prompt Guard returns an unexpected output, the input is blocked by default.
- **Validated persistence:** Orders pass Pydantic validation before they are saved.
- **Human in the loop:** From Day 6 on, no order is saved until the owner approves it (`interrupt()`, later Telegram buttons).
- **Specialised agents:** A supervisor routes each request to Sales & Support, Marketing or Operations.
- **Session isolation:** Each customer has their own chat history; tests run in clean sessions.
- **Measurable prompts:** CSV test cases turn prompt changes into pass-rate comparisons.
- **Graceful fallbacks:** If Google Sheets fails, orders are kept in a local CSV.

## Folder Layout

```text
Day-1/  task.ipynb  README.md  requirements.txt
Day-2/  task.ipynb  README.md  requirements.txt
Day-3/  task.ipynb  tests.csv  brightpage_tests.csv  README.md  requirements.txt
Day-4/  task.ipynb  test.csv  README.md  requirements.txt
Day-5/  task.ipynb  test.csv  README.md  requirements.txt
Day-6/  app.py  graph.py  tools.py  test_graph.py  data/orders.csv  README.md  requirements.txt
Day-7/  task.ipynb  orders.csv  README.md  requirements.txt
Day-8/  Task_8.ipynb  README.md
Day-9/  TASK_9.ipynb  README.md
README.md
```

All menu prices, store hours and FAQ entries are sample data.

## Stack

Python, LangChain, LangGraph, Groq, Gemini, Pydantic, ChromaDB, gspread, python-telegram-bot, Gmail SMTP.
