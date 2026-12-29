<div align="center">

<img src="assets/hero.svg" width="100%" alt="Namaste. Mohammad Munawwar Malook, Applied AI Engineer from Delhi" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Say_namaste-ffae1f?style=for-the-badge&labelColor=150c2e)](https://www.linkedin.com/in/md-munawwar-malook-6a310a434/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-e5387a?style=for-the-badge&labelColor=150c2e)](https://munawwar-malook.vercel.app)
[![Résumé](https://img.shields.io/badge/R%C3%A9sum%C3%A9-Read-12a5a0?style=for-the-badge&labelColor=150c2e)](https://drive.google.com/file/d/1rQyxmXvSFy-8TIwRkot5Zx3l-izmFVR8/view)

</div>

## In 20 seconds

| Quick facts | |
|---|---|
| **Role** | Applied AI / Generative AI Engineer |
| **Now** | Building **Pulse**, an AI-powered delivery platform, at **UNCIA** |
| **Before** | AI Engineer at **Jan Elaaj** · AI Engineer Intern at **Qapp.ai** |
| **Strengths** | Agentic AI · Multi-agent systems · RAG · Document AI · LLM evaluation · FastAPI |
| **Education** | B.S. Data Science and Applications, **IIT Madras** · CGPA 8.5/10 |
| **Research** | CRC Press chapter · IEEE paper with **Best Paper Award** |
| **Looking for** | Full-time AI engineering roles · Delhi, remote or hybrid |

<img src="assets/toran.svg" width="100%" alt="" />

## Experience

### UNCIA · building **Pulse**, an AI-powered delivery platform
Pulse is an internal, role-based platform that moves work between the teams that sell, implement and run projects, and uses AI to take over the manual reading and re-typing.

- **Contract intelligence:** AI reads deal documents and extracts key values, each with its source, for a person to confirm
- **Workflow automation:** structured handovers, notifications and background processing in place of manual follow-ups
- **Built to grow:** modular architecture where each new automation plugs in as its own module
- **Stack:** `Python` `FastAPI` `PostgreSQL` `SQLAlchemy` `React` `TypeScript` `Claude API`

### Jan Elaaj · AI Engineer · Dec 2024 – Jul 2025
- Built and deployed a **clinical NLP system** combining fine-tuned **BioClinicalBERT** with an LLM reasoning layer, with **>91% symptom identification accuracy**
- Designed **multi-turn clinical dialogue** and decision support from free-form patient input
- Built a **Pinecone RAG pipeline** for patient memory across sessions, and owned serving with **FastAPI** and **Docker**

### Qapp.ai · AI Engineer Intern · Jun – Sep 2024
- Shipped a **low-code, drag-and-drop LLM orchestration framework**, cutting custom agent development time by **90%**
- Built low-latency APIs for **transcription, computer vision and AI interview agents**
- Deployed open-source models (**LLaMA 3.1, Mistral**) behind self-serve interfaces

## Projects

| Project | What it does | Built with |
|---|---|---|
| **[Claimline](https://github.com/Rana-Tigrina/AI-healthcare-claims-auditor)** | Five AI agents check a medical claim against the payer agreement before it is sent, and cite the clauses | Multi-agent, local LLM |
| **[Multimodal Q&A](https://github.com/Rana-Tigrina/Multimodal-QnA-Rag)** · [live](https://multimodal-qn-a-rag.vercel.app) | Cited answers from PDFs, scans, tables and web pages | RAG, Docling OCR, hybrid search |
| **[Daktari](https://github.com/Rana-Tigrina/daktari)** · [live](https://daktari-psi.vercel.app) | Clinic notes to ICD-11 codes. Without AI, the right code is in the top 3 for 72% of 125 held-out synthetic notes | Semantic search, embeddings |
| **[Therapy Notes](https://github.com/Rana-Tigrina/AI-Therpy-Notes-Maker)** · [live](https://ai-therpy-notes-maker.vercel.app) | Recording to editable SOAP / DAP notes | Whisper, local LLMs |
| **[UrjaLens](https://github.com/Rana-Tigrina/UrjaLens-AI-Electricity-Bill-Auditor-for-Indian-MSMEs)** | Audits electricity bills for Indian small businesses against the official tariff | Document AI, FastAPI |
| **[Ling 3.0 Tiny Local](https://github.com/Rana-Tigrina/Ling-3.0-tiny-local)** | Runs and benchmarks a small model on consumer hardware | llama.cpp, ChromaDB |
| **[Super Sheru](https://github.com/Rana-Tigrina/Super-Sheru)** · [play](https://super-sheru.vercel.app) | Just for fun: a retro platformer across India with music made live in the browser | JavaScript, Web Audio |

<details>
<summary><b>How Claimline's five agents work</b></summary>

```mermaid
flowchart LR
    A([📑 Payer agreement]) --> R[Contract reader] --> C[Rule compiler]
    B([🧾 Unsent claim]) --> E[Claim examiner]
    C --> E --> P[Pricing reviewer] --> Q[Correction planner] --> H{{👤 Human biller}}
    H -- corrects and reruns --> E
    style H fill:#ffae1f,color:#150c2e,stroke:#e5387a
```

</details>

## Public-service apps

A rejected form or a confusing notice can cost a family money that is rightfully theirs. These are small, Hindi-friendly apps for exactly that.

| App | For whom | Try it |
|---|---|---|
| **[कारीगर हक़ · Karigar Haq](https://github.com/Rana-Tigrina/karigar-haq)** | Construction workers with a stuck or refused welfare claim | [live](https://karigar-haq.vercel.app) |
| **[PF मिलान · PF Milaan](https://github.com/Rana-Tigrina/pf-milaan)** | Workers withdrawing provident fund money after leaving a job | [live](https://pf-milaan.vercel.app) |
| **[लाडली बिटिया · Ladli Bitya](https://github.com/Rana-Tigrina/ladli-bitya)** | Young women who may have scheme money waiting | [live](https://ladli-bitya.vercel.app) |
| **[फिर से · Phir Se](https://github.com/Rana-Tigrina/phir-se)** | People refused an income or caste certificate | [live](https://phir-se-iota.vercel.app) |
| **[RTI Drafter](https://github.com/Rana-Tigrina/RTI-RAG)** | Citizens filing a Right to Information application | code |

## Skills

| Quick facts | |
|---|---|
| **Generative AI** | LLMs, AI agents, LangGraph, LangChain, Model Context Protocol (MCP), prompt engineering, Claude, Gemini, LLaMA, Mistral |
| **Retrieval and evaluation** | RAG, vector databases (ChromaDB, Pinecone, Qdrant), BM25, embeddings, RAGAS, LangSmith |
| **ML and NLP** | PyTorch, Hugging Face Transformers, BioClinicalBERT, Whisper, OCR, local LLM inference |
| **Engineering and MLOps** | Python, TypeScript, FastAPI, Next.js, React, PostgreSQL, Docker, CI/CD with GitHub Actions, AWS, GCP |

## Research and education

- 🏆 **Best Paper Award, IC-SIT 2026:** [The Impact of AI Educational Tools on Cognitive Processes: A Systematic Review](https://doi.org/10.1109/IC-SIT69723.2026.11735829) (IEEE)
- [Beyond Words: Multimodal Approach to Teletherapy Using Eye Gaze and Facial Expressions](https://doi.org/10.1201/9781003731689-3) (CRC Press, 2025)
- 🎓 **IIT Madras**, B.S. in Data Science and Applications, Dec 2025

**Why the handle?** *Rana tigrina* is the Indian bullfrog. A language model is a bit like a कुएँ का मेंढक, a frog in a well: it knows only what fell in. So I build ones that say where their answers came from. [The full folk tale →](https://github.com/Rana-Tigrina/Rana-Tigrina-Portfolio)

<div align="center">

<img src="assets/truck.svg" width="100%" alt="Painted truck tailboard: Cite OK Please. Thank you, see you again." />

### [**Connect with me on LinkedIn →**](https://www.linkedin.com/in/md-munawwar-malook-6a310a434/)

</div>
