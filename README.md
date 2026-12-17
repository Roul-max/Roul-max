# Rohit Kumar — Full Stack Developer

[![Portfolio](https://img.shields.io/badge/Portfolio-roulportfolio.vercel.app-7C3AED?style=flat-square&logo=vercel&logoColor=white&labelColor=18181B)](https://roulportfolio.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-roul--max-0A66C2?style=flat-square&logo=linkedin&logoColor=white&labelColor=18181B)](https://linkedin.com/in/roul-max)
[![Email](https://img.shields.io/badge/Email-rohitkumarrrx%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white&labelColor=18181B)](mailto:rohitkumarrrx@gmail.com)

Full stack developer focused on **secure backends, relational data integrity, and structured LLM integration**. I build complete products — auth, RBAC, payments, AI pipelines, deployments — and I care about the parts that break in production.

B.Tech CSE (AI) · IIMT College of Engineering, Greater Noida · Class of 2026 · Open to SDE and Full Stack roles.

---

## Stack

| Layer | Technologies |
|:--|:--|
| Frontend | React, Next.js (App Router), TypeScript, Tailwind CSS, Vite, Framer Motion |
| Backend | Node.js, Express.js, REST APIs, JWT, RBAC, WebSockets |
| Databases | PostgreSQL, MongoDB, Supabase, Firebase Firestore |
| AI / LLM | Google Gemini (`@google/genai`), schema-constrained JSON, TTS, voice interfaces |
| Payments | Razorpay |
| DevOps | Docker Compose, Vercel, Render, Cloud Run |

---

## Featured Project

### [ACE-ERP](https://github.com/Roul-max/ACE-ERP) · Multi-Module Enterprise Resource Planning

A production-grade ERP system built with a clean separation of concerns: the frontend and backend are independent services, each containerised and deployable on their own. Authentication is JWT-based with role-based access control enforced at the API layer — roles are not a UI concern.

```mermaid
flowchart LR
    A[React + TypeScript UI] --> B[Express REST API]
    B --> C[RBAC middleware]
    C --> D[Business logic services]
    D --> E[(PostgreSQL)]
    B --> F[JWT auth]
```

**Key decisions:**
- Separate containers for frontend and backend — no monolith coupling, each scales independently
- RBAC enforced server-side on every protected route, not just hidden in the UI
- JWT with short-lived access tokens; refresh flow handled without exposing credentials to the client
- Typed end-to-end with TypeScript — shared contracts between layers reduce runtime surprises

`TypeScript` `Node.js` `Express` `JWT` `RBAC` `PostgreSQL` `Docker Compose`

[Source code](https://github.com/Roul-max/ACE-ERP)

---

## Currently Building

### CloudOps AI Agent · Enterprise Multi-Agent Platform

An agent that takes a natural-language request — "find last month's sales report, flag unusual drops, create a summary Sheet" — and executes it using real tools.

```mermaid
flowchart LR
    A[Next.js UI] --> B[FastAPI]
    B --> C[Google ADK / LangGraph]
    C --> D[Gemini]
    C --> E[(PostgreSQL)]
    C --> F[Drive · Sheets · Gmail · Web]
```

Design goals: multi-agent orchestration, tool calling, RBAC, audit logs, agent memory, human-in-the-loop approval for sensitive actions, agent evaluation, Cloud Run deployment.

`Next.js` `FastAPI` `Google ADK` `LangGraph` `Gemini` `PostgreSQL` `Cloud Run`

---

## Engineering Principles

**Server is the source of truth.** Prices, totals and permissions are always validated server-side. The client is a display layer.

**Business logic stays deterministic.** AI handles language and pattern recognition. Numbers, access rules and financial calculations live in plain, testable code.

**Constrain AI output before persisting.** Structured response schemas, validation on every response, retry on malformed output, full interaction log for auditability.

**Auth and roles are architecture, not afterthought.** RBAC and audit trails are designed in from day one, not bolted on later.

---

## Stats

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Roul-max&show_icons=true&hide_border=true&count_private=true&bg_color=0D1117&title_color=8B5CF6&icon_color=8B5CF6&text_color=C9D1D9" />
    <img height="160" src="https://github-readme-stats.vercel.app/api?username=Roul-max&show_icons=true&hide_border=true&count_private=true&bg_color=FFFFFF&title_color=7C3AED&icon_color=7C3AED&text_color=24292F" alt="GitHub stats" />
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Roul-max&layout=compact&hide_border=true&bg_color=0D1117&title_color=8B5CF6&text_color=C9D1D9" />
    <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Roul-max&layout=compact&hide_border=true&bg_color=FFFFFF&title_color=7C3AED&text_color=24292F" alt="Top languages" />
  </picture>
</p>

---

<sub>Ghaziabad, Uttar Pradesh, India · [rohitkumarrrx@gmail.com](mailto:rohitkumarrrx@gmail.com) · [linkedin.com/in/roul-max](https://linkedin.com/in/roul-max)</sub>
