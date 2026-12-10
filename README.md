<div align="center">
  <img src="./assets/banner.svg" alt="Reben — AI-native full-stack developer" width="100%" />
</div>

<div align="center">
  <a href="https://ben4dev.vercel.app">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&pause=1400&color=38BDF8&center=true&vCenter=true&width=760&lines=AI-native+full-stack+developer;I+ship+AI+features+that+survive+real+users;On-device+RAG+when+the+data+cannot+leave;Author+of+krna+on+PyPI" alt="Typing intro" />
  </a>
  <br/>
  <a href="https://ben4dev.vercel.app"><img src="https://img.shields.io/badge/Portfolio-ben4dev.vercel.app-0B1220?style=flat-square&logo=vercel&logoColor=38BDF8" alt="Portfolio" /></a>
  <a href="https://pypi.org/project/krna/"><img src="https://img.shields.io/pypi/v/krna?style=flat-square&logo=pypi&logoColor=white&label=krna" alt="krna on PyPI" /></a>
  <a href="mailto:benjamesduag.edu@gmail.com"><img src="https://img.shields.io/badge/Email-b0b8c4?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/ben-james-duag/"><img src="https://img.shields.io/badge/LinkedIn-b0b8c4?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <img src="https://komarev.com/ghpvc/?username=Meseten&style=flat-square&color=38BDF8&label=profile+views" alt="Profile views" />
</div>

---

I build AI-native products end to end: the interface, the API, the data layer, and the model in the middle. I care about the part most AI demos skip — what happens when the key leaks, the model is retired, the network is gone, or a user types nonsense to burn your quota.

I ship them for real offices: a water district, a municipal franchise unit, a public market budget.

```yaml
role:      AI-native full-stack developer
name:      Ben James Duag
based:     Cavite, Philippines  (UTC+8)
builds:    TypeScript · Python · Rust · Kotlin · SQL
models:    Gemini · Groq · Llama 3 · Mistral · TensorFlow Lite
focus:     local-first apps, retrieval, budget-aware inference
status:    BS Computer Science, Cavite State University – Naic (2027)
```

<sub>Numbers below are countable in the linked code: **1** package on PyPI · **11** scheduling algorithms · **10** SQL migrations · **20** end-to-end specs · **6** production systems.</sub>

---

## Signature work

<table>
<tr>
<td width="50%" valign="top">

**coci — AI meal planner**<br/>
`Next.js · Gemini · Supabase`

Pantry in, a week of cookable meals out, priced against real palengke rates.

- a gate that refuses mash, non-food text and prompt injection **before** a quota slot or a token is spent → [`ai-input.ts`](https://github.com/Meseten/COSC105_ABBDMQ/blob/main/src/lib/ai-input.ts)
- three-model fallback chain, structured JSON, server-only key → [`gemini.ts`](https://github.com/Meseten/COSC105_ABBDMQ/blob/main/src/lib/gemini.ts)
- per-user cooldown and daily cap, claimed after validation → [`api/assistant/route.ts`](https://github.com/Meseten/COSC105_ABBDMQ/blob/main/src/app/api/assistant/route.ts)
- 20 Playwright specs, including the AI boundary → [`tests/e2e`](https://github.com/Meseten/COSC105_ABBDMQ/tree/main/tests/e2e)

[live](https://cocicoci.vercel.app) · [repo](https://github.com/Meseten/COSC105_ABBDMQ)

</td>
<td width="50%" valign="top">

**krna — published optimizer**<br/>
`Python · NumPy · scikit-learn`

A gradient-free swarm algorithm on PyPI, modeled on how running bamboo spreads.

- exploration by Lévy flight, exploitation by finite-difference gradients → [`skroa.py`](https://github.com/Meseten/KRNA/blob/main/krna/skroa.py)
- swarm repair operators: sympodial clamping, culm abortion → [`operators.py`](https://github.com/Meseten/KRNA/blob/main/krna/operators.py)
- benchmarks with Wilcoxon tests, multi-objective variant, scikit-learn tuner → [`benchmarks.py`](https://github.com/Meseten/KRNA/blob/main/krna/benchmarks.py) · [`ml_tuning.py`](https://github.com/Meseten/KRNA/blob/main/krna/ml_tuning.py)
- the algorithm, written out → [`SKROA.md`](https://github.com/Meseten/KRNA/blob/main/algorithms/SKROA.md)

[package](https://pypi.org/project/krna/) · [repo](https://github.com/Meseten/KRNA)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**PASADA — franchise registry**<br/>
`Tauri 2 · Rust · FastAPI · SQLite`

A desktop app for a municipal office with no reliable internet.

- Rust shell with updater, single-instance lock and a supervised sidecar → [`Cargo.toml`](https://github.com/Meseten/PASADA/blob/main/frontend/src-tauri/Cargo.toml)
- peers found by UDP broadcast, records pulled over LAN, no server → [`sync_engine.py`](https://github.com/Meseten/PASADA/blob/main/backend/sync_engine.py) · [protocol](https://github.com/Meseten/PASADA/blob/main/docs/SYNC_PROTOCOL.md)
- a model card for the document layer → [`ML_MODEL_CARD.md`](https://github.com/Meseten/PASADA/blob/main/docs/ML_MODEL_CARD.md)
- its own security review → [`SECURITY_PENTEST.md`](https://github.com/Meseten/PASADA/blob/main/docs/SECURITY_PENTEST.md)

[repo](https://github.com/Meseten/PASADA)

</td>
<td width="50%" valign="top">

**AGWA Water Services**<br/>
`React · Firebase · Stripe · Groq`

The daily platform of a real water district: readings, billing, payments, tickets.

- assistant for routine questions → [`deepseekService.js`](https://github.com/Meseten/AGWA-Water-Services-Inc.-DPR/blob/main/src/services/deepseekService.js)
- signed webhook, then a server-side verify before a bill is marked paid → [`stripeWebhook.js`](https://github.com/Meseten/AGWA-Water-Services-Inc.-DPR/blob/main/api/stripeWebhook.js)
- demand forecasting on random forest and multivariate regression → [`DemandForecastingSection.jsx`](https://github.com/Meseten/AGWA-Water-Services-Inc.-DPR/blob/main/src/features/admin/DemandForecastingSection.jsx)

[live](https://agwa-wsinc.vercel.app) · [repo](https://github.com/Meseten/AGWA-Water-Services-Inc.-DPR)

</td>
</tr>
</table>

<details>
<summary><b>More builds</b> — local RAG, on-device gallery search, network design, quality evaluation</summary>

<br/>

| Project | What it is | Stack |
| --- | --- | --- |
| **Local RAG for ordinances** | Answers questions over municipal documents with nothing leaving the machine. Retrieval and generation are separate layers, so the model swaps without touching retrieval. | Llama 3 8B, Mistral, Ollama, Python |
| **Gallry** | Android gallery with swipe triage, TFLite embeddings indexed at idle time, and local retrieval-augmented search. Works in airplane mode. | Kotlin, Room, TensorFlow Lite |
| **[OS Scheduler Ultima](https://schedultima.vercel.app)** | 11 CPU scheduling algorithms racing on one workload, with Gantt charts, per-process metrics and a decision log → [`scheduler.ts`](https://github.com/Meseten/cpu-scheduler/blob/main/app/utils/scheduler.ts) | Next.js, TypeScript |
| **ARIA** | Enterprise network in Cisco Packet Tracer: VLANs per department, OSPF core, ACLs, and failure tests. | Packet Tracer, OSPF |
| **ISO/IEC Evaluator** | A scored review across the eight ISO/IEC 25010 quality characteristics, with evidence per finding. | QA, documentation |
| **[NextQue](https://github.com/Meseten/NextQue3.0)** | Queue management for government offices that keeps issuing tickets with the network down. | Java, SQLite |

<sub>Local RAG and Gallry are private. Ask and I will walk you through them.</sub>

</details>

---

## How I build with AI

| Risk | What I do about it | Where |
| --- | --- | --- |
| **Key leaks** | Keys stay on the server. The browser calls my route, never the provider. | [`api/assistant`](https://github.com/Meseten/COSC105_ABBDMQ/blob/main/src/app/api/assistant/route.ts) |
| **Wasted spend** | A deterministic gate runs first, so a bad request costs nothing. | [`ai-input.ts`](https://github.com/Meseten/COSC105_ABBDMQ/blob/main/src/lib/ai-input.ts) |
| **Retired models** | A fallback chain tries lite lanes first, then skips a model the provider retires. | [`gemini.ts`](https://github.com/Meseten/COSC105_ABBDMQ/blob/main/src/lib/gemini.ts) |
| **Unparseable output** | A response schema, then a validator. A code fence is cleaned, a wrong shape is rejected. | [`types.ts`](https://github.com/Meseten/COSC105_ABBDMQ/blob/main/src/lib/types.ts) |
| **Runaway usage** | Cooldown and daily caps are claimed only after validation. | [`ai-quota.spec.ts`](https://github.com/Meseten/COSC105_ABBDMQ/blob/main/tests/e2e/ai-quota.spec.ts) |
| **Sensitive data** | Local models when documents cannot leave: Ollama for ordinances, TensorFlow Lite on the phone. | private, ask me |
| **Money in motion** | A signed webhook and a second server-side check before a bill is marked paid. | [`stripeWebhook.js`](https://github.com/Meseten/AGWA-Water-Services-Inc.-DPR/blob/main/api/stripeWebhook.js) |

---

## Track record

| When | Role | Where |
| --- | --- | --- |
| Jul 2026 | Intern — MTOP records and franchise intake | Tricycle Franchise Regulatory Unit, Municipality of Naic |
| Nov 2025 – now | Amplifier, volunteer | [BetterGov.ph](https://bettergov.ph) — open-source civic tech |
| Nov – Dec 2025 | Support Staff Intern (GIP) | Department of Labor and Employment |
| Mar 2023 | IT Team Lead | CREOTEC Philippines |
| 2022 – now | Advocate | #MentalHealthPH · PAHRA · Pinas Forward |

**Education** — BS Computer Science, Cavite State University – Naic, expected 2027.
**Certification** — 2D Animation NC I, TESDA.

---

## Stack

<div align="center">

**Product**<br/>
<img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,nodejs,express,prisma,html,css" alt="product stack" />

**AI & data**<br/>
<img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,sklearn,numpy,postgres,sqlite,supabase,firebase" alt="ai and data stack" />

**Systems & platforms**<br/>
<img src="https://skillicons.dev/icons?i=rust,tauri,java,kotlin,androidstudio,docker,linux,bash,git,github" alt="systems stack" />

**Tools**<br/>
<img src="https://skillicons.dev/icons?i=vscode,vercel,godot,figma,postman" alt="tools" />

</div>

---

## GitHub

<div align="center">
  <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Meseten&theme=github_dark" alt="Profile summary" />
</div>

<div align="center">
  <img height="165" src="https://streak-stats.demolab.com?user=Meseten&hide_border=true&background=0B1220&ring=38BDF8&fire=22D3EE&currStreakLabel=38BDF8&sideLabels=C9D1D9&dates=64748B&currStreakNum=F8FAFC&sideNums=F8FAFC" alt="Commit streak" />
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Meseten&theme=github_dark" alt="Languages by repo" />
</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Meseten/Meseten/output/github-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/Meseten/Meseten/output/github-snake.svg" alt="Contribution snake" width="100%" />
</picture>

---

<details>
<summary><b>Sources</b> — where every claim above comes from</summary>

<br/>

- **Portfolio, roles, education, certification** — [`ben-dev/src/data/resume.ts`](https://github.com/Meseten/ben-dev/blob/main/src/data/resume.ts), the single source of truth behind [ben4dev.vercel.app](https://ben4dev.vercel.app)
- **krna** — [PyPI package page](https://pypi.org/project/krna/), [benchmarks](https://github.com/Meseten/KRNA/blob/main/krna/benchmarks.py), [changelog](https://github.com/Meseten/KRNA/blob/main/CHANGELOG.md)
- **coci** — [live app](https://cocicoci.vercel.app), [repo](https://github.com/Meseten/COSC105_ABBDMQ), [SQL migrations](https://github.com/Meseten/COSC105_ABBDMQ/tree/main/supabase/migrations), [e2e suite](https://github.com/Meseten/COSC105_ABBDMQ/tree/main/tests/e2e)
- **PASADA** — [repo](https://github.com/Meseten/PASADA), [docs folder](https://github.com/Meseten/PASADA/tree/main/docs)
- **AGWA** — [repo](https://github.com/Meseten/AGWA-Water-Services-Inc.-DPR), [live site](https://agwa-wsinc.vercel.app)
- **Volunteer work** — [BetterGov.ph](https://bettergov.ph), [LinkedIn](https://www.linkedin.com/in/ben-james-duag/)

</details>

---

<div align="center">

**Need an AI feature that holds up in production, or a developer who ships the whole thing?**<br/>
[ben4dev.vercel.app](https://ben4dev.vercel.app) · [benjamesduag.edu@gmail.com](mailto:benjamesduag.edu@gmail.com) · [LinkedIn](https://www.linkedin.com/in/ben-james-duag/)

</div>
