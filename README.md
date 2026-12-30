<div align="center">
  <img src="./assets/hero.svg" alt="Muhammad Wadeed Khan — Software Engineer" width="100%" />

  <br />

  <a href="https://linkedin.com/in/wadeedkhan">
    <img src="https://img.shields.io/badge/LinkedIn-wadeedkhan-059669?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>&nbsp;
  <a href="https://huggingface.co/wadeedkhan1">
    <img src="https://img.shields.io/badge/Hugging_Face-Models-0d9488?style=for-the-badge&logo=huggingface&logoColor=white" alt="Hugging Face" />
  </a>&nbsp;
  <a href="mailto:wadeedkhan1@gmail.com">
    <img src="https://img.shields.io/badge/Email-wadeedkhan1%40gmail.com-111827?style=for-the-badge&logo=gmail&logoColor=34d399" alt="Email" />
  </a>
</div>

<br />

<img src="./assets/divider.svg" width="100%" alt="" />

### About

I'm a Software Engineer at **FortDice** and a Software Engineering student at **FAST-NUCES Karachi**.

At work, I handle the backend and infrastructure side of a Remote Monitoring & Management (RMM) product in **Go** — APIs, gateway, relay, `coturn`, Docker, and VPS deployments. Outside of work, I build MCP and RAG systems around open-source ERPs and fine-tune small open models to run locally.

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>⚙️ Backend &amp; Infrastructure</h4>
      <ul>
        <li><b>Go Services &amp; APIs</b> — Core RMM backend services, telemetry pipelines, and agent comms at FortDice</li>
        <li><b>Real-Time Networking</b> — Gateway, relay servers, and self-hosted <code>coturn</code> (STUN/TURN) setups</li>
        <li><b>Production VPS Ops</b> — Docker, Linux administration, monitoring, automated backups, and migrations</li>
        <li><b>Data Layer</b> — PostgreSQL, <code>pgvector</code>, SQLite, query tuning, and versioned migrations</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>🧠 AI Systems &amp; Local LLMs</h4>
      <ul>
        <li><b>MCP Middleware</b> — Canonical FastMCP tool servers with per-user RBAC, allowlists, and draft approvals</li>
        <li><b>Agent &amp; RAG Pipelines</b> — LangGraph, LangChain, citation-backed retrieval, and Odoo ORM automation</li>
        <li><b>QLoRA Fine-Tuning</b> — Dataset extraction + 4-bit Unsloth training on open-weight Qwen models</li>
        <li><b>Offline Inference &amp; Eval</b> — GGUF quantization, local Ollama deployment, and held-out benchmark suites</li>
      </ul>
    </td>
  </tr>
</table>

<img src="./assets/divider.svg" width="100%" alt="" />

### Tech Stack

**AI, Agents & Fine-Tuning**

<p>
  <img src="https://img.shields.io/badge/MCP_(FastMCP)-065f46?style=for-the-badge&logo=anthropic&logoColor=white" alt="FastMCP" />
  <img src="https://img.shields.io/badge/LangGraph-047857?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/LangChain-059669?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/Unsloth_/_QLoRA-0d9488?style=for-the-badge&logo=pytorch&logoColor=white" alt="Unsloth QLoRA" />
  <img src="https://img.shields.io/badge/Ollama_/_GGUF-0f766e?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/Hugging_Face-065f46?style=for-the-badge&logo=huggingface&logoColor=white" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/pgvector-047857?style=for-the-badge&logo=postgresql&logoColor=white" alt="pgvector" />
</p>

**Backend, Languages & Infrastructure**

<p>
  <img src="https://img.shields.io/badge/Go-111827?style=for-the-badge&logo=go&logoColor=00ADD8" alt="Go" />
  <img src="https://img.shields.io/badge/Python-111827?style=for-the-badge&logo=python&logoColor=3776AB" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-111827?style=for-the-badge&logo=fastapi&logoColor=009688" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-111827?style=for-the-badge&logo=postgresql&logoColor=4169E1" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/SQLite-111827?style=for-the-badge&logo=sqlite&logoColor=38bdf8" alt="SQLite" />
  <img src="https://img.shields.io/badge/Docker-111827?style=for-the-badge&logo=docker&logoColor=2496ED" alt="Docker" />
  <img src="https://img.shields.io/badge/Linux_VPS-111827?style=for-the-badge&logo=linux&logoColor=FCC624" alt="Linux" />
  <img src="https://img.shields.io/badge/coturn_(STUN/TURN)-111827?style=for-the-badge&logo=webrtc&logoColor=34d399" alt="coturn" />
  <img src="https://img.shields.io/badge/Odoo-111827?style=for-the-badge&logo=odoo&logoColor=A24689" alt="Odoo" />
  <img src="https://img.shields.io/badge/GitHub_Actions-111827?style=for-the-badge&logo=githubactions&logoColor=2088FF" alt="GitHub Actions" />
</p>

<img src="./assets/divider.svg" width="100%" alt="" />

### Selected Projects

| Project | What It Does | Stack | Links |
| :--- | :--- | :--- | :--- |
| **ERPedia** *(FYP, Lead)* | ERP-agnostic natural-language interface for Odoo 18, ERPNext v15, and Dolibarr 20. Runs every call through an MCP server using the user's own permissions, model allowlists, HMAC draft approvals, and a 153-task benchmark. | FastMCP · FastAPI · LangGraph · pgvector · Ollama | *FAST-NUCES FYP* |
| **Munshi** | Offline Roman-Urdu bookkeeping assistant for Pakistani kiryana shops (Qwen Local Hackathon 2026). Plain Python handles balance math; a fine-tuned 1.7B model extracts structured ledger fields. | Qwen3-1.7B · QLoRA · Unsloth · GGUF · Ollama · SQLite | [Repo](https://github.com/wadeedkhan1/munshi)&nbsp;·&nbsp;[Model](https://huggingface.co/wadeedkhan1/munshi-qwen3-1.7b-gguf) |
| **Odoo AI Coder** | Domain-adapted 7B coder model for Odoo 17. Built a Python parser extracting 1,050 verified instruction pairs from open-source Odoo modules (models, XML views, security CSVs, manifests). | Qwen2.5-Coder-7B · QLoRA · Unsloth · Ollama | [Repo](https://github.com/wadeedkhan1/unsloth-odoo-ai-coder)&nbsp;·&nbsp;[Model](https://huggingface.co/wadeedkhan1/odoo-qwen2.5-coder-7b) |

<img src="./assets/divider.svg" width="100%" alt="" />

### Model Evaluation & Fine-Tuning Benchmarks

<div align="center">
  <img src="./assets/benchmarks.svg" alt="Munshi and Odoo AI Coder Fine-Tuning Benchmarks" width="100%" />
</div>

<br />

<img src="./assets/divider.svg" width="100%" alt="" />

### GitHub Activity

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=wadeedkhan1&bg_color=0b131b&color=94a3b8&line=10b981&point=34d399&area=true&area_color=064e3b&hide_border=false&border_color=1e363b&custom_title=Contribution%20Activity" width="100%" alt="Contribution Activity Graph" />
</div>

<br />

<div align="center">
  <img src="./assets/footer.svg" alt="Karachi, Pakistan — github.com/wadeedkhan1" width="100%" />
</div>
