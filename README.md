<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=gradient&customColorList=12&section=header&text=Rohit%20Kumar&fontSize=52&fontColor=fff&fontAlignY=36&desc=Full%20Stack%20Developer%20%E2%80%94%20Backend-first%2C%20AI-integrated%2C%20Production-ready&descSize=16&descAlignY=58&descColor=ccc" width="100%" />

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-roulportfolio.vercel.app-7C3AED?style=for-the-badge&logo=vercel&logoColor=white&labelColor=0D0D0D)](https://roulportfolio.vercel.app)
&nbsp;
[![LinkedIn](https://img.shields.io/badge/LinkedIn-roul--max-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0D0D0D)](https://linkedin.com/in/roul-max)
&nbsp;
[![Email](https://img.shields.io/badge/Email-rohitkumarrrx@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0D0D0D)](mailto:rohitkumarrrx@gmail.com)

<br/>

</div>

---

### About

I build complete web products — from database schema to deployed UI. My focus is on the backend layer that most people skip: auth that's actually secure, RBAC that lives in middleware not the UI, validation before data ever touches the database, and AI integrations that are structured and auditable rather than a thin prompt wrapper.

Currently finishing **B.Tech CSE (AI)** at IIMT College of Engineering, Greater Noida · Class of 2026.
Open to **SDE** and **Full Stack** roles.

---

### Tech Stack

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts,react,nextjs,nodejs,express,postgres,mongodb,supabase,firebase,tailwind,vite,docker,git,vercel&perline=7&theme=dark" />
  <img src="https://skillicons.dev/icons?i=ts,react,nextjs,nodejs,express,postgres,mongodb,supabase,firebase,tailwind,vite,docker,git,vercel&perline=7&theme=light" alt="Tech stack icons" />
</picture>

</div>

<br/>

| | |
|:--|:--|
| **Frontend** | React · Next.js App Router · TypeScript · Tailwind CSS · Vite · Framer Motion |
| **Backend** | Node.js · Express · REST APIs · JWT · RBAC · WebSockets · Zod |
| **Databases** | PostgreSQL · MongoDB · Supabase · Firebase Firestore |
| **AI / LLM** | Google Gemini · schema-constrained JSON · TTS · voice interfaces |
| **Payments** | Razorpay |
| **DevOps** | Docker Compose · Vercel · Render · Cloud Run |

---

### Featured Project

<div align="center">

### 🏛️ [ERP — College Enterprise Resource Planning](https://github.com/Roul-max/ERP)

[![Live](https://img.shields.io/badge/Live%20Demo-aceerp.vercel.app-7C3AED?style=for-the-badge&logo=vercel&logoColor=white&labelColor=0D0D0D)](https://aceerp.vercel.app)
&nbsp;
[![Repo](https://img.shields.io/badge/Source%20Code-Roul--max%2FERP-24292F?style=for-the-badge&logo=github&logoColor=white&labelColor=0D0D0D)](https://github.com/Roul-max/ERP)

</div>

A production-grade, multi-role ERP platform for college operations. Three completely isolated role surfaces — **Admin**, **Faculty**, **Student** — each with their own route tree, permission boundary, and data scope. Frontend and backend are independent containerised services; neither knows how the other is deployed.

```
┌─────────────────────────────────────────────────────────────┐
│  Frontend  ·  React + Vite + TypeScript                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Admin Portal │  │Faculty Portal│  │Student Portal│      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
└─────────┼─────────────────┼─────────────────┼──────────────┘
          │                 │                 │  REST
┌─────────▼─────────────────▼─────────────────▼──────────────┐
│  Backend  ·  Express + TypeScript                           │
│                                                             │
│  JWT Auth  →  RBAC Middleware  →  Zod Validators            │
│                                    ↓                        │
│                             Service Layer                   │
│                                    ↓                        │
│                            PostgreSQL                       │
│                                                             │
│  Test Suite · Vitest  (auth, students, attendance,          │
│                         exams, finance, analytics)          │
└─────────────────────────────────────────────────────────────┘
```

**Module coverage**

| Domain | Admin | Faculty | Student |
|:--|:--|:--|:--|
| Students | Full CRUD · enrolment | — | Profile · results |
| Academics | Course management · scheduler | My courses · mark attendance | My courses · attendance |
| Exams | Create · schedule · publish | Grade submissions | View results |
| Finance | Fee records · payroll | — | Fee status · payment history |
| HR & Payroll | Staff records · salary runs | — | — |
| Library | Book inventory · issue/return | — | — |
| Hostel | Room allocation · occupancy | — | — |
| Analytics | Enrolment trends · revenue · attendance rates | — | — |
| AI Insights | Gemini-powered institutional summaries | — | — |
| Reports | Exportable academic & financial reports | — | — |
| Audit Log | Full action trail across all roles | — | — |
| Communication | Announcements · notifications | — | — |
| Documents | Upload · manage · distribute | — | — |

**Key decisions**

> **RBAC lives in middleware, not the UI.** Role checks are enforced on every Express route. The client cannot bypass them by manipulating state or calling endpoints directly.

> **Zod on every route.** Malformed payloads are rejected before they reach the service layer. The service layer never receives unvalidated input.

> **Thin controllers, typed services.** All business logic lives in typed service classes. Controllers are one-liners. This is what makes the Vitest suite straightforward to write and maintain.

> **JWT with short-lived access tokens.** Refresh flow is handled server-side. Credentials are never exposed to the client.

> **Typed end-to-end.** Shared TypeScript contracts between the frontend API client and backend response shapes. A whole class of runtime errors simply doesn't exist.

`TypeScript` `React` `Vite` `Tailwind CSS` `Node.js` `Express` `PostgreSQL` `JWT` `RBAC` `Zod` `Docker Compose` `Vitest` `Gemini`

---

### Currently Building

**CloudOps AI Agent** — an enterprise multi-agent platform that takes a natural-language request and executes it with real tools: finding files, summarising data, flagging anomalies, writing to Sheets.

```
Next.js UI  →  FastAPI  →  Google ADK / LangGraph  →  Gemini
                                    ↓
                          PostgreSQL · Drive · Sheets · Gmail
```

Design goals: multi-agent orchestration · tool calling · RBAC · audit logs · agent memory · human-in-the-loop approval · agent evaluation · Cloud Run deployment.

`Next.js` `FastAPI` `Google ADK` `LangGraph` `Gemini` `PostgreSQL` `Cloud Run`

---

### Engineering Principles

**The server is the source of truth.**
Prices, totals and permissions are always computed and validated server-side. The client is a display layer — it can lie, and the server assumes it will.

**Business logic stays deterministic.**
AI handles language and pattern recognition. Numbers, access rules and financial calculations live in plain, testable code that doesn't hallucinate.

**Constrain AI output before persisting.**
Structured response schemas, validation on every response, retry on malformed output, full interaction log for auditability. AI is a component, not a black box.

**Auth and roles are architecture, not afterthought.**
RBAC and audit trails are designed in from day one. Bolting them on later means you missed something.

---

### Stats

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Roul-max&show_icons=true&hide_border=true&count_private=true&bg_color=0D1117&title_color=8B5CF6&icon_color=8B5CF6&text_color=C9D1D9&ring_color=7C3AED" />
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Roul-max&show_icons=true&hide_border=true&count_private=true&bg_color=FAFAFA&title_color=7C3AED&icon_color=7C3AED&text_color=24292F&ring_color=7C3AED" alt="GitHub stats" />
</picture>
&nbsp;
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Roul-max&layout=compact&hide_border=true&bg_color=0D1117&title_color=8B5CF6&text_color=C9D1D9&langs_count=6" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Roul-max&layout=compact&hide_border=true&bg_color=FAFAFA&title_color=7C3AED&text_color=24292F&langs_count=6" alt="Top languages" />
</picture>

<br/><br/>

[![GitHub Streak](https://streak-stats.demolab.com?user=Roul-max&hide_border=true&background=0D1117&ring=7C3AED&fire=8B5CF6&currStreakLabel=8B5CF6&sideLabels=C9D1D9&dates=6B7280&currStreakNum=FFFFFF&sideNums=FFFFFF&theme=dark)](https://git.io/streak-stats)

</div>

---

<div align="center">

<sub>Ghaziabad, Uttar Pradesh, India &nbsp;·&nbsp; <a href="mailto:rohitkumarrrx@gmail.com">rohitkumarrrx@gmail.com</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/roul-max">linkedin.com/in/roul-max</a></sub>

<img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=gradient&customColorList=12&section=footer" width="100%" />

</div>
