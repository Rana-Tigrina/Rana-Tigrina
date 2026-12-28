<div align="center">

<img src="assets/hero.svg" width="100%" alt="Namaste. Mohammad Munawwar Malook, Applied AI Engineer from Delhi" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Say_namaste-ffae1f?style=for-the-badge&labelColor=150c2e)](https://www.linkedin.com/in/md-munawwar-malook-6a310a434/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-e5387a?style=for-the-badge&labelColor=150c2e)](https://munawwar-malook.vercel.app)
[![Résumé](https://img.shields.io/badge/R%C3%A9sum%C3%A9-Read-12a5a0?style=for-the-badge&labelColor=150c2e)](https://drive.google.com/file/d/1rQyxmXvSFy-8TIwRkot5Zx3l-izmFVR8/view)

</div>

## ⏱️ In a hurry? The 20-second version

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

## 🐸 Why my handle is a frog

<img src="assets/puppet.jpg" width="300" align="right" alt="Tigrina the bullfrog as a leather shadow puppet" />

***Rana tigrina*** is the Indian bullfrog. In my story, Tigrina lives at the bottom of a village well and answers every question dropped into it.

In Hindi, someone who takes their small world for the whole one is a **कुएँ का मेंढक**, a frog in a well. A language model is exactly that: it knows the name of every star and has never seen one. When it doesn't know, it can make something up, and say it sweetly.

My work is teaching the frog four habits:

| The habit | The engineering |
|---|---|
| Fetch before you speak | RAG, hybrid vector + BM25 search |
| If you're not sure, say so | Confidence gates, guardrails |
| Say where you learned it | Citations, grounding, RAGAS evaluation |
| Let a person read it first | Human-in-the-loop review |

<br clear="right" />

<img src="assets/toran.svg" width="100%" alt="" />

## 🪣 What I've pulled up from the well

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/ledger.jpg" width="100%" alt="A red bahi-khata ledger floating in the well" />
<h3>📕 बही-खाता · Claimline</h3>
Five AI agents check a medical claim against the payer agreement <b>before</b> it is sent, and cite the clauses.<br/>
<code>Multi-agent</code> <code>Local LLM</code> <code>Healthcare</code><br/>
<a href="https://github.com/Rana-Tigrina/AI-healthcare-claims-auditor"><b>Open the ledger →</b></a>
</td>
<td width="50%" valign="top">
<img src="assets/bag.jpg" width="100%" alt="A postman's canvas bag floating in the well" />
<h3>📮 डाकिये का झोला · Multimodal RAG</h3>
Cited answers from PDFs, scans, tables and web pages. Every letter carries a stamp saying where it came from.<br/>
<code>Docling OCR</code> <code>Hybrid search</code> <code>llama.cpp</code><br/>
<a href="https://github.com/Rana-Tigrina/Multimodal-QnA-Rag"><b>Open the bag →</b></a> · <a href="https://multimodal-qn-a-rag.vercel.app">live</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/stethoscope.jpg" width="100%" alt="A stethoscope in the well" />
<h3>🩺 आला · Clinical AI</h3>
<a href="https://github.com/Rana-Tigrina/daktari"><b>Daktari</b></a> (<a href="https://daktari-psi.vercel.app">live</a>): clinic notes to ICD-11 codes. Without AI, the right code is in the top 3 for 72% of 125 held-out synthetic notes.<br/>
<a href="https://github.com/Rana-Tigrina/AI-Therpy-Notes-Maker"><b>Therapy Notes</b></a> (<a href="https://ai-therpy-notes-maker.vercel.app">live</a>): recording to editable SOAP / DAP notes with Whisper and local LLMs.
</td>
<td width="50%" valign="top">
<img src="assets/scale.jpg" width="100%" alt="A grocer's brass scale in the well" />
<h3>⚖️ तराज़ू · UrjaLens</h3>
Weighs an Indian small business's electricity bill against the official tariff and drafts the follow-up.<br/>
<code>Document AI</code> <code>FastAPI</code> <code>Gemini (optional)</code><br/>
<a href="https://github.com/Rana-Tigrina/UrjaLens-AI-Electricity-Bill-Auditor-for-Indian-MSMEs"><b>Check the weights →</b></a>
</td>
</tr>
</table>

<details>
<summary><b>🔍 Look inside the ledger: how Claimline's five agents work</b></summary>

```mermaid
flowchart LR
    A([📑 Payer agreement]) --> R[Contract reader] --> C[Rule compiler]
    B([🧾 Unsent claim]) --> E[Claim examiner]
    C --> E --> P[Pricing reviewer] --> Q[Correction planner] --> H{{👤 Human biller}}
    H -- corrects and reruns --> E
    style H fill:#ffae1f,color:#150c2e,stroke:#e5387a
```

</details>

<img src="assets/toran.svg" width="100%" alt="" />

## 📜 काग़ज़ से हक़ तक · From paperwork to what you're owed

A rejected form or a confusing notice can cost a family money that is rightfully theirs. These are small, Hindi-friendly apps for exactly that.

| App | For whom | Try it |
|---|---|---|
| **[कारीगर हक़ · Karigar Haq](https://github.com/Rana-Tigrina/karigar-haq)** | Construction workers with a stuck or refused welfare claim | [live](https://karigar-haq.vercel.app) |
| **[PF मिलान · PF Milaan](https://github.com/Rana-Tigrina/pf-milaan)** | Workers withdrawing provident fund money after leaving a job | [live](https://pf-milaan.vercel.app) |
| **[लाडली बिटिया · Ladli Bitya](https://github.com/Rana-Tigrina/ladli-bitya)** | Young women who may have scheme money waiting | [live](https://ladli-bitya.vercel.app) |
| **[फिर से · Phir Se](https://github.com/Rana-Tigrina/phir-se)** | People refused an income or caste certificate | [live](https://phir-se-iota.vercel.app) |
| **[RTI Drafter](https://github.com/Rana-Tigrina/RTI-RAG)** | Citizens filing a Right to Information application | code |

## 💼 Where I've worked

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

## 🧰 Toolbox

| Quick facts | |
|---|---|
| **Generative AI** | LLMs, AI agents, LangGraph, LangChain, Model Context Protocol (MCP), prompt engineering, Claude, Gemini, LLaMA, Mistral |
| **Retrieval and evaluation** | RAG, vector databases (ChromaDB, Pinecone, Qdrant), BM25, embeddings, RAGAS, LangSmith |
| **ML and NLP** | PyTorch, Hugging Face Transformers, BioClinicalBERT, Whisper, OCR, local LLM inference |
| **Engineering and MLOps** | Python, TypeScript, FastAPI, Next.js, React, PostgreSQL, Docker, CI/CD with GitHub Actions, AWS, GCP |

## 📚 The drowned library

- 🏆 **Best Paper Award, IC-SIT 2026:** [The Impact of AI Educational Tools on Cognitive Processes: A Systematic Review](https://doi.org/10.1109/IC-SIT69723.2026.11735829) (IEEE)
- [Beyond Words: Multimodal Approach to Teletherapy Using Eye Gaze and Facial Expressions](https://doi.org/10.1201/9781003731689-3) (CRC Press, 2025)
- 🎓 **IIT Madras**, B.S. in Data Science and Applications, Dec 2025

## 🎮 When I'm not keeping the frog honest

**[Super Sheru](https://super-sheru.vercel.app)** is a retro platformer across India with raga and tabla music made live in the browser. **[Kuan, the well that answers](https://github.com/Rana-Tigrina/Rana-Tigrina-Portfolio)** is the full folk tale behind this page. Don't look into the water.

<div align="center">

<img src="assets/truck.svg" width="100%" alt="Hallucination waale, tera muh kaala. Cite OK Please. Thank you, see you again." />

### Drop a question in the well → [**LinkedIn**](https://www.linkedin.com/in/md-munawwar-malook-6a310a434/)

</div>
