<div align="center">

# Niramaya – Health AI

**A conversational health information and biomedical research workspace.**

[![Live app](https://img.shields.io/badge/Live-Open_the_app-3b82f6?style=for-the-badge&logo=render&logoColor=white&labelColor=0b0d12)](https://niramaya-health-ai-bbzc.onrender.com/)
[![Python](https://img.shields.io/badge/Python-3.11-3b82f6?style=for-the-badge&logo=python&logoColor=white&labelColor=0b0d12)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.1-3b82f6?style=for-the-badge&logo=flask&logoColor=white&labelColor=0b0d12)](https://flask.palletsprojects.com/)
[![Gemini](https://img.shields.io/badge/Google-Gemini-3b82f6?style=for-the-badge&logo=googlegemini&logoColor=white&labelColor=0b0d12)](https://ai.google.dev/)
[![Europe PMC](https://img.shields.io/badge/Europe_PMC-Literature-3b82f6?style=for-the-badge&labelColor=0b0d12)](https://europepmc.org/)

### [▶ Open the live app](https://niramaya-health-ai-bbzc.onrender.com/)

</div>

> [!IMPORTANT]
> Niramaya is an educational project and has **not undergone clinical validation**. It does not give medical advice. Review generated answers together with their sources, and keep names, medical records and other identifying details out of the app.

---

## Overview

Ask a health question in plain language, explore published research, or prepare notes for a conversation with a clinician. Answers can be grounded in PubMed-indexed abstracts retrieved through Europe PMC, and the papers are shown next to the answer so you can check the evidence yourself.

## Features

| Feature | What you can do |
| --- | --- |
| 💬 **Direct Chat** | Ask a question without entering a research topic. The assistant can ask follow-up questions, such as symptom duration or measured temperature, and uses your recent replies to tailor general information. |
| 📚 **Research-backed Chat** | Enter a question and literature search terms. The app retrieves biomedical abstracts first and shows the papers alongside the generated answer. |
| 🔎 **Research Explorer** | Search PubMed-indexed literature through Europe PMC, read abstracts and open the original PubMed records. |
| 📝 **Visit Prep** | Collect questions and source links from the workspace, edit your notes and download them as a text file. |
| 🌐 **Answer language** | Get AI answers in English or German. The interface is in English. |

**Try it:** in Direct Chat, use the fictional example *"I have a fever. What information should I tell a clinician?"* In Research Explorer, search `exercise AND sleep quality`.

## How it works

```mermaid
flowchart LR
    U["Browser<br/>HTML · CSS · JS"] -->|/api/research| F["Flask app"]
    U -->|/api/chat| F
    F -->|search terms| E[("Europe PMC<br/>REST API")]
    E -->|abstracts| F
    F -->|question + context + abstracts| G["Google Gemini"]
    G -->|answer| F
    F --> U
```

Flask serves the website and the API from the same origin. Direct Chat calls Gemini; Research-backed Chat retrieves abstracts from Europe PMC first and sends them with the question. Visit notes are edited and exported in the browser. The deployed app uses no database and does not store chats or notes.

## Technology stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | HTML, CSS and vanilla JavaScript |
| **Backend** | Python 3.11, Flask, Gunicorn |
| **AI** | Google Gemini API (default model `gemini-3.5-flash-lite`, override with `GEMINI_MODEL`) |
| **Research** | Europe PMC REST API with links to PubMed records |
| **Hosting** | Render web service from the [`render.yaml`](render.yaml) Blueprint, health check at `/healthz` |

## Run locally

In Windows PowerShell with Python 3.11, from the repository root:

```powershell
cd niramaya
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:GEMINI_API_KEY = "<your key>"   # optional: needed only for chat
.\.venv\Scripts\python.exe -m flask --app app run --host 127.0.0.1 --port 5000
```

Open <http://127.0.0.1:5000/>. Research Explorer and Visit Prep work without a Gemini key. Optionally set `GEMINI_MODEL` to use a different model.

## API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/` | The web app |
| `GET` | `/healthz` | Health check for Render |
| `GET` | `/api/research` | Search Europe PMC for abstracts |
| `POST` | `/api/chat` | Ask Gemini, optionally with retrieved abstracts |

## Deployment

The live app deploys from `main` on Render with `niramaya/` as the service root, Gunicorn as the server and `/healthz` as the health check. Set `GEMINI_API_KEY` in Render's environment settings and keep credentials out of Git. Free Render services sleep when idle, so the first request can take a moment.

## Repository layout

```
├── niramaya/              # Current app (deployed)
│   ├── app.py             # Flask routes, Gemini integration, literature retrieval
│   ├── requirements.txt
│   └── static/            # index.html, app.js, style.css
├── render.yaml            # Render deployment Blueprint
├── backend/, frontend/    # Earlier prototype: BioGPT and logistic regression experiments
└── portfolio/             # Niramaya AI Scenario Studio: demo with fictional scenarios
```

## Privacy and scope

- Chat sends your question and limited recent conversation context to Gemini.
- Literature search terms are sent to Europe PMC.
- Visit notes stay in the current page until you download them.
- Nothing is stored on the server.

---

<div align="center">

Built by **Krunal Kaklotar** · M.Sc. Digital Technology, Ostfalia University of Applied Sciences

[Live app](https://niramaya-health-ai-bbzc.onrender.com/) · [Portfolio](https://krunal-018.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/krunal-kaklotar/) · [GitHub](https://github.com/krunal-018)

</div>
