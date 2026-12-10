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

---

## Signature work

<table>
<tr>
<td width="50%" valign="top">

**coci — AI meal planner**
`Next.js · Gemini · Supabase`

Pantry in, a week of cookable meals out, priced against real palengke rates. Three-model fallback chain, JSON schema output, server-only key, and a deterministic gate that rejects mash and prompt injection *before* a single token is spent.

10 SQL migrations · 20 Playwright specs · PWA with push.

[repo](https://github.com/Meseten/COSC105_ABBDMQ)

</td>
<td width="50%" valign="top">

**krna — published optimizer**
`Python · NumPy · scikit-learn`

A gradient-free swarm algorithm on PyPI. Lévy-flight exploration, finite-difference exploitation, and a scikit-learn tuner. Benchmarks with Wilcoxon tests, ablation switches, and a multi-objective variant.

`pip install krna` · [source](https://github.com/Meseten/KRNA) · [package](https://pypi.org/project/krna/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**PASADA — franchise registry**
`Tauri 2 · Rust · FastAPI · SQLite`

A desktop app for a municipal office with no reliable internet. Rust shell, Python sidecar, SQLite, certificates printed to PDF, and LAN sync over UDP broadcast so several clerks share one dataset without a server.

[repo](https://github.com/Meseten/PASADA)

</td>
<td width="50%" valign="top">

**AGWA Water Services**
`React · Firebase · Stripe · Groq`

The daily platform of a real water district: readings, billing, online payments, tickets, and an assistant that answers routine questions. Demand forecasting with random forest and multivariate regression.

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
| **OS Scheduler Ultima** | 11 CPU scheduling algorithms racing on one workload, with Gantt charts, per-process metrics and a decision log. | Next.js, TypeScript |
| **ARIA** | Enterprise network in Cisco Packet Tracer: VLANs per department, OSPF core, ACLs, and failure tests. | Packet Tracer, OSPF |
| **ISO/IEC Evaluator** | A scored review process across the eight ISO/IEC 25010 quality characteristics, with evidence per finding. | QA, documentation |
| **NextQue** | Queue management for government offices that keeps issuing tickets with the network down. | Java, SQLite |

</details>

---

## How I build with AI

| Risk | What I do about it |
| --- | --- |
| **Key leaks** | Keys stay on the server. The browser calls my route, never the provider. Uploads and URL fetching stay out of the model path. |
| **Wasted spend** | A deterministic gate runs first: mash, non-food text, injection and off-topic requests are refused before a quota slot or a model call. |
| **Model retirements** | A fallback chain tries lite lanes first, then the heavy lane, and skips a model the moment the provider reports it retired. |
| **Unparseable output** | Structured output with a response schema, then a validator. A code fence is cleaned, a wrong shape is rejected. |
| **Runaway usage** | Per-user cooldown and daily caps claimed only after validation, so a bad request costs nothing. |
| **Sensitive data** | Local models when the documents cannot leave: Ollama for ordinances, TensorFlow Lite on the phone for photos. |
| **Trust** | Failure paths are tested, not assumed. Playwright specs cover quota, auth, injection and the server boundary. |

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

<sub>Every card reads public GitHub data and refreshes on its own.</sub>

---

<div align="center">

**Need an AI feature that holds up in production, or a developer who ships the whole thing?**<br/>
[ben4dev.vercel.app](https://ben4dev.vercel.app) · [benjamesduag.edu@gmail.com](mailto:benjamesduag.edu@gmail.com) · [LinkedIn](https://www.linkedin.com/in/ben-james-duag/)

</div>
