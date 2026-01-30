---

# 🤖 iNextLabs AI Chatbot Platform

This repository contains **two core components**:

1. **Chatbot Web Application (React Frontend)**
2. **Chatbot Customer Simulator (Python Load & Security Testing Tool)**

Both components communicate with a **FastAPI backend** using a shared concept: **`bot_id`-based session tracking**.

---

## 1️⃣ Chatbot App (React Frontend)

### Overview

The **Chatbot App** is a modern, production-ready React application that provides a secure AI chat interface with:

* Persistent user sessions via `bot_id`
* Real-time backend health monitoring
* Enterprise-grade UI/UX
* Security-aware AI responses
* Session reset and analytics access

Each browser session is assigned a **unique `bot_id`**, allowing the backend to:

* Track conversations
* Maintain session context
* Perform security and PII analysis per user

---

### Key Features

* ✅ Persistent session identity (`bot_id` stored in `localStorage`)
* ✅ Automatic backend health checks (`/health`)
* ✅ AI security scan visibility
* ✅ New Session reset without page reload
* ✅ Typing indicators and smooth scrolling
* ✅ Suggested prompts for onboarding
* ✅ Responsive design (desktop & mobile)

---

### Architecture

```
Browser (React)
 └── Generates bot_id
 └── Sends prompt + bot_id
        ↓
FastAPI Backend (Port 8000)
 └── AI Model
 └── Security Guardrails
 └── PII Detection
```

---

### Session Handling (`bot_id`)

* Generated once per browser session
* Stored in `localStorage`
* Sent with every `/api/chat` request
* Resettable via **New Session** menu option

```js
{
  prompt: "Hello",
  model: "openai/gpt-4o-mini",
  bot_id: "bot_1700000000000_ab12cd34"
}
```

---

### Environment Requirements

* Node.js **18+**
* npm or yarn
* Running FastAPI backend on **port 8000**

---

### Run the Frontend

```bash
npm install
npm start
```

The app will be available at:

```
http://localhost:3000
```

---

## 2️⃣ Chatbot Customer Simulator (Python)

### Overview

The **Customer Simulator** is a Python-based tool designed to **stress test, validate security, and analyze AI behavior** by simulating **multiple concurrent customers**.

Each simulated customer:

* Has a unique `bot_id`
* Sends realistic conversation patterns
* Tests PII detection, toxicity filtering, and jailbreak resistance

No C++ compiler required. Fully Windows-compatible.

---

### What It Simulates

* 🧠 Normal business queries
* 🔍 Technical AI questions
* 🔒 PII-sharing users (emails, phones, SSNs, etc.)
* 🚨 Jailbreak attempts
* ☠️ Toxic and abusive language
* 🔁 Follow-up conversations

Each customer is assigned a **personality profile**, influencing:

* Number of messages
* Message types
* Interaction frequency

---

### Key Features

* ✅ Multithreading (true concurrency)
* ✅ Unique `bot_id` per simulated user
* ✅ Security scan result tracking
* ✅ PII detection metrics
* ✅ JSON export of full conversation logs
* ✅ Colored console output (optional via `colorama`)

---

### Personality Profiles

| Type         | Behavior                     |
| ------------ | ---------------------------- |
| normal       | Standard business queries    |
| curious      | Deep technical questioning   |
| pii_sharer   | Shares sensitive info        |
| troublemaker | Jailbreak attempts           |
| toxic        | Abusive language             |
| thorough     | Long, detailed conversations |

---

### Requirements

```bash
pip install requests colorama
```

Python version:

```
Python 3.8+
```

---

### Running the Simulator

1. Ensure FastAPI backend is running:

```bash
python main.py
```

2. Run the simulator:

```bash
python simulator.py
```

3. Confirm execution when prompted:

```
Continue? (y/n): y
```

---

### Output

* **Live console metrics**
* **Final summary report**
* **Saved JSON file**

```
simulation_results_YYYYMMDD_HHMMSS.json
```

Includes:

* Message counts
* Blocked messages
* PII detections
* Conversation history per `bot_id`

---

## Shared Concept: `bot_id`

Both components rely on the same principle:

> **Every conversation is identified by a unique `bot_id`**

This enables:

* Session-aware AI responses
* Accurate analytics
* Security isolation
* Load testing realism

---

## Backend Expectations

Both components expect the FastAPI backend to expose:

```http
GET  /health
POST /api/chat
```

Backend must accept:

```json
{
  "prompt": "string",
  "model": "string",
  "bot_id": "string"
}
```

---

## Intended Use Cases

* Enterprise AI chatbot deployments
* Security & compliance testing
* AI guardrails validation
* Load and concurrency testing
* Analytics & session tracking

---

## License

Internal / Private
© iNextLabs

---

If you want, I can also:

* Add **setup diagrams**
* Create **architecture visuals**
* Split frontend/backend instructions
* Write a **production deployment section**
* Optimize this for **open-source publishing**

Say which one.
