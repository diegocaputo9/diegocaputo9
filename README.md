<div align="center">

# Diego Caputo

**Industrial & Systems Engineer · Lean systems, taught on the floor and built with AI**

PhD Student, Industrial & Systems Engineering @ Auburn University · Open to AI Engineering, Research, AI Product, Consulting and Lean Specialist roles

[![Website](https://img.shields.io/badge/diegocaputo.com-18181B?style=flat-square&logo=googlechrome&logoColor=white)](https://diegocaputo.com)
[![Let's talk](https://img.shields.io/badge/Let's_talk-3B5BDB?style=flat-square&logo=maildotru&logoColor=white)](https://diegocaputo.com/contact/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/diegorcaputo/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hello@diegocaputo.com)
[![ORCID](https://img.shields.io/badge/ORCID-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0009-5492-0076)

</div>

---

I start with the process, not the tool. I find where the work slows down on a real line or in a real classroom, then build the software that fixes it: production control, computer vision inspection, training platforms and AI agents, measured by what they change on the floor. I teach in Auburn's Lean Systems course and I'm the lead developer of the Tiger Motors Lean Education Center (NSF DUE-2417082).

## Featured Work

### [Ask about Diego: a retrieval-augmented AI agent](https://diegocaputo.com/ai/ai-agent/)
The assistant on my site, built end to end on free tiers. BM25 retrieval over 61 knowledge chunks rebuilt on every deploy, a plan-act-answer loop with tool calling (site search, live ORCID, email drafts) on an open Gemma 4 model, streamed over server-sent events from a Cloudflare Worker. A D1 log of unanswered questions and a weekly review email fill its gaps: **47 so far**. [Code](https://github.com/diegocaputo9/diegocaputo.com/tree/main/chatbot)

`Cloudflare Workers` `Workers AI` `D1` `RAG` `Tool calling` `Resend`

### [Digital Heijunka & Kanban production control](https://diegocaputo.com/ai/digital-kanban/)
Leveled releases, pull signals between stations and live OEE for the mixed-model Tiger Motors line, with a paper-kanban fallback for when the system goes down. The scheduling and stock rules live in the database and are tested in SQL: **all 47 possible demand mixes verified**. [Code](https://github.com/diegocaputo9/tiger-motors-kanban)

`PostgreSQL` `Supabase` `PL/pgSQL` `JavaScript`

### [Vision AOI for manual assembly](https://diegocaputo.com/ai/vision-aoi/)
Automated optical inspection with an iPhone and OpenCV: teach each build step with one golden photo, then check every piece for presence, position, orientation and color, and explain what went wrong instead of just saying fail. **29/29 defects caught, 0 false alarms** in simulated tests. *(Repo being published.)*

`Python` `OpenCV` `Flask` `Swift` `SQLite`

## Projects

| Project | Description | Stack |
|:--|:--|:--|
| [**Tiger Motors Lean Education Center**](https://tigermotorslean.com) · [code](https://github.com/diegocaputo9/tiger-motors-lean-center) | Free platform that brings Auburn's 4,000 sq ft manufacturing lab to any browser: 360° lab tours, five Lean House modules, quizzes with feedback and certificates, in four languages. Used by teams from Honda, GE Aerospace and Brose | JavaScript · Supabase · Python · PWA |
| [**ChapterCore**](https://diegocaputo.com/ai/chaptercore/) | Operations platform for student organizations, designed with systems engineering (stakeholders, OV-1, use cases, V-model). **1st place, INCOSE Systems Showdown 2026** | MBSE · HTML/JS prototype |
| [**Sawmill Plant Diagnostic**](https://diegocaputo9.github.io/sawmill-plant-diagnostic/) · [code](https://github.com/diegocaputo9/sawmill-plant-diagnostic) | Offline field tool for Lean and CI plant visits: checklists, process map, interviews and a photo log combined into evidence-backed opportunities | JavaScript · Service Worker · PWA |
| [**diegocaputo.com**](https://diegocaputo.com) · [code](https://github.com/diegocaputo9/diegocaputo.com) | Personal site with project pages, research pages and the AI agent, statically exported and deployed with GitHub Actions | Next.js · TypeScript · Tailwind · Three.js |
| [**Hearing & Tinnitus Solutions**](https://github.com/diegocaputo9/hts-audiology) | Clinical website for an audiology practice, with automated accessibility tests | Next.js · TypeScript · Playwright · axe |
| [**Dermatology clinic site**](https://diegocaputo9.github.io/DermaWebsite/) · [code](https://github.com/diegocaputo9/DermaWebsite) | Bilingual (Spanish/English) site for a clinic in Santo Domingo | HTML · CSS · JavaScript |
| [**3D capture to digital twin**](https://diegocaputo.com/outside/) | Side project: photos to camera poses (COLMAP), Gaussian splats trained in open-source LichtFeld Studio, rendered in Blender. Next: the Lego lab | COLMAP · LichtFeld Studio · Blender |

## Research

- **Building blocks for a CI-driven Operational Excellence program**: 22 systematic reviews vs. an industry roundtable · *The TQM Journal*, under review · [page](https://diegocaputo.com/research/opex-framework/)
- **Using Lean thinking to evaluate how Lean is taught**: PRISMA 2020 review of 104 studies · ASEE 2027 · [page](https://diegocaputo.com/research/lean-training-review/)
- **An immersive digital platform for Lean education**: each training waste mapped to a design decision · SMTA Pan Pacific 2027 · [page](https://diegocaputo.com/research/tiger-motors-platform/)

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Blender](https://img.shields.io/badge/Blender-E87D0D?style=flat-square&logo=blender&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)

**AI methods:** RAG (BM25 retrieval) · agents and tool calling · streaming LLM responses · computer vision inspection · Gaussian splatting

**Industrial engineering:** Lean manufacturing · Six Sigma / DMAIC · heijunka and kanban · OEE · value stream mapping · MBSE (INCOSE) · systematic reviews (PRISMA)
