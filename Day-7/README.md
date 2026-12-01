# Day 7 – Multi-Agent Workflow with Human Approval

## Project: Sweet Crumbs Home Bakery

### Overview
This project demonstrates a multi-agent AI workflow for managing customer cake orders at Sweet Crumbs Home Bakery.

The system separates customer interaction and order processing into different roles. Before an order is saved, the workflow pauses and asks the bakery owner for approval. Only approved orders are stored in the CSV file.

### Objectives
- Move the project from Google Colab to a structured VS Code environment.
- Understand how to divide responsibilities between multiple agents.
- Implement communication between agents using shared state.
- Use LangGraph to create a workflow with multiple nodes.
- Implement human-in-the-loop approval using `interrupt()`.
- Save only owner-approved orders.

### Technologies Used
- Python
- LangChain
- LangChain-Groq
- LangGraph
- Pydantic
- Groq LLM
- CSV
- VS Code

### Agent Responsibilities

**1. Sales & Support Agent**
- Receives customer messages.
- Extracts order details such as customer name, cake type, quantity, pickup date, and eggless preference.
- Validates the order using Pydantic.
- Calculates the order total.
- Passes the structured order to the next step.

**2. Owner Approval**
- Displays the order details to the bakery owner.
- Pauses the workflow using LangGraph's `interrupt()`.
- Waits for the owner to approve or reject the order.

**3. Operations Agent**
- Runs only when the owner approves the order.
- Saves the approved order in `data/orders.csv`.
- Prepares a confirmation message for the customer.

**Decline Path**
- If the owner rejects the order, the workflow does not save it.
- A polite rejection response is prepared for the customer.

### Workflow

```text
Customer Message
       |
       v
Sales & Support Agent
       |
       v
Order Extraction & Validation
       |
       v
Owner Approval (interrupt)
       |
       v
   Yes / No
    /     \
   Yes     No
    |       |
    v       v
Operations  Decline
Agent       Response
    |
    v
Save Order to CSV
    |
    v
Confirmation Message
```

### Project Structure

```text
sweet-crumbs-home-bakery/
│
├── app.py
├── graph.py
├── tools.py
├── requirements.txt
├── .env
├── .gitignore
│
└── data/
    └── orders.csv
```

### Setup and Installation

**1. Clone the repository**

```bash
git clone <your-github-repository-url>
cd sweet-crumbs-home-bakery
```

**2. Create a virtual environment**

```bash
python -m venv .venv
```

**3. Activate the virtual environment**

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

**4. Install dependencies**

```bash
pip install -r requirements.txt
```

**5. Configure the API key**

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

Never upload your `.env` file or expose your API key on GitHub.

**6. Run the application**

```bash
python app.py
```

### Testing

The workflow can be tested using the following scenarios:

| Test Case | Expected Result |
|---|---|
| Valid order + owner approves | Order is saved in CSV |
| Valid order + owner rejects | Order is not saved |
| Invalid menu item | Pydantic validation error |
| Invalid quantity | Validation error |
| Approved order | Customer receives confirmation |
| Rejected order | Customer receives a rejection response |

### Key Concepts Learned

- Multi-agent architecture
- Agent role separation
- Shared state using `TypedDict`
- Structured output using Pydantic
- LangGraph nodes and conditional edges
- Checkpointing using `InMemorySaver`
- Human-in-the-loop approval
- Pausing and resuming workflows using `interrupt()` and `Command(resume=...)`
- Secure API key management using `.env` and `.gitignore`

### Important Note

The owner approval step ensures that an order cannot reach the saving operation without human confirmation. This makes the workflow safer and gives the bakery owner control over order processing.

`InMemorySaver` stores checkpoints in memory while the program is running. A persistent checkpointer is needed to retain checkpoints across program restarts.

### Conclusion

Day 7 demonstrates how to build a structured multi-agent workflow using LangGraph. By separating Sales & Support from Operations and introducing human approval, the system ensures that customer orders are validated, reviewed, and saved only after authorization.
