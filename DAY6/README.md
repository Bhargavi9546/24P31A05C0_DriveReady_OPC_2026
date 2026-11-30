# Day 6 – Workflows, Planning and LangGraph

## DriveReady OPC 2026 – AI Agents Workshop

### Overview

Day 6 focuses on building AI workflows using LangGraph. It introduces workflow routing, intent classification, multiple AI agents, state management, nodes and conditional edges.

The project demonstrates a bakery assistant for **Sweet Crumbs Home Bakery** that routes customer messages to different agents based on the customer's intent.

## Objectives

- Understand AI workflows and agent-based workflows.
- Learn intent classification.
- Implement routing using Python.
- Understand LangGraph states and nodes.
- Build conditional edges.
- Integrate multiple AI agents into a workflow.
- Visualize the workflow graph.
- Test different customer interactions.

## Technologies Used

- Python
- Google Colab
- LangChain
- LangGraph
- Groq API
- Pandas

## Project Description

This project implements an AI-powered bakery assistant for Sweet Crumbs Home Bakery.

The system classifies incoming customer messages into three categories:

- **FAQ:** Questions about prices, timings, policies and bakery information.
- **Order:** Customers who want to book or purchase bakery products.
- **Other:** Greetings or messages unrelated to bakery orders and FAQs.

Based on the classified intent, the workflow routes the message to the appropriate agent.

## Workflow Architecture

```mermaid
flowchart TD
    A[Customer Message] --> B[Intent Classifier]
    B -->|FAQ| C[FAQ Agent]
    B -->|Order| D[Order Agent]
    B -->|Other| E[Other Handler]
    C --> F[Response]
    D --> F
    E --> F
```

## Features

- Automated customer message classification.
- FAQ handling.
- Bakery product price lookup.
- Bakery opening hours information.
- Order handling and order details collection.
- Conditional routing using LangGraph.
- Workflow visualization.
- Test case evaluation using CSV.

## How It Works

1. The customer sends a message.
2. The classifier identifies the message intent.
3. The workflow routes the message to the appropriate node.
4. The FAQ agent handles information queries.
5. The order agent handles order-related requests.
6. The other node handles greetings or unrelated messages.
7. The system generates a response.

## Testing

A `tests.csv` file is used to evaluate the intent classifier.

The CSV file contains customer messages and their expected intent.

| Intent | Description |
|---|---|
| FAQ | Bakery information and policy questions |
| Order | Order, reservation or purchase requests |
| Other | Greetings and unrelated messages |

The testing process compares the predicted intent against the expected intent and displays the test results.

## Project Files

```text
Day-6/
├── Day6_Workflows.ipynb
├── tests.csv
└── README.md
```

## How to Run

1. Open the notebook in Google Colab.
2. Install the required libraries.
3. Add the Groq API key to Colab Secrets using the name `GROQ_API_KEY`.
4. Execute the notebook cells in order.
5. Test the workflow using sample messages.
6. Run the CSV classifier testing cell.

## Learning Outcomes

- Understanding AI workflow architecture.
- Implementing intent classification.
- Building multi-agent systems.
- Using LangGraph for workflow orchestration.
- Implementing conditional routing.
- Testing AI classification with test datasets.

## Conclusion

This project demonstrates how LangGraph can be used to build structured AI workflows that route customer messages to specialized agents. It provides a practical foundation for developing multi-agent AI applications and automated customer support systems.

---

**Program:** DriveReady OPC 2026  
**Day:** 6  
**Topic:** Workflows, Planning and LangGraph

