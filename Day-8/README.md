
# Sweet Crumbs – AI Workforce (Day 8)

An AI-powered multi-agent workforce for **Sweet Crumbs Home Bakery**, built using Python, LangChain, and LangGraph.

The system uses specialised AI agents to handle customer support, order management, and marketing. A supervisor coordinates the agents and ensures that orders are processed only after owner approval.

## Project Overview

Sweet Crumbs AI Workforce automates common bakery operations through a coordinated team of AI agents.

Instead of using one AI assistant for every task, the project divides responsibilities among specialised agents.

## Key Features

- **Sales & Support:** Answers customer questions, checks bakery information, collects order details, and calculates order totals.
- **Marketing:** Generates short promotional posts and marketing content for the bakery.
- **Operations:** Saves approved orders and generates customer invoices.
- **Owner Approval:** Requests owner approval before processing an order.
- **AI Supervisor:** Decides which agent should handle each request and coordinates the workflow.
- **Persistent Logging:** Records agent decisions, actions, and reasons in `team.log`.
- **Recursion Protection:** Uses a recursion limit to prevent agents from entering endless loops.

## Multi-Agent Architecture

The project contains three specialised agents coordinated by a supervisor.

| Component | Responsibility |
|---|---|
| Supervisor | Selects the next agent and controls workflow |
| Sales & Support | Handles customer queries and orders |
| Marketing | Creates promotional content |
| Operations | Saves approved orders and generates invoices |
| Owner Approval | Approves or rejects customer orders |

### Workflow

1. Customer sends a message.
2. Supervisor analyses the request.
3. The appropriate agent handles the task.
4. If the request is an order, Sales collects and validates the details.
5. Supervisor routes the completed order to owner approval.
6. If approved, Operations saves the order and generates an invoice.
7. If rejected, the decline handler responds without saving the order.
8. The supervisor finishes the workflow.

## Technology Stack

- Python
- LangChain
- LangGraph
- Groq LLM
- Pydantic
- ChromaDB
- CSV for order storage
- Logging

## Project Structure

```text
sweet-crumbs-ai-workforce/
│
├── tools.py          # Bakery tools, menu, FAQs and order storage
├── agents.py         # Sales, Marketing and Operations agents
├── team.py           # Shared state, supervisor and LangGraph workflow
├── app.py            # Main application entry point
│
├── data/
│   ├── orders.csv    # Stores approved orders
│   └── chroma/       # Persistent FAQ vector database
│
├── .env              # API key and configuration
├── .gitignore        # Files excluded from Git
├── team.log          # Application activity logs
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd sweet-crumbs-ai-workforce
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows PowerShell**
```bash
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install langchain langgraph langchain-groq langchain-core pydantic typing-extensions chromadb python-dotenv
```

### 4. Configure environment variables

Create a `.env` file in the project folder.

```env
GROQ_API_KEY=your_groq_api_key
```

Use the same environment variable names as your Day 7 `tools.py` configuration if your existing project uses additional settings.

**Important:** Never upload your API key or `.env` file to GitHub.

### 5. Run the application

```bash
python app.py
```

## Example Interactions

### 1. Customer FAQ

**Input:**
```text
Do you deliver?
```

**Expected behaviour:**
- Supervisor routes the request to Sales & Support.
- Sales checks the available bakery information.
- Customer receives an answer.
- Workflow finishes without owner approval.

### 2. Customer Order – Approved

**Input:**
```text
I'm Ravi, 2 eggless plum cakes for 24 Dec
```

**Expected behaviour:**
- Sales collects and validates the order.
- Total price is calculated.
- Owner approval is requested.
- Owner enters `yes`.
- Operations saves the order in `data/orders.csv`.
- An invoice is generated.

### 3. Customer Order – Rejected

**Input:** Same order details.

**Owner response:**
```text
no
```

**Expected behaviour:**
- Order is rejected.
- Decline handler sends a response.
- No order is added to the CSV file.

### 4. Marketing Request

**Input:**
```text
Owner: write a Diwali post for our plum cakes
```

**Expected behaviour:**
- Supervisor identifies an owner marketing request.
- Marketing agent generates a promotional draft.
- Draft is returned for the owner's review.

## Logging and Monitoring

The application uses Python logging to maintain a record of the workflow.

The `team.log` file records:
- Supervisor routing decisions.
- Agent activities.
- Owner approval decisions.
- Order processing actions.
- Errors and exceptions.

Logs help identify what happened during a request and make debugging easier.

**Security:** Never log API keys, passwords, or full customer phone numbers. Keep sensitive logs out of public repositories.

## Testing Checklist

- [ ] Customer FAQ is handled by Sales & Support.
- [ ] Complete customer orders are identified correctly.
- [ ] Incomplete orders request missing details.
- [ ] Owner approval is required before order processing.
- [ ] Approved orders are saved to CSV.
- [ ] Rejected orders are not saved.
- [ ] Invoice generation works.
- [ ] Owner marketing requests reach the Marketing agent.
- [ ] Supervisor decisions appear in `team.log`.
- [ ] Recursion errors are handled gracefully.

## Future Enhancements

- Telegram-based customer interface.
- Google Sheets integration for order management.
- Gmail invoice delivery.
- Payment gateway integration.
- Inventory and stock management.
- Customer order history.
- Analytics dashboard for bakery owners.

## Learning Outcomes

Through this project, we explore:

- Multi-agent AI architecture.
- Agent coordination using LangGraph.
- Structured outputs using Pydantic.
- Shared state management using `TypedDict`.
- Human-in-the-loop approval using LangGraph interrupts.
- Conditional routing and supervisor patterns.
- Persistent vector storage using ChromaDB.
- Logging, error handling, and recursion protection.

## Project Goal

To build a reliable AI workforce that reduces repetitive bakery operations, improves customer support, and keeps the business owner in control of important decisions.

**Sweet Crumbs – A coordinated AI team for smarter bakery operations.**
