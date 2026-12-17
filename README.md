# Rohit Kumar — Full Stack Developer

[![Portfolio](https://img.shields.io/badge/Portfolio-roulportfolio.vercel.app-7C3AED?style=flat-square&logo=vercel&logoColor=white&labelColor=18181B)](https://roulportfolio.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-roul--max-0A66C2?style=flat-square&logo=linkedin&logoColor=white&labelColor=18181B)](https://linkedin.com/in/roul-max)
[![Email](https://img.shields.io/badge/Email-rohitkumarrrx%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white&labelColor=18181B)](mailto:rohitkumarrrx@gmail.com)

Full stack developer focused on **secure backends, relational data integrity, and structured LLM integration**. I build complete products — auth, RBAC, payments, AI pipelines, deployments — and I care about the parts that break in production.

Currently finishing B.Tech CSE (AI) at IIMT College of Engineering, Greater Noida · Class of 2026. Open to SDE and Full Stack roles.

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

## Projects

### [Rayeva-AI](https://github.com/Roul-max/Rayeva-AI) · Sustainable Commerce Platform
[Live](https://rayeva-ai.vercel.app)

AI-powered e-commerce platform where catalog intelligence and impact reporting are automated, but business logic stays deterministic.

The core design decision: AI never computes numbers. Carbon avoided and plastic saved are calculated by backend rules; Gemini only renders them into a human-readable statement. Every AI call is schema-constrained, validated before persistence, retried up to twice on malformed output, and logged with prompt, raw response, timestamp and status.

```mermaid
flowchart LR
    A[React + Vite] --> B[Express controllers]
    B --> C[Business-logic services]
    C --> D[Gemini · responseSchema]
    D --> E[Validation + retry ≤2x]
    E --> F[(Firestore)]
```

`React` `Vite` `Tailwind CSS` `Node.js` `Express` `Gemini` `Firestore`

---

### [Papriwala](https://github.com/Roul-max/Papriwala) · Production POS & Digital Ordering

Live point-of-sale system for a retail sweets shop. Real orders, real money, real staff.

Hardened for production: server-validated order totals (client totals are never trusted), atomic stock decrements via a Postgres RPC to prevent overselling under concurrent load, bcrypt-hashed credentials, WebSocket order updates, and thermal printer + cash drawer integration through QZ Tray.

`Next.js` `TypeScript` `Supabase` `PostgreSQL` `WebSockets` `RBAC`

---

### [ACE-ERP](https://github.com/Roul-max/ACE-ERP) · Multi-Module ERP

Multi-module ERP with JWT authentication and role-based access control. Frontend and backend are separate services containerised with Docker Compose — each deployable and scalable independently.

`TypeScript` `JWT` `RBAC` `Docker Compose`

---

### [Impulse](https://github.com/Roul-max/Impulse) · E-Commerce Storefront
[Live](https://impulse-wine-delta.vercel.app)

Full-stack storefront with Razorpay payment integration and a Gemini-powered product assistant. Dedicated backend, client-side routing, typed end-to-end with TypeScript.

`React` `TypeScript` `Vite` `Razorpay` `Gemini`

---

### [GharPayy](https://github.com/Roul-max/GharPayy) · Property Rental CRM

Rental property management with Supabase (PostgreSQL) as the data layer and Razorpay for payment collection.

`Supabase` `PostgreSQL` `Razorpay`

---

### [Catherine](https://catherine-ai.vercel.app) · Voice-First AI Assistant

Next.js + Gemini assistant with a resilient speech pipeline: Gemini TTS as primary, Web Speech API as automatic fallback. Stays functional when the primary voice service is unavailable.

`Next.js` `Gemini TTS` `Web Speech API`

---

### Other

| Project | Description | Stack |
|:--|:--|:--|
| [Mine](https://github.com/Roul-max/Mine) | Developer portfolio · [Live](https://roulportfolio.vercel.app) | React, TypeScript, Vite, Tailwind, Framer Motion |
| [Speech](https://github.com/Roul-max/Speech) | Waveform visualisation + ZIP export, Supabase-backed · [Live](https://speech-orcin-ten.vercel.app) | React, TypeScript, WaveSurfer.js, Supabase |
| [Quiz-Website](https://github.com/Roul-max/Quiz-Website) | Browser quiz with JS question bank | HTML, CSS, JavaScript |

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
