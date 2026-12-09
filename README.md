# Sri Omkar D — Senior Data Engineer who ships AI systems

Currently **Data Engineer @ Optum** *(Oct 2025 – Present · Florida, USA)* with **7+ years** building enterprise ETL modernizations, cloud data lakehouses (AWS, Azure, GCP, Databricks, Snowflake), and Model Context Protocol (MCP) & LLM agent systems behind human review gates.

---

### 💼 Where I Work & Career Highlights

| Role | Company / Client | Tenure | Production Impact |
| --- | --- | --- | --- |
| **Data Engineer** *(Current)* | **Optum** *(Florida, USA)* | **Oct 2025 – Present** | Migrating **30+ legacy ETL workflows** (12 SSIS, 22 IBM DataStage) → AWS Glue, PySpark, Lambda, S3, Redshift; **50% nightly load cut (7:30 AM → 3:00 AM)**; Kafka CDC + HIPAA/HITRUST compliance & dual-run parity validation |
| **Data Engineer** | **Akkodis (Herc Rentals Inc.)** *(Florida, USA)* | Nov 2024 – Sep 2025 | Kinesis + Databricks Structured Streaming & Auto Loader/DLT over **50,000+ fleet units**; **25–30% daily batch cut** & **30–40% rerun effort cut**; resolved null `equipment_id` Spark skew (45 min → <2 min) |
| **Data Engineer** | **Quess Corp (Blue Yonder India Pvt Ltd.)** | June 2022 – July 2023 | Async FastAPI + SQLAlchemy ERP ingestion into ADLS Gen2; Azure Databricks PySpark (**25–30% batch cut**); Azure → GCP/GCS Lakehouse & Pub/Sub replatforming; Snowflake/Exasol tuning |
| **Data Engineer** | **Trigent Software (Accenture Solutions Pvt Ltd.)** | Jan 2020 – June 2022 | Ab Initio → AWS S3/Glue/Redshift modernization; Spark UI diagnostics, salting, AQE & broadcast joins cutting financial pipeline runtime **35–40%** |
| **ETL Developer** | **Experis IT (Thomson Reuters)** | June 2017 – Sep 2019 | SQL Server → AWS S3 extraction via Sqoop/EMR; Glue & PySpark pipelines feeding Redshift and Athena |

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

📫 **[Portfolio (sriomkar.com)](https://sriomkar.com)** · **[Jobs Dashboard (jobs.sriomkar.com)](https://jobs.sriomkar.com)** · **[LLM Gateway (llm.sriomkar.com)](https://llm.sriomkar.com)** · **[LinkedIn](https://www.linkedin.com/in/sri-omkar-58r4r4r8)** · **[Email](mailto:sri.omkar.d@gmail.com)**
