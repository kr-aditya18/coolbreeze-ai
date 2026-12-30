# ❄️ CoolBreeze AI

**Multi-agent customer support for an AC e-commerce store, built with Django.**

Customers chat with **Maya**, an AI support agent. Maya looks up real order data through tools, hands refund decisions to a **Manager agent**, and the Manager can ask a **Risk agent** to check for fraud. Each step appears on a live dashboard.

**Live demo:** [coolbreeze-ai.onrender.com](https://coolbreeze-ai.onrender.com/)
Demo login: `TestUser1` / `Test@2004`

## Screenshots

| Login | My Orders |
|---|---|
| ![Login](./docs/screenshots/login.png) | ![Orders](./docs/screenshots/orders.png) |

| Delivery delay and refund request | Refund denied after delivery |
|---|---|
| ![Order 1 chat](./docs/screenshots/order_1_chat.png) | ![Order 2 chat](./docs/screenshots/order_2_chat.png) |

| Cancelled order | Pending order |
|---|---|
| ![Order 4 cancelled](./docs/screenshots/order_4_cancelled.png) | ![Order 5 chat](./docs/screenshots/order_5_chat.png) |

## How it works

```mermaid
flowchart TD
    C[Customer] --> M[Maya: support agent]
    M --> T[Order, delivery, refund and policy tools]
    M -->|refund decision| MG[Manager agent]
    MG -->|suspicious pattern| R[Risk agent]
    R --> MG
    MG --> M
    M -.-> D[Live activity dashboard]
    MG -.-> D
    R -.-> D
```

## Features

- **Separate roles:** Maya cannot approve or deny refunds herself.
- **Provider fallback:** Groq, Cerebras, Mistral, OpenRouter and Gemini.
- **Policy search:** RAG with ChromaDB and Gemini embeddings.
- **Live activity:** tool calls and decisions stream over Server-Sent Events.
- **Customer portal:** order history, tracking and a chat window per order.

## Tech stack

Django, ChromaDB, pypdf, Server-Sent Events, Bootstrap, SQLite, Gunicorn on Render.

## Getting started

```bash
git clone https://github.com/kr-aditya18/coolbreeze-ai.git
cd coolbreeze-ai
python -m venv venv
source venv/bin/activate   # Windows Git Bash: source venv/Scripts/activate
pip install -r requirements.txt
```

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_key
CEREBRAS_API_KEY=your_cerebras_key
MISTRAL_API_KEY=your_mistral_key
OPENROUTER_API_KEY=your_openrouter_key
GEMINI_API_KEY=your_gemini_key
```

A Gemini key is needed for policy search. The other keys are optional.

```bash
python manage.py migrate
python manage.py loaddata demo_data.json
python manage.py load_docs
python manage.py runserver
```

Open `http://127.0.0.1:8000/`.

---

Original project © 2026 Akshat Sharma. See [LICENSE](./LICENSE).
