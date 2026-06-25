# Intelligent Customer Review Router

An AI-powered pipeline built with Python and LangGraph that triages customer reviews and routes them to specialized LLM agents for automated, context-aware responses.

## Architecture
- **Triage Node:** Analyzes sentiment (Positive/Negative/Neutral).
- **Conditional Router:** Directs flow based on sentiment state.
- **Responder Nodes:** Drafts customized emails (Retention vs. Ambassador).

## Tech Stack
- **Language:** Python (Strict OOP & Pydantic typing)
- **Orchestration:** LangGraph / LangChain
- **LLM:** Google Gemini
- **Observability:** LangSmith