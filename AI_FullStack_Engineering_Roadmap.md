# AI & Full-Stack Engineering Roadmap (Just-in-Time)

> **Goal:** Build production-style projects step-by-step to qualify for both **Software Engineer** and **AI Engineer** roles, while laying the technical foundation for **Forward Deployed Engineer (FDE)** roles.

---

## Core Learning Rule: Just-in-Time (Learn 20% → Build Immediately)
* Do **not** finish entire courses before coding.
* Watch only enough to understand the core concept (~20%), then code along immediately.
* Debug errors as they happen and push every completed phase to GitHub.
* **Bad loop:** Watch 10 hours of videos → take notes → try to start a blank project → freeze.
* **Good loop:** Watch 15–20 minutes of a build tutorial → pause → type it yourself → break one thing on purpose → fix it → push to GitHub.

---

## Phase 1: Production Python Backend (Days 1–4)

### What I'll Learn
* **Python (finishing basics):** Functions, OOP, virtual environments (`venv` / `uv`), async/await basics.
* **Pydantic:** `BaseModel`, type hinting, field validation, nested schemas.
* **FastAPI:** Routing (`GET` / `POST` / `PUT` / `DELETE`), request/response schemas, status codes, dependency injection.
* **Database & Auth:** Connecting a DB (SQL / SQLAlchemy), JWT authentication, protected endpoints.

### How We'll Use Them
* **Pydantic** validates every incoming request and outgoing response (and later forces LLMs to return strict JSON).
* **FastAPI** exposes clean REST APIs that any React/TypeScript frontend can call.
* **Auth & DB** turn scripts into an industry-standard backend rather than a toy demo.

### Project #1: Authenticated REST API Backend
Build a backend with file uploads, DB CRUD, and JWT authentication.
1. [Complete Pydantic course in Hindi](http://www.youtube.com/watch?v=rE-y-yMIeok) *(Chai aur Code)*
2. [FastAPI crash course in Hindi](http://www.youtube.com/watch?v=foGklduxhM0) *(Chai aur Code)*
3. [Learn Fast API With This ONE Project](http://www.youtube.com/watch?v=SR5NYCdzKkc) *(Tech With Tim)*
   * *Alternative gentler DB walkthrough:* [FastAPI for Beginners - Python Web Framework](http://www.youtube.com/watch?v=Lu8lXXlstvM) *(Telusko)*

---

## Phase 2: Production RAG & Evaluation (Days 5–8)

### What I'll Learn
* **Embeddings & Chunking:** Splitting PDFs/docs into chunks and converting text into vectors.
* **Vector Database (`Qdrant` / `pgvector`):** Storing, indexing, and similarity-searching embeddings.
* **LLM Reliability:** Retries, rate limiting, throttling, error handling.
* **LLM Evals (`RAGAS`):** Measuring faithfulness and context relevance instead of guessing if answers are good.

### How We'll Use Them
* Ingest PDFs/docs → chunk → embed → store in vector DB.
* On a user query, retrieve top matching chunks and ground the LLM response in them.
* Run an automated eval set to catch hallucinations and measure retrieval quality.

### Project #2: Production-Ready RAG Pipeline with Evals
1. [How to Build a Production-Ready RAG AI Agent in Python (Step-by-Step)](http://www.youtube.com/watch?v=AUQJ9eeP-Ls) *(Tech With Tim)*
2. [RAGAS: How to Evaluate a RAG Application Like a Pro for Beginners](http://www.youtube.com/watch?v=5fp6e5nhJRk) *(Mervin Praison)*

---

## Phase 3: AI Agents, Tool Calling & Streaming UI (Days 9–12)

### What I'll Learn
* **LangGraph:** Stateful agent loops, conditional edges, tool nodes, memory.
* **Tool Calling:** Letting the LLM decide when to call external tools/APIs.
* **Observability / Tracing:** Logging step-by-step tool calls, latency, and token usage (`LangSmith` / `Arize Phoenix`).
* **SSE Streaming (FastAPI → React):** Streaming tokens and intermediate agent steps to the UI in real time.

### How We'll Use Them
* Backend agent plans steps, calls a tool (e.g., web search or GitHub API), checks the result, and loops until done.
* FastAPI streams each step live to a React frontend so users see what the agent is doing instead of waiting on a spinner.
* Traces let you debug looping or bad tool calls immediately.

### Project #3: Full-Stack Streaming AI Agent Chatbot
1. [Agentic AI Tutorial for Beginners | Langgraph Tutorial](http://www.youtube.com/watch?v=CnXdddeZ4tQ) *(codebasics)*
2. [Build an AI Chatbot with Live Web Search | Python Tutorial (LangGraph + React + FastAPI)](http://www.youtube.com/watch?v=bZObGhl7RAo) *(Harish Neel | AI)*

### Optional Deep Dives (Observability & HITL UI)
* [Arize AI Phoenix: Open-Source Tracing & Evaluation for AI](http://www.youtube.com/watch?v=5PXRRXM8Iqo) *(AI Anytime)*
* [LangSmith vs Langfuse vs Arize Phoenix](http://www.youtube.com/watch?v=wFrCLSIDI0s) *(Uplatz)*
* [LangGraph Human-in-the-Loop Template: Pause, Approve, Resume (Open Source)](http://www.youtube.com/watch?v=tMIrjiOzuG4) *(The Dev Toolsmith)*
* [Human-in-the-Loop Agent: Approve Tools Before They Run](http://www.youtube.com/watch?v=G0-LV8z3OC8) *(Ali Hamza)*

---

## Phase 4: Flagship Capstone — SWE + AI + FDE-Ready (Days 13–20)

### Tech Stack
* **Frontend:** React, TypeScript, Tailwind, shadcn/ui (leveraging existing frontend strength).
* **Backend:** FastAPI (Python), Pydantic.
* **Database & Vector Search:** Supabase Postgres + `pgvector` (hybrid search: keyword + semantic).
* **AI & Quality Layer:** Ingestion/chunking, embeddings, grounded answers with source citations, chat history, basic eval script (15–20 test questions), simple trace/latency view in UI.
* **Deployment:** Cloud hosting (Railway / Vercel) + README with architecture diagram & 60-second demo GIF.

### How Everything Connects
```text
User (React/TS UI)
  → Auth & Chat Request
  → FastAPI Backend
  → Hybrid Search (pgvector + SQL)
  → LLM Generation with Citations
  → Trace + Eval Check
  → Streamed Response back to UI
```

### Capstone Guide
* [Build a Full-Stack GenAI Project in 4 Hours (FastAPI, React, Supabase)](http://www.youtube.com/watch?v=qF5il_9IwME) *(Dave Ebbelaar)*
* **Your Custom Differentiators (2 days):**
  * Add a `evals.json` script (15–20 test questions checking citation accuracy and tool/retrieval quality).
  * Add a simple trace/latency panel inside the React UI.

---

## Tech Stack Summary Table

| Layer | Technologies | Used In |
| :--- | :--- | :--- |
| **Language & Validation** | Python, TypeScript, Pydantic | Phases 1–4 |
| **Backend & APIs** | FastAPI, REST, SSE Streaming, JWT Auth | Phases 1, 3, 4 |
| **Frontend** | React, TypeScript, Tailwind, shadcn/ui | Phases 3, 4 |
| **Data & Search** | SQL/Postgres, Supabase, Qdrant / pgvector, Embeddings | Phases 1, 2, 4 |
| **AI & Agents** | LLMs, Prompt Engineering, RAG, Hybrid Search, LangGraph, Tool Calling | Phases 2–4 |
| **Quality & Ops** | RAGAS / custom evals, Tracing (LangSmith / Phoenix), Rate limits, Deployment | Phases 2–4 |

---

## After Capstone: Path to Forward Deployed Engineer (FDE)
Once Phase 4 is deployed and on your resume:
1. Practice **turning messy, ambiguous problems into a working prototype in 1–2 days**.
2. Add **external integrations & webhooks** (Slack, GitHub, email, Notion) + **human-in-the-loop approval**.
3. Practice **live demos and explaining architecture trade-offs** clearly to non-technical stakeholders.

---

## Quick Checklist Before Applying to Roles
- [ ] Phase 1 API pushed to GitHub with clean README
- [ ] Phase 2 RAG pipeline working with Qdrant + RAGAS eval scores
- [ ] Phase 3 Streaming LangGraph agent connected to React UI
- [ ] Phase 4 Capstone deployed live (Vercel / Railway) with 60-second demo GIF
- [ ] 3 quantified resume bullets highlighting stack, what it automates, and eval/latency metrics
