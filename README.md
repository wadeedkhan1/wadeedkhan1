<p align="center">
  <img src="./banner.svg" alt="Muhammad Wadeed Khan — Backend & Local AI Engineer" width="100%" />
</p>

I'm a Software Engineer at **FortDice** and a Software Engineering student at **FAST-NUCES Karachi**.

At work, I handle the backend and infrastructure side of a Remote Monitoring & Management (RMM) product in **Go** — APIs, gateway, relay, `coturn`, Docker, and VPS ops. Outside of work, I build MCP/RAG tooling around ERPs and fine-tune small open models to run locally.

---

### What I've been building

| Project | What it is | Stack |
| :--- | :--- | :--- |
| **ERPedia** *(FYP, Group Lead)* | ERP-agnostic natural-language interface for Odoo 18, ERPNext v15, and Dolibarr 20. Every call runs through an MCP server using the signed-in user's own permissions, a model allowlist, and a draft-approval flow. | `FastMCP` `FastAPI` `LangGraph` `pgvector` `Ollama` |
| [**Munshi**](https://github.com/wadeedkhan1/munshi) · [HF](https://huggingface.co/wadeedkhan1/munshi-qwen3-1.7b-gguf) | Offline Roman-Urdu bookkeeping assistant for Pakistani kiryana shops (Qwen Local Hackathon 2026). Plain Python does the maths; the fine-tuned 1.7B model only extracts structured ledger fields. | `Qwen3-1.7B` `QLoRA` `Unsloth` `GGUF` `Ollama` `SQLite` |
| [**Odoo AI Coder**](https://github.com/wadeedkhan1/unsloth-odoo-ai-coder) · [HF](https://huggingface.co/wadeedkhan1/odoo-qwen2.5-coder-7b) | Domain-adapted 7B model for Odoo 17 development. Parsed 1,050 verified instruction pairs from open-source Odoo modules (Python, XML views, security CSVs, manifests) and fine-tuned locally with QLoRA. | `Qwen2.5-Coder-7B` `QLoRA` `Unsloth` `Ollama` |

---

### Local fine-tuning notes

```text
munshi (Qwen3-1.7B QLoRA · 1.1 GB Q4_K_M GGUF · ~2s/entry offline)
──────────────────────────────────────────────────────────────────────────
model                  synthetic eval (150)     real handwritten (50)
base qwen3:1.7b                  6%                      32%
qwen2.5:7b (4x larger)          31%                      62%
munshi-qwen3-1.7b               63%                      68%

odoo-qwen2.5-coder-7b (1,050 pairs · 1 epoch · 4-bit QLoRA)
──────────────────────────────────────────────────────────────────────────
train loss: 1.54 -> 0.70   |   eval loss: 0.74   |   local speed: 20.5 tok/s
```

---

### Stack

```toml
[day_job]
languages = ["Go", "SQL"]
infra     = ["coturn (STUN/TURN)", "relays & gateways", "Docker", "Linux VPS", "PostgreSQL"]

[ai_and_systems]
backend   = ["Python", "FastAPI", "FastMCP", "Flask", "Odoo"]
llm_stack = ["LangGraph", "LangChain", "pgvector", "Unsloth", "QLoRA", "Ollama", "GGUF"]
```

---

<p align="center">
  <a href="https://linkedin.com/in/wadeedkhan">LinkedIn</a> ·
  <a href="https://huggingface.co/wadeedkhan1">Hugging Face</a> ·
  <a href="mailto:wadeedkhan1@gmail.com">wadeedkhan1@gmail.com</a>
</p>
