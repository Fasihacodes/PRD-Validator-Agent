# PRD Validation & Verification AI Agent

A Streamlit app that evaluates a Product Requirements Document (PRD) with Gemini. It **verifies** structure, clarity, acceptance criteria, metrics and consistency, and **validates** problem clarity, product-market fit, customer alignment and business value. It returns a verdict, section scores and a prioritized action plan.

## Run
```
python -m pip install -r requirements.txt
python -m streamlit run app.py
```
Paste a free Gemini API key (from https://aistudio.google.com) in the sidebar, click **Load Flawed Sample PRD**, then **Run Validation & Verification**. Without a key the app uses a limited built-in heuristic analyzer.

Never commit your API key.

## Docs
Step-by-step tutorial, testing log and full system prompt: [AGENT_MANUAL.md](AGENT_MANUAL.md)