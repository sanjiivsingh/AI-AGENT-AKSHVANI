# Akshvani AI Agent — Operational Runbook

## 1. Overview
Akshvani AI Agent is a Python-based agentic AI learning and engineering repository (`CHAPTER-01/`).

## 2. Prerequisites
- Python 3.10+
- Virtual environment (`python3 -m venv .venv && source .venv/bin/activate`)
- Model provider credentials or local Ollama runtime configured via environment variables (never commit `.env` files).

## 3. Running Chapter 01 Agents
```bash
python3 CHAPTER-01/hello-ai.py
python3 CHAPTER-01/ai-assistant.py
```

## 4. Troubleshooting
| Symptom | Cause | Resolution |
|---|---|---|
| `ModuleNotFoundError` | Dependencies not installed in active venv | Activate `.venv` and install required packages |
| Model / API auth error | Missing or expired API key env var | Export the required provider key in your shell before running |
