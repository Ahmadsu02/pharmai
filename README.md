# PharmAI — AI Pharmacist Assistant (Arabic)

An Arabic-language AI assistant for pharmacists. Ask about a medication in plain Arabic and PharmAI pulls the drug's official data from **Israel's Ministry of Health drug registry** and the **U.S. OpenFDA label database**, then answers with an LLM that is grounded in that data, including drug-interaction warnings graded by severity.

## Features

- **Arabic chat with memory**: multi-turn conversations per session; the assistant refuses non-pharmacy questions.
- **Grounded answers (RAG-style)**: the LLM first extracts drug names from the question (Arabic brand names → English), then the backend fetches registry and FDA data and injects it into the prompt. If no data is found, the answer is clearly marked as general knowledge.
- **Drug-interaction check**: compares two drugs using OpenFDA label data; severity shown as ⛔ severe / ⚠️ monitor / ℹ️ minor.
- **Registry search**: search by name, autocomplete, full drug details (active ingredients, dosage form, prescription status, health-basket coverage), and alternatives with the same active ingredient.
- **Auth module (in progress)**: `auth.py` implements Supabase JWT verification, a subscription guard and Stripe webhook handling; it is not yet wired into the API routes.
- **In-memory caching** with TTL to cut repeated calls to external APIs.

## Architecture

```
Browser (index.html, Arabic RTL UI)
        │
        ▼
FastAPI backend (main.py) ──► Groq LLM (llama-3.3-70b) — drug-name extraction + answers
        │
        ├──► MCP client ──► Israel Drugs MCP server (Node/TypeScript, HTTP mode) ──► Ministry of Health API
        └──► OpenFDA API (drug labels, interactions)
```

## Tech Stack

| Layer | Tech |
|---|---|
| Backend | Python, FastAPI, httpx (async) |
| AI | Groq API — `llama-3.3-70b-versatile` |
| Data | Israel Drugs MCP server (Model Context Protocol), OpenFDA |
| Auth & billing (WIP) | Supabase Auth (JWT), Stripe webhooks |
| Frontend | HTML/CSS/JS (RTL) |
| Deploy | Nixpacks (Python 3.13 + Node 20), single `start.sh` runs both services |

## Run locally

```bash
# 1. MCP server
cd israel-drugs-mcp-server
npm install && npm run build
node dist/server.js --http &
cd ..

# 2. Backend
pip install -r requirements.txt
# .env → GROQ_API_KEY=...
uvicorn main:app --reload
```

Open `http://localhost:8000/app` for the UI, or `http://localhost:8000/docs` for the API.

## API

| Method | Endpoint | Description |
|---|---|---|
| POST | `/chat` | Arabic chat grounded in registry + FDA data |
| GET | `/search` | Search the drug registry |
| GET | `/suggest` | Name autocomplete |
| GET | `/drug/{registration_number}` | Full drug details |
| GET | `/alternatives` | Drugs with the same active ingredient |
| POST | `/explain` | AI explanation of a drug |
| GET | `/fda/drug` | OpenFDA label info |
| GET | `/fda/interactions` | Interaction check between two drugs |

## Credits

The `israel-drugs-mcp-server/` folder is the open-source **Israel Drugs MCP Server** by **David Osher**, used under its [CC BY-NC-SA 4.0](israel-drugs-mcp-server/LICENSE) license. My work in this project is everything around it: the FastAPI backend, the MCP client, the OpenFDA integration, the AI prompting and grounding pipeline, auth/billing, and the UI.

## Disclaimer

PharmAI is a support tool for pharmacists, not a medical authority. Always confirm clinical decisions against an official reference.
