<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=240&color=0:0D0D0D,50:3B0764,100:7C3AED&section=header&text=Rohit%20Kumar&fontSize=58&fontColor=FFFFFF&fontAlignY=40&desc=Full%20Stack%20Developer%20%E2%80%94%20Backend-first%20%C2%B7%20AI-integrated%20%C2%B7%20Production-ready&descSize=17&descAlignY=62&descColor=C4B5FD" width="100%" />

</div>

<div align="center">

[![Portfolio](https://img.shields.io/badge/%F0%9F%8C%90%20Portfolio-roulportfolio.vercel.app-7C3AED?style=for-the-badge&labelColor=0D0D0D)](https://roulportfolio.vercel.app)
&nbsp;
[![LinkedIn](https://img.shields.io/badge/%F0%9F%92%BC%20LinkedIn-roul--max-0A66C2?style=for-the-badge&labelColor=0D0D0D)](https://linkedin.com/in/roul-max)
&nbsp;
[![Email](https://img.shields.io/badge/%F0%9F%93%A7%20Email-rohitkumarrrx%40gmail.com-EA4335?style=for-the-badge&labelColor=0D0D0D)](mailto:rohitkumarrrx@gmail.com)

<br/>

![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=16&duration=3000&pause=1000&color=A78BFA&center=true&vCenter=true&width=600&lines=Building+secure%2C+scalable+full-stack+products;RBAC+%E2%80%94+in+middleware%2C+not+the+UI;Zod+validation+before+data+hits+the+DB;AI+that+is+structured%2C+validated+%26+auditable;TypeScript+end-to-end%2C+always)

</div>

<br/>

---

## 👨‍💻 &nbsp;About Me

```ts
const rohit = {
  role      : "Full Stack Developer",
  education : "B.Tech CSE (AI) · IIMT College of Engineering · 2026",
  location  : "Ghaziabad, Uttar Pradesh, India",
  openTo    : ["SDE roles", "Full Stack roles"],
  focus     : [
    "Secure backends — auth, RBAC, validation done right",
    "Relational data integrity — schema-first, constraint-first",
    "Structured AI integration — schemas, validation, audit logs",
    "Production deployments — containerised, observable, resilient",
  ],
};
```

> I build complete web products — from database schema to deployed UI.
> My focus is the backend layer most people skip: **auth that's actually secure**, **RBAC that lives in middleware**, **validation before data touches the DB**, and **AI that's auditable, not a prompt wrapper**.

<br/>

---

## 🛠️ &nbsp;Tech Stack

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts,js,react,nextjs,nodejs,express,postgres,mongodb,supabase,firebase,tailwind,vite,docker,git,vercel,python&perline=8&theme=dark" />
  <img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,nodejs,express,postgres,mongodb,supabase,firebase,tailwind,vite,docker,git,vercel,python&perline=8&theme=light" alt="Tech Stack" />
</picture>

</div>

<br/>

<div align="center">

| Layer | Technologies |
|:---:|:---|
| 🎨 **Frontend** | React · Next.js App Router · TypeScript · Tailwind CSS · Vite · Framer Motion |
| ⚙️ **Backend** | Node.js · Express · REST APIs · JWT · RBAC · WebSockets · Zod |
| 🗄️ **Databases** | PostgreSQL · MongoDB · Supabase · Firebase Firestore |
| 🤖 **AI / LLM** | Google Gemini · Schema-constrained JSON · TTS · Voice interfaces |
| 💳 **Payments** | Razorpay |
| 🚀 **DevOps** | Docker Compose · Vercel · Render · Cloud Run |

</div>

<br/>

---

## 🏛️ &nbsp;Featured Project — ERP Platform

<div align="center">

### [College Enterprise Resource Planning System](https://github.com/Roul-max/ERP)

[![Live Demo](https://img.shields.io/badge/%F0%9F%9A%80%20Live%20Demo-aceerp.vercel.app-7C3AED?style=for-the-badge&labelColor=0D0D0D)](https://aceerp.vercel.app)
&nbsp;
[![Source Code](https://img.shields.io/badge/%F0%9F%94%8E%20Source%20Code-Roul--max%2FERP-24292F?style=for-the-badge&logo=github&logoColor=white&labelColor=0D0D0D)](https://github.com/Roul-max/ERP)

*A production-grade, multi-role ERP for college operations — 3 isolated role surfaces, 13 modules, fully containerised.*

</div>

<br/>

**System Architecture**

```
╔══════════════════════════════════════════════════════════════════╗
║           FRONTEND  ·  React + Vite + TypeScript                 ║
║  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐    ║
║  │  Admin  Portal  │ │ Faculty  Portal │ │ Student  Portal │    ║
║  └────────┬────────┘ └────────┬────────┘ └────────┬────────┘    ║
╚═══════════╪══════════════════╪═══════════════════╪═════════════╝
            │                  │                   │   HTTP / REST
╔═══════════▼══════════════════▼═══════════════════▼═════════════╗
║           BACKEND  ·  Express + TypeScript                       ║
║                                                                  ║
║   ┌──────────────┐   ┌──────────────┐   ┌──────────────────┐   ║
║   │   JWT Auth   │ → │     RBAC     │ → │  Zod Validators  │   ║
║   └──────────────┘   └──────────────┘   └────────┬─────────┘   ║
║                                                   ↓             ║
║                                         ┌──────────────────┐   ║
║                                         │  Service  Layer  │   ║
║                                         └────────┬─────────┘   ║
║                                                   ↓             ║
║                                         ┌──────────────────┐   ║
║                                         │    PostgreSQL    │   ║
║                                         └──────────────────┘   ║
║                                                                  ║
║   Vitest Suite → auth · students · attendance · exams ·         ║
║                  finance · analytics                             ║
╚══════════════════════════════════════════════════════════════════╝
```

<br/>

**Module × Role Access Matrix**

| Module | 🔴 Admin | 🟡 Faculty | 🟢 Student |
|:--|:--|:--|:--|
| 👥 Students | Full CRUD · enrolment | — | Profile · results |
| 📚 Academics | Course management · scheduler | My courses · mark attendance | My courses · attendance |
| 📝 Exams | Create · schedule · publish | Grade submissions | View results |
| 💰 Finance | Fee records · payroll | — | Fee status · payment history |
| 🏢 HR & Payroll | Staff records · salary runs | — | — |
| 📖 Library | Book inventory · issue/return | — | — |
| 🏠 Hostel | Room allocation · occupancy | — | — |
| 📊 Analytics | Enrolment · revenue · attendance trends | — | — |
| 🤖 AI Insights | Gemini institutional summaries | — | — |
| 📄 Reports | Exportable academic & financial | — | — |
| 🔍 Audit Log | Full action trail across all roles | — | — |
| 📢 Communication | Announcements · notifications | — | — |
| 📁 Documents | Upload · manage · distribute | — | — |

<br/>

**Key Engineering Decisions**

<table>
<tr>
<td width="50%" valign="top">

**🔐 RBAC in middleware, not the UI**
Role checks are enforced on every Express route. The client cannot bypass them by manipulating state or calling endpoints directly.

</td>
<td width="50%" valign="top">

**✅ Zod on every route**
Malformed payloads are rejected before they reach the service layer. The service layer never receives unvalidated input.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🏗️ Thin controllers, typed services**
All business logic lives in typed service classes. Controllers are one-liners. This is what makes the Vitest suite straightforward to write and maintain.

</td>
<td width="50%" valign="top">

**🔑 Short-lived JWT tokens**
Refresh flow is handled server-side. Credentials are never exposed to the client.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**📦 Independent containers**
Frontend and backend are separate Docker services orchestrated with Compose — independently deployable, independently scalable. Typed end-to-end with shared TypeScript contracts.

</td>
</tr>
</table>

<div align="center">

`TypeScript` `React` `Vite` `Tailwind CSS` `Node.js` `Express` `PostgreSQL` `JWT` `RBAC` `Zod` `Docker Compose` `Vitest` `Gemini`

</div>

<br/>

---

## 🔭 &nbsp;Currently Building

<div align="center">

### CloudOps AI Agent &nbsp;·&nbsp; Enterprise Multi-Agent Platform

*Natural language → real tool execution → structured, auditable output*

</div>

```
┌─────────────┐     ┌──────────┐     ┌──────────────────────────┐     ┌────────┐
│  Next.js UI │ ──▶ │ FastAPI  │ ──▶ │  Google ADK / LangGraph  │ ──▶ │ Gemini │
└─────────────┘     └──────────┘     └────────────┬─────────────┘     └────────┘
                                                   │
                              ┌────────────────────┼────────────────────┐
                              ▼                    ▼                    ▼
                        PostgreSQL          Drive · Sheets         Gmail · Web
```

**Design goals:** multi-agent orchestration · tool calling · RBAC · audit logs · agent memory · human-in-the-loop approval · agent evaluation · Cloud Run deployment

<div align="center">

`Next.js` `FastAPI` `Google ADK` `LangGraph` `Gemini` `PostgreSQL` `Cloud Run`

</div>

<br/>

---

## 💡 &nbsp;Engineering Principles

<div align="center">

<table>
<tr>
<td align="center" width="25%">

**🖥️ Server is the<br/>source of truth**

Prices, totals and permissions are always validated server-side. The client is a display layer — it can lie, and the server assumes it will.

</td>
<td align="center" width="25%">

**🧮 Business logic stays<br/>deterministic**

AI handles language and patterns. Numbers, access rules and financial calculations live in plain, testable code that doesn't hallucinate.

</td>
<td align="center" width="25%">

**🤖 Constrain AI output<br/>before persisting**

Structured schemas, validation on every response, retry on malformed output, full interaction log. AI is a component, not a black box.

</td>
<td align="center" width="25%">

**🔒 Auth and roles are<br/>architecture**

RBAC and audit trails are designed in from day one. Bolting them on later means you missed something.

</td>
</tr>
</table>

</div>

<br/>

---

## 📊 &nbsp;GitHub Stats

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Roul-max&show_icons=true&hide_border=true&count_private=true&bg_color=0D1117&title_color=A78BFA&icon_color=7C3AED&text_color=C9D1D9&ring_color=7C3AED" />
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=Roul-max&show_icons=true&hide_border=true&count_private=true&bg_color=FAFAFA&title_color=7C3AED&icon_color=7C3AED&text_color=24292F&ring_color=7C3AED" alt="GitHub stats" />
</picture>
&nbsp;
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Roul-max&layout=compact&hide_border=true&bg_color=0D1117&title_color=A78BFA&text_color=C9D1D9&langs_count=6" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Roul-max&layout=compact&hide_border=true&bg_color=FAFAFA&title_color=7C3AED&text_color=24292F&langs_count=6" alt="Top languages" />
</picture>

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=Roul-max&hide_border=true&background=0D1117&ring=7C3AED&fire=A78BFA&currStreakLabel=A78BFA&sideLabels=C9D1D9&dates=6B7280&currStreakNum=FFFFFF&sideNums=FFFFFF" />
  <img src="https://streak-stats.demolab.com?user=Roul-max&hide_border=true&background=FAFAFA&ring=7C3AED&fire=7C3AED&currStreakLabel=7C3AED&sideLabels=24292F&dates=6B7280&currStreakNum=24292F&sideNums=24292F" alt="GitHub Streak" />
</picture>

</div>

<br/>

---

<div align="center">

<sub>📍 Ghaziabad, Uttar Pradesh, India &nbsp;·&nbsp; <a href="mailto:rohitkumarrrx@gmail.com">rohitkumarrrx@gmail.com</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/roul-max">linkedin.com/in/roul-max</a> &nbsp;·&nbsp; <a href="https://roulportfolio.vercel.app">roulportfolio.vercel.app</a></sub>

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:7C3AED,50:3B0764,100:0D0D0D&section=footer" width="100%" />

</div>
