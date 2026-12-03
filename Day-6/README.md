# Day 6: First Multi-Agent Graph with Human Approval (Coffee Shop)

**Files:** `graph.py`, `tools.py`, `app.py`, `test_graph.py`

## Overview

The first LangGraph workflow, written as plain Python files in VS Code instead of a notebook. A coffee shop order passes through three roles that share one state:

- **Front Desk** (talks to the customer): reads a free-text message and extracts a structured order with Pydantic (`with_structured_output`), then prices it in Python from `MENU`.
- **Manager Approval** (human in the loop): pauses the graph with `interrupt()` and waits for the manager to answer `yes` or `no`.
- **Barista Operations** (records and acts): runs only when the order is approved, saves it to `data/orders.csv` and confirms it to the customer.
- **Decline:** if the manager says no, nothing is saved and the customer gets a polite reply.

## Workflow

```text
START → front_desk → manager_approval (interrupt)
                          ├─ yes → barista_ops → END   (order saved)
                          └─ no  → decline     → END   (nothing saved)
```

`InMemorySaver` keeps each order's paused state under its own `thread_id`, so the graph can be resumed with `Command(resume="yes")` after the manager answers.

## Files

| File | What it does |
|---|---|
| `tools.py` | Groq LLM setup, the `MENU` prices and `save_order()` (appends to CSV) |
| `graph.py` | `CoffeeOrder` schema, shared state, the four nodes, and the compiled graph |
| `app.py` | Terminal app: customer types an order, manager approves or rejects |
| `test_graph.py` | Tests the yes path (1 row saved) and the no path (no new row) |

## Order Schema

| Field | Type | Rule |
|---|---|---|
| `customer_name` | str | Customer's first name |
| `item` | one of `espresso`, `cappuccino`, `cold brew`, `croissant` | Menu items only |
| `qty` | int | At least 1 |
| `pickup_time` | str | As the customer said it |
| `oat_milk` | bool | True if requested |

Menu: espresso Rs 120 · cappuccino Rs 180 · cold brew Rs 200 · croissant Rs 140.

## How to Run

```bash
pip install -r requirements.txt
# create .env with:  GROQ_API_KEY=your_key
python app.py          # interactive: type an order, then answer yes/no as the manager
python test_graph.py   # automated tests
```

Example:

```text
Customer: Hi, I'm Aarav. Can I get 2 cappuccinos with oat milk for 5pm?
MANAGER, approve? Aarav | 2 x cappuccino | 5pm | oat_milk=True | Rs 360
yes / no: yes
Bot: Confirmed, Aarav! 2 x cappuccino for 5pm (oat_milk=True), Rs 360.
```

## What to Observe

1. The graph **stops** at `manager_approval` and returns an `__interrupt__` with the order details.
2. Answering **yes** adds exactly one row to `data/orders.csv`.
3. Answering **no** returns the decline message and the CSV row count stays the same.
4. The total is calculated in Python (`MENU[item] * qty`), never by the LLM.
5. A message the extractor can't read is caught in `app.py` and the customer is asked for name, item, quantity and pickup time.

## Notes

- Paused orders live in memory (`InMemorySaver`) and are lost if the program stops.
- This coffee shop graph is the pattern reused for the bakery on Day 7.
