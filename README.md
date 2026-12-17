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

### [ERP](https://github.com/Roul-max/ERP) · College Enterprise Resource Planning Platform

> **Live → [aceerp.vercel.app](https://aceerp.vercel.app)**

A full-scale, multi-role ERP system for college operations. Three distinct role surfaces — Admin, Faculty, Student — each with their own route tree and permission boundary, enforced at the API layer. Frontend and backend are independent containerised services orchestrated with Docker Compose.

```mermaid
flowchart TD
    subgraph Client ["Frontend · React + Vite + TypeScript"]
        A1[Admin Portal]
        A2[Faculty Portal]
        A3[Student Portal]
    end

    subgraph Server ["Backend · Express + TypeScript"]
        B1[JWT Auth middleware]
        B2[RBAC middleware]
        B3[Zod validators]
        B4[Service layer]
        B5[Test suite · Vitest]
    end

    subgraph Data ["Data"]
        C1[(PostgreSQL)]
    end

    Client -->|REST| B1 --> B2 --> B3 --> B4 --> C1
```

**Modules**

| Domain | Admin | Faculty | Student |
|:--|:--|:--|:--|
| Students | Full CRUD, enrolment | — | Profile, results |
| Academics | Course management, scheduler | My courses, mark attendance | My courses, attendance |
| Exams | Create, schedule, publish | Grade submissions | View results |
| Finance | Fee records, payroll | — | Fee status, payment history |
| HR & Payroll | Staff records, salary runs | — | — |
| Library | Book inventory, issue/return | — | — |
| Hostel | Room allocation, occupancy | — | — |
| Analytics | Enrolment trends, revenue, attendance rates | — | — |
| AI Insights | Gemini-powered institutional summaries | — | — |
| Reports | Exportable academic and financial reports | — | — |
| Audit Log | Full action trail across all roles | — | — |
| Communication | Announcements, notifications | — | — |
| Documents | Upload, manage, distribute | — | — |

**Architecture decisions**

- **Separate containers** — frontend and backend are independently deployable; no monolith coupling
- **RBAC at the API layer** — role checks live in Express middleware, not in the UI; the client cannot bypass them
- **Zod validation on every route** — malformed payloads are rejected before they reach the service layer
- **Service layer isolation** — controllers are thin; all business logic lives in typed service classes, making the test suite straightforward
- **JWT with short-lived access tokens** — refresh flow handled server-side without exposing credentials to the client
- **Typed end-to-end** — shared TypeScript contracts between frontend API client and backend response shapes eliminate a class of runtime errors
- **Test coverage** — Vitest suites for auth, students, attendance, exams, finance, and analytics

`TypeScript` `React` `Vite` `Tailwind CSS` `Node.js` `Express` `PostgreSQL` `JWT` `RBAC` `Zod` `Docker Compose` `Vitest` `Gemini`

[Source code](https://github.com/Roul-max/ERP) · [Live demo](https://aceerp.vercel.app)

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
