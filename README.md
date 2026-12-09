# Sri Omkar D — Senior Data Engineer who ships AI systems

7+ years building enterprise ETL modernizations, cloud data lakehouses, and Model Context Protocol (MCP) & LLM agent systems behind human review gates.


<a href="https://sriomkar.com"><img src="https://img.shields.io/badge/Portfolio-0891B2?style=flat" height="28" alt="Portfolio:sriomkar.com" /></a> <a href="https://www.linkedin.com/in/sri-omkar-58r4r4r8"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat" height="28" alt="LinkedIn" /></a> <a href="mailto:sri.omkar.d@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat" height="28" alt="Email:sri.omkar.d@gmail.com" /></a>

---

### 🌐 Live Production Ecosystem & Project Proofs

- **Portfolio & AI Assistant** — **[sriomkar.com](https://sriomkar.com)** ([`Sri1513/portfolio`](https://github.com/Sri1513/portfolio))
  - *Proof:* Live *"Ask about Omkar"* SSE drawer + AI-native dual delivery ([`llms.txt`](https://sriomkar.com/llms.txt), [`llms-full.txt`](https://sriomkar.com/llms-full.txt), `Accept: text/markdown` Cloudflare Pages Function, `ProfilePage` + `Person` JSON-LD).
- **Jobs Intelligence Dashboard** — **[jobs.sriomkar.com](https://jobs.sriomkar.com)** ([`Sri1513/de-job-intelligence`](https://github.com/Sri1513/de-job-intelligence))
  - *Proof:* **2,300+ jobs tracked end-to-end**; **17-tool** OAuth 2.1 Starlette JSON-RPC 2.0 MCP server ([`mcp.sriomkar.com`](https://mcp.sriomkar.com)) + public read-only MCP endpoint ([`mcp.sriomkar.com/public/mcp`](https://mcp.sriomkar.com/public/mcp)); `pgvector` HNSW + GIN `tsvector` Hybrid RAG (`RRF_K = 60`) + LangGraph; **878+ automated Pytest tests** + **RAGAS `>= 0.85`** eval gate; human review gate (`SELECT ... FOR UPDATE SKIP LOCKED`); deterministic glossary fix (`temp 0.0`).
- **Self-Hosted LLM Gateway** — **[llm.sriomkar.com](https://llm.sriomkar.com)**
  - *Proof:* Self-hosted inference gateway (Cloudflare Tunnel → Open WebUI / Ollama / `llama.cpp`) **powering the live AI agents connected to both `sriomkar.com` and `jobs.sriomkar.com`**, paired with quota-aware Gemini → Groq failover logged to `scout.llm_telemetry_ledger`.
- **Talent Pulse Lakehouse** — **[`Sri1513/talent-pulse-lakehouse`](https://github.com/Sri1513/talent-pulse-lakehouse)**
  - *Proof:* Config-driven Medallion (Bronze/Silver/Gold) lakehouse on **Apache Spark 4.2 + Delta Lake 4.4 + dbt Core** feeding market trends on `jobs.sriomkar.com`; quarantine checks isolating ~19% missing-description postings without silent drops.
- **Deadline, On Lock** — **[sriomkar.com/countdown-lock-screen/](https://sriomkar.com/countdown-lock-screen/)** ([`Sri1513/job-lockscreen-wallpaper`](https://github.com/Sri1513/job-lockscreen-wallpaper))
  - *Proof:* Live ticking countdown endpoint ([`jobs.sriomkar.com/lockscreen`](https://jobs.sriomkar.com/lockscreen) + `/api/lockscreen/current`), DB-driven milestone check-offs, Gemini/MCP pinning, and an auto-following Android wallpaper app.
- **ShipGate** — **[`Sri1513/shipgate`](https://github.com/Sri1513/shipgate)**
  - *Proof:* Atlassian Rovo Agent (`rovo:agent`), Rovo MCP (`rovo:mcp`), and Forge SQL release-readiness auditor returning cited `[E1…En]` SHA-256 evidence checklists (`READY` / `BLOCKED` / `CONDITIONAL` / `UNKNOWN`) for Jira Fix Versions.
- **FleetPulse Lakehouse** — **[`Sri1513/fleetpulse-lakehouse`](https://github.com/Sri1513/fleetpulse-lakehouse)**
  - *Proof:* Metadata-driven PySpark + MinIO + Parquet/Delta Medallion pipeline processing 11 OLTP rental tables.

---

### 🏅 Verified Certifications

| Badge | Certification | Issuer | Validity & Verification |
| :-: | --- | --- | --- |
| <img src="https://sriomkar.com/assets/databricks-de-pro-badge.png" width="72" alt="Databricks Certified Data Engineer Professional"> | **Databricks Certified Data Engineer Professional** | Databricks Academy | Issued Dec 3, 2026 · Valid Dec 3, 2028 · ID `202466271`<br>[Verify via Accredible →](https://credentials.databricks.com/7c94842e-e9d8-47b6-9e4c-b4dc21060d4b#acc.qFTuo0sM) |
| <img src="https://sriomkar.com/assets/cert-badge.png" width="72" alt="AWS Certified Solutions Architect – Associate"> | **AWS Certified Solutions Architect – Associate** | Amazon Web Services (AWS) | Active Credential<br>[Verify via Credly →](https://www.credly.com/badges/019a192d-fb81-4a58-a612-a1226630e8e5/public_url) |

---

### ⚙️ Core Stack & Education

- **Data Engineering:** Python · SQL (T-SQL / PL-SQL / Spark SQL) · PySpark · Databricks (Azure & GCP) · Delta Lake · Unity Catalog · Snowflake · Amazon Redshift · dbt Core · Apache Airflow · Apache Kafka · IBM DataStage · Microsoft SSIS · Ab Initio · AWS / Azure / GCP
- **AI & Agentic Systems:** Model Context Protocol (MCP) · Hybrid RAG (`pgvector` HNSW + `tsvector` RRF) · LangGraph · Quota-aware Gemini → Groq failover · Self-hosted LLM inference (`llm.sriomkar.com`) · RAGAS eval gates · Human-in-the-loop review gates
- **Education:** M.S. in Information Technology Management (California Baptist University, 2024) · B.Tech in Computer Science & Engineering (JNTU-K, 2017)

---

## Full Profile, Work History & Connect

For full employment history, architectural case studies, and interactive Q&A, visit my portfolio or LinkedIn:

- 🌐 **Portfolio:** [https://sriomkar.com](https://sriomkar.com)
- 💼 **LinkedIn:** [https://www.linkedin.com/in/sri-omkar-58r4r4r8](https://www.linkedin.com/in/sri-omkar-58r4r4r8)
- 🧭 **Jobs Intelligence Dashboard:** [https://jobs.sriomkar.com](https://jobs.sriomkar.com)
- 🤖 **Self-Hosted LLM Gateway:** [https://llm.sriomkar.com](https://llm.sriomkar.com)
- 📫 **Email:** [sri.omkar.d@gmail.com](mailto:sri.omkar.d@gmail.com)
