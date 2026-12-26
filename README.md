<!-- The visuals are SVGs in assets/: outlined type, animations play once. -->

<a href="https://irfanmohammed.vercel.app"><img src="assets/hero.svg" width="100%" alt="Irfan Mohammed Ahmed — AI Engineer, Hyderabad, India"></a>

<h3 align="center">I build AI agents that ship.</h3>

<p align="center">Agentic pipelines, voice agents, and automations — running in production, not in notebooks.</p>

<p align="center">
  <a href="https://irfanmohammed.vercel.app"><img src="assets/btn-portfolio.svg" height="40" alt="Portfolio"></a>
  <a href="https://irfanmohammed.vercel.app/resume/Irfan_Mohammed_Ahmed_Resume.pdf"><img src="assets/btn-resume.svg" height="40" alt="Résumé"></a>
  <a href="https://www.linkedin.com/in/irfan-mohammed-ahmed-826306201/"><img src="assets/btn-linkedin.svg" height="40" alt="LinkedIn"></a>
  <a href="mailto:irfanm.ahmed04@gmail.com"><img src="assets/btn-email.svg" height="40" alt="Email"></a>
</p>

<p align="center"><sub>AI Engineer &nbsp;·&nbsp; Agentic AI Developer &nbsp;·&nbsp; n8n Automations Builder &nbsp;·&nbsp; AI Voice Agents Builder &nbsp;·&nbsp; Python Developer &nbsp;·&nbsp; Robotics Enthusiast</sub></p>

<br>

<img src="assets/title-about.svg" width="100%" alt="01 — the human in the loop · About">

I'm an AI engineer who builds systems that work in the real world — not just in notebooks. My focus is the space where generative AI meets automation: multi-agent systems that reason, retrieve, and act on their own. I've shipped voice agents that make real phone calls — booking appointments, running feedback surveys — with no human in the loop, and agentic pipelines that turned multi-hour manual processes into minutes. I work across the full stack of AI development, from prompt engineering and model integration to FastAPI backends. Off the keyboard, I build robotic arms and racing simulators — hardware fused with intelligent control.

| Focus | Currently | Degree | Based in |
| :-- | :-- | :-- | :-- |
| Agentic AI & Automation | FDE Intern @ Altaric Consulting | B.Tech AI — VJIT '26 | Hyderabad, India |

> *The best engineers don't just write code — they engineer outcomes.*

<br>

<img src="assets/title-experience.svg" width="100%" alt="02 — where the work happens · Experience">

### Forward Deployed Engineer Intern

**Altaric Consulting, Hyderabad** &nbsp;·&nbsp; <sub>AUGUST 2026 — PRESENT</sub>

- Part of the founding team building a social discovery app that helps people relocating to new cities or countries make friends, discover like-minded people, and find companions for local activities
- Contributing to product development and technical implementation, building features that help users discover people nearby, connect over shared interests, and turn online interactions into real-world friendships

`Product Planning` `Development` `Debugging` `Testing` `Deployment` `Team Coordination`

### AI & Automations Intern

**Tericsoft Technology Solutions, Hyderabad** &nbsp;·&nbsp; <sub>FEB 2026 — JULY 2026</sub>

- Built an AI assistant for the CTO that connects engineering data from GitHub, Jira, Keka HR, WhatsApp, and 35 BigQuery tables, making project and team insights accessible through natural-language queries
- Redesigned the assistant's retrieval system, cutting response times from 15–20 seconds to 2–3 seconds while reducing AI inference costs
- Independently built an end-to-end n8n SEO automation workflow that researches competitor pages, identifies and evaluates keywords, generates an editable blog checklist for human review, and produces blog content after approval
- Integrated multiple LLMs, voice AI platforms, APIs, and business tools to automate workflows across internal operations and client-facing projects

`LLMs` `RAG` `Voice AI` `n8n Agentic Workflows`

<br>

<img src="assets/title-projects.svg" width="100%" alt="My Projects">

<a href="https://github.com/irfanahmed040/n8n-Blog-Writing-Workflow"><img src="assets/project-01.svg" width="100%" alt="01 · Autonomous SEO Blog Pipeline — Research → strategy → publish, on autopilot"></a>

**Impact —** Actively used at Tericsoft to research, write, and publish blogs live on tericsoft.com — a multi-hour manual process cut to minutes.

`n8n` `GPT-4.1` `GPT-4.1 mini` `LLaMA 3.1 8B` `Groq` `DataForSEO` `Google Sheets` `GitHub Gists` `Notion` `JavaScript`

[GitHub ↗](https://github.com/irfanahmed040/n8n-Blog-Writing-Workflow) &nbsp;·&nbsp; [Notion Docs ↗](https://fanatical-fog-322.notion.site/SEO-Automation-2f611c48ddd7807393a1d2d872b47264?pvs=74) &nbsp;·&nbsp; [Watch Video ↗](https://drive.google.com/file/d/1M7CDPYNlVqN9M83QZpv5wfRECyHTdta_/preview)

<details>
<summary><b>Full spec</b></summary>

**Problem —** Publishing one SEO blog post meant hours of SERP research, competitor analysis, planning, and writing — per post.

**Built —** An autonomous n8n workflow that scrapes live top-ranking pages via DataForSEO, then chains three models — LLaMA 3.1 8B for extraction, GPT-4.1 mini for filtering, GPT-4.1 for strategy and final writing — with human review kept at exactly two checkpoints: the content plan and the final draft.

- Live SERP + competitor scraping before a single word is written
- Multi-model chain matched to task: extraction, filtering, strategy, writing
- Human-in-the-loop only at the two decisions that matter
- Published output live on tericsoft.com

</details>

<br>

<a href="https://irfanmohammed.vercel.app/#work"><img src="assets/project-02.svg" width="100%" alt="02 · Engineering Team Analytics Platform — Ask your org anything, in plain English"></a>

**Impact —** An 11-chart productivity dashboard plus a freeform NL→SQL chat — managers get instant, accurate team insights instead of hours of manual reporting.

`Python` `Streamlit` `LightRAG` `Llama 4 Scout` `Gemini 2.5 Flash` `Mistral Large` `Groq` `Google BigQuery` `SentenceTransformers` `Plotly` `asyncio`

<sub>SOURCE CONFIDENTIAL</sub>

<details>
<summary><b>Full spec</b></summary>

**Problem —** Engineering managers at Tericsoft stitched together reports by hand across GitHub, Jira, and Keka HR — hours of cross-platform digging for every question.

**Built —** A four-model agentic pipeline over 35 live BigQuery tables: LightRAG retrieves schema, Gemini 2.5 Flash writes SQL, BigQuery executes, Mistral Large visualises — one conversational turn. SQL is dry-run validated and auto-repaired by Gemini up to five times on failure. A custom LoopAgnosticLock solved an asyncio conflict where LightRAG's module-level locks bound to the wrong Streamlit event loop.

- 4-model pipeline: LightRAG → Gemini 2.5 Flash → BigQuery → Mistral Large
- Self-healing SQL: dry-run validated, auto-repaired up to 5×
- 11-chart dashboard: productivity scores, code churn, risk register
- Custom LoopAgnosticLock for cross-page asyncio safety in Streamlit

</details>

<br>

<a href="https://drive.google.com/file/d/1QDX9KHOsEtiCych9ODAjbhwHGFU9NuCn/preview"><img src="assets/project-03.svg" width="100%" alt="03 · Doctor Appointment Voice Agent — The clinic&#x27;s front desk, minus the front desk"></a>

**Impact —** 24/7 appointment booking with zero humans on the clinic side and zero operational cost per booking.

`ElevenLabs` `Make.com` `Cal.com` `Webhooks` `HTML/CSS/JS`

[Watch Demo ↗](https://drive.google.com/file/d/1QDX9KHOsEtiCych9ODAjbhwHGFU9NuCn/preview)

<details>
<summary><b>Full spec</b></summary>

**Problem —** Appointment booking needs a human on the phone during clinic hours — and stops the moment they go home.

**Built —** An ElevenLabs conversational agent wired to Cal.com through Make.com webhooks. A check_availability tool returns the nearest open slot in real time; the agent collects name, email, and phone, reads everything back for verbal confirmation, then a book_appointment tool creates the booking. Shipped with a custom branded patient-facing clinic frontend.

- Real-time slot lookup: webhook → Make.com → Cal.com → agent
- Verbal read-back confirmation before anything is booked
- End-to-end booking created directly in Cal.com
- Custom branded clinic frontend for patients

</details>

<br>

<a href="https://drive.google.com/file/d/1tHY-4s50FaOYREoo2Sm4IulfliPRvfKb/preview"><img src="assets/project-04.svg" width="100%" alt="04 · Dealership Outbound Call Agent — Every customer called. No staff involved."></a>

**Impact —** 100% follow-up coverage with zero human effort after the sale — every call's transcript, AI summary, duration, and recording URL logged back to Sheets automatically.

`ElevenLabs` `Make.com` `Google Sheets` `Twilio` `Gemini 2.5 Flash` `Webhooks`

[Listen to Call ↗](https://drive.google.com/file/d/1tHY-4s50FaOYREoo2Sm4IulfliPRvfKb/preview)

<details>
<summary><b>Full spec</b></summary>

**Problem —** Post-purchase follow-up calls at a car dealership were manual — so they happened inconsistently or not at all.

**Built —** A pipeline where adding a customer row to Google Sheets instantly triggers a personalised outbound call via ElevenLabs and Twilio — the agent greets the customer by name, references their exact car and purchase date, and runs a structured 3-question satisfaction survey conversationally.

- Sheets row → instant personalised call, no trigger button
- Personalised per customer: name, car model, purchase date
- 3-question voice survey: score (1–10), process feedback, suggestions
- Full auto-logging: transcript, summary, duration, recording URL

</details>

<br>

<a href="https://irfanmohammed.vercel.app/#work"><img src="assets/project-05.svg" width="100%" alt="05 · Thyroid Cancer Detection — Bilinear CNN — Published research · ICICC-2025, Springer"></a>

**Impact —** Peer-reviewed and published in the Proceedings of ICICC-2025 by Springer LNNS (ISSN 2367-3389).

`Python` `TensorFlow` `VGG16` `OpenCV` `NumPy` `XML Parsing`

<details>
<summary><b>Full spec</b></summary>

**Problem —** TIRADS grading of thyroid nodules in ultrasound depends on fine-grained texture differences that are hard to classify reliably.

**Built —** A bilinear CNN with a dual VGG16 backbone that captures the fine-grained texture features critical for nodule classification, aligned with the clinically established TIRADS scoring system. XML-based ROI extraction and dataset augmentation improved generalisation on limited medical data.

- Dual VGG16 bilinear architecture for fine-grained texture
- Output aligned with clinical TIRADS diagnostic standards
- XML-based ROI extraction + augmentation for small medical datasets
- Published in Springer LNNS — internationally peer-reviewed

</details>

<br>

<a href="https://irfanmohammed.vercel.app/#work"><img src="assets/project-06.svg" width="100%" alt="06 · Colour-Sorting Robotic Arm — Detect, classify, pick, place — hands off"></a>

**Impact —** A fully autonomous sorting loop — detects, classifies, picks, and places with no manual input once calibrated.

`Arduino Uno` `C++` `TCS3200` `Servo Motors` `Electromagnet`

<details>
<summary><b>Full spec</b></summary>

**Problem —** Sorting objects by colour is a repetitive manual task that's trivially automatable — with the right sensing and actuation loop.

**Built —** An Arduino Uno system: a TCS3200 colour sensor handles real-time RGB detection and classification, servo motors drive precise multi-axis arm positioning, and an electromagnet grips and releases objects without contact.

- TCS3200 real-time RGB detection and classification
- Servo-driven multi-axis positioning
- Electromagnet for contactless grip and release
- Zero-touch operation after calibration

</details>

<br>

<a href="https://irfanmohammed.vercel.app/#work"><img src="assets/project-07.svg" width="100%" alt="07 · Racing Simulator Rig — Sim-racing hardware at a fraction of retail"></a>

**Impact —** A realistic sim-racing experience at a fraction of commercial cost — plug-and-play with any console or PC.

`Electronics` `Potentiometers` `Gaming Controller PCB` `Custom Fabrication`

<details>
<summary><b>Full spec</b></summary>

**Problem —** Commercial sim-racing rigs cost more than most people will pay to find out if they love the hobby.

**Built —** A custom peripheral on a repurposed gaming-controller motherboard: a handcrafted steering wheel with paddle shifters and control buttons, plus potentiometer-based pedals delivering analogue throttle, brake, and clutch. Chassis, wiring, and calibration all fabricated from scratch.

- Handcrafted wheel with paddle shifters and control buttons
- Potentiometer pedals: analogue throttle, brake, clutch
- Repurposed controller PCB — plug-and-play everywhere
- Fabricated end to end: chassis, wiring, calibration

</details>

<br>

<img src="assets/title-skills.svg" width="100%" alt="04 — the toolchain · Skill Graph">

<img src="assets/skills.svg" width="100%" alt="Skill graph: IMA at the centre, linked to 6 clusters of tools">

<details>
<summary><b>Skill list</b></summary>

**LLM & Generative AI** — LangChain · OpenAI API · Gemini · Anthropic · RAG · LightRAG · FAISS · SentenceTransformers · HuggingFace · Ollama · Prompt Engineering

**Agentic AI & Automation** — n8n · Make.com · Agentic Workflows · Claude Code · ElevenLabs Voice AI · Twilio

**Languages & Frameworks** — Python · Java · C · FastAPI · Streamlit · JavaScript

**Data & Analytics** — MySQL · Google BigQuery · Power BI · Pandas · NumPy

**Hardware & Robotics** — Arduino · Sensors & Servos · Custom Fabrication

**Tooling & Deploy** — GitHub · Docker · Vercel

</details>

<br>

<p align="center"><a href="mailto:irfanm.ahmed04@gmail.com"><b>irfanm.ahmed04@gmail.com</b></a></p>

<p align="center">
  <a href="mailto:irfanm.ahmed04@gmail.com"><img src="assets/btn-email.svg" height="40" alt="Email"></a>
  <a href="https://www.linkedin.com/in/irfan-mohammed-ahmed-826306201/"><img src="assets/btn-linkedin.svg" height="40" alt="LinkedIn"></a>
  <a href="https://irfanmohammed.vercel.app/resume/Irfan_Mohammed_Ahmed_Resume.pdf"><img src="assets/btn-resume.svg" height="40" alt="Résumé"></a>
  <a href="https://irfanmohammed.vercel.app"><img src="assets/btn-portfolio.svg" height="40" alt="Portfolio"></a>
</p>

<p align="center"><sub>Designed &amp; built by Irfan Mohammed Ahmed · © 2026 · Hyderabad, India</sub></p>
