<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=10D5qKSJfCnR6aaFYMebMDg3uTJpxnNxA" alt="Nexviatech" width="320"/>
</p>

# 🤖 AI Research Agent — Built by Nexviatech

> A client needed to automate deep research across hundreds of leads and topics — manually, it took their team 3–4 hours per report. We built this agent. It now does it in under 60 seconds.

**[→ Want something like this for your business? nexviatech.online](https://nexviatech.online)**

---

## The Problem We Solved

A client came to us with a clear pain point:

> *"We spend hours every week researching companies, competitors, and market trends. We need this automated — fast, accurate, and scalable."*

So we built an AI agent that works like a full research team — breaking down any question, searching the web in parallel, remembering past research, and returning a synthesized answer via a single API call.

**Result:** Research that took hours now takes seconds. Zero manual effort.

---

## What It Does

- Takes any complex question as input
- Automatically breaks it into focused sub-questions
- Searches the web and its own memory simultaneously (parallel)
- Returns a clean, structured, synthesized answer

**Built for use cases like:** competitive intelligence, lead research, market analysis, technology stack discovery, and investor due diligence.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Agent Orchestration | LangGraph |
| API | FastAPI |
| AI Models | Gemini 2.0 Flash + Groq Llama 3.1 |
| Web Search | Tavily API |
| Memory | Qdrant Vector Database |
| Embeddings | all-MiniLM-L6-v2 |

---

## Quick Start

```bash
git clone https://github.com/Nexviatech/ai-research-agent.git
cd ai-research-agent

python -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
cp .envTemplate.txt .env   # Add your API keys
uvicorn app.main:app --reload
```

One endpoint. Drop in a question. Get a researched answer.

```bash
GET /ask?question=Who are the top 5 CRM tools for B2B SaaS in 2025?
```

---

## This Is One of Many

This agent is one example of what Nexviatech delivers for clients. We've also built:

- **n8n automation workflows** for lead enrichment and outreach
- **Telegram bots** for real-time business alerts
- **Web scrapers** that feed live data into Google Sheets
- **AI inbox assistants** that handle email triage automatically

Every project starts with a client problem. We build the solution.

---

## Work With Us

If you're spending time on tasks that should be automated, let's talk.

**→ [nexviatech.online](https://nexviatech.online)**
**→ info@nexviatech.online**

---

*Built by Nexviatech · We turn client problems into working AI systems.*
