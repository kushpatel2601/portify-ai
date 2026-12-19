<div align="center">

# 🚀 Portify AI — Autonomous GitHub-to-Portfolio Generator

**Type a GitHub username → get a recruiter-ready portfolio with AI-written project stories and an ATS score.**

Built at **DevHeat 2026 (IIIT Surat)**

![Next.js](https://img.shields.io/badge/Next.js_14-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Groq](https://img.shields.io/badge/Groq_LLM-F55036?style=for-the-badge)
![GitHub API](https://img.shields.io/badge/GitHub_API-181717?style=for-the-badge&logo=github&logoColor=white)

<img width="100%" alt="Portify AI screenshot" src="https://github.com/user-attachments/assets/838190a8-c38e-46eb-8bcf-702266e3c3a0" />

</div>

---

## 💡 The Problem

Students and developers have real work on GitHub, but turning repositories into a polished portfolio — with clear project descriptions, a headline and the right keywords for recruiters — takes hours most people never spend.

## ✨ What Portify Does

| | Feature | How |
|---|---|---|
| 🔍 | **Real GitHub parsing** | Pulls public repositories through the GitHub REST API |
| 🧠 | **Skill extraction** | Ranks the developer's top 6 languages across all repos |
| ✍️ | **AI storytelling** | Groq-hosted LLM writes an "About me" and a story for each top project |
| 📊 | **ATS score** | Scores the profile (0–100) on skill breadth and project depth |
| 🏷️ | **Auto headline** | Generates a role headline from the strongest skills |
| 🎨 | **Instant portfolio page** | Renders everything as a clean, shareable Next.js portfolio |

## 🧩 Agent Pipeline

```mermaid
flowchart LR
    A[GitHub username] --> B[GitHub Service<br/>fetch repos]
    B --> C[Repo Analyzer Agent<br/>top skills + top 6 projects]
    C --> D[Storytelling Agent<br/>Groq LLM]
    C --> E[ATS Scorer Agent]
    D --> F[Portfolio JSON]
    E --> F
    F --> G[Next.js portfolio page]
```

## 🏗️ Architecture

```
portify-ai/
├── backend/                     # FastAPI
│   ├── main.py                  # app, CORS, /health
│   ├── api/generate.py          # POST /generate — runs the agent pipeline
│   ├── agents/
│   │   ├── repo_analyzer.py     # skills + project metadata
│   │   ├── storytelling_agent.py# AI "About" + project stories
│   │   ├── ats_scorer.py        # ATS score (0–100)
│   │   └── portfolio_writer.py  # headline / about helpers
│   ├── services/                # github_service, llm_service, keyword_service
│   └── utils/prompt_templates.py
└── frontend/                    # Next.js 14 (App Router) + Tailwind
    ├── app/                     # / (home), /generate, /portfolio
    ├── components/              # Hero, GitHubInput, LoadingAgents, ATSScoreMeter, SkillsGrid, ProjectCard
    └── lib/api.ts               # backend client
```

## 🔌 API

`POST /generate`

```json
{ "github_username": "kushpatel2601" }
```

Response:

```json
{
  "username": "kushpatel2601",
  "headline": "Python Developer | Skilled in Python, JavaScript, TypeScript, CSS",
  "about": "AI-written summary…",
  "skills": ["Python", "JavaScript", "..."],
  "projects": [{ "name": "...", "description": "AI-written story", "language": "...", "stars": 0, "url": "..." }],
  "ats_score": 98
}
```

## ⚙️ Run Locally

**Prerequisites:** Python 3.10+, Node.js 18+, a free [Groq API key](https://console.groq.com/keys) and a GitHub token (avoids API rate limits).

### 1. Backend

```bash
cd backend
pip install -r requirements.txt
cp .env.example .env        # then add GROQ_API_KEY and GITHUB_TOKEN
uvicorn main:app --reload   # http://localhost:8000
```

### 2. Frontend

```bash
cd frontend
cp .env.example .env.local  # NEXT_PUBLIC_BACKEND_URL=http://localhost:8000
npm install
npm run dev                 # http://localhost:3000
```

## 🛣️ Roadmap

- Rank projects by stars, recency and README quality instead of the first six repos
- One-click deploy of the generated portfolio
- Resume (PDF) export alongside the portfolio
- Job-description matching for a role-specific ATS score

---

<div align="center">

Made with ❤️ by **[Kush Patel](https://github.com/kushpatel2601)** at DevHeat 2026

</div>
