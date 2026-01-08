# FraudManagement
Agentic Fraud Prioritization System

An agent-driven fraud prioritization system that dynamically orders fraud cases for analyst review based on risk, business impact, and learned decision policies — designed for dashboards, not chat interfaces.

This project demonstrates how an AI agent can sit behind a fraud operations dashboard, continuously evaluating cases, assigning priorities, recommending actions, and improving from human feedback.

Why This Project Exists

Traditional fraud systems rely on static scores and rules to generate alert queues. This leads to:

High-value fraud buried under noisy alerts

Analysts spending time on low-impact cases

Limited learning from human decisions

Poor explainability for why cases are prioritized

This project explores a different approach:

Use an AI agent to continuously reprioritize the fraud queue, not just score transactions.

What This System Does

The fraud agent:

Evaluates fraud cases using risk signals and transaction context

Assigns a priority level (P0–P3) and recommended action

Generates human-readable reasoning for audit and trust

Learns from analyst overrides using policy memory

Reorders the dashboard queue dynamically

This is not a chatbot and not a black-box auto-blocker.

High-Level Architecture
Transaction / Event
        ↓
[Signal Enrichment]
        ↓
[Fraud Agent Evaluation]
        ↓
[Priority + Action Assignment]
        ↓
[Fraud Operations Dashboard]
        ↓
[Human Feedback]
        ↓
[Policy Memory Update]

Core Concepts
Agent Outputs

Each fraud case receives:

agent_priority: P0 (highest) → P3 (lowest)

agent_action: AUTO_BLOCK / MANUAL_REVIEW / AUTO_APPROVE

agent_reasoning: Structured explanation of the decision

Human-in-the-Loop Learning

When analysts override agent decisions, the system updates policy memory, influencing future prioritization — without retraining ML models.

What This Is Not

❌ No chat UI

❌ No analyst-written prompts

❌ No model retraining loop

❌ No claims about accuracy or ROC

This system focuses on decision quality and queue optimization.

Tech Stack (Lightweight by Design)

Python

LangGraph (workflow orchestration)

OpenAI / LLM (decision reasoning)

SQLite / CSV (case storage)

Streamlit (dashboard demo)

JSON-based policy memory

Repository Structure
fraud-agent/
│
├── app.py                  # Main entry point
├── agent/
│   ├── workflow.py         # LangGraph agent definition
│   ├── decision.py         # LLM decision logic
│   ├── policy_memory.py    # Learning from feedback
│
├── data/
│   ├── cases.csv           # Sample fraud cases
│   └── policy_memory.json  # Learned decision patterns
│
├── dashboard/
│   └── ui.py               # Streamlit fraud queue
│
├── config.py               # Environment & settings
├── requirements.txt
└── README.md

How the Agent Works (Simplified)

A fraud case is ingested

The agent evaluates risk, value, and signals

A priority and action are assigned

The dashboard displays cases sorted by priority

Analyst feedback updates policy memory

Future cases are reprioritized accordingly

Example Agent Output
{
  "priority": "P1",
  "action": "MANUAL_REVIEW",
  "reasoning": [
    "Medium fraud score with correlated signals",
    "High transaction value",
    "User has historically clean behavior"
  ]
}

Running the Demo
pip install -r requirements.txt
streamlit run dashboard/ui.py

Key Takeaway

This project demonstrates how AI agents can improve fraud operations by optimizing decision flow, not just prediction scores.
