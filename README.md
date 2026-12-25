<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:0284c7&height=180&section=header&text=Data%20Engineering%20Portfolio&fontSize=36&fontColor=ffffff&fontAlignY=38&desc=Bottuku%20Charan%20Sai%20Sampath%20%7C%20Python%20%E2%80%A2%20SQL%20%E2%80%A2%20ETL%20%E2%80%A2%20PostgreSQL%20%E2%80%A2%20Docker&descSize=16&descAlignY=62" width="100%" />

<p>
  <a href="https://github.com/charan722"><img src="https://img.shields.io/badge/GitHub-charan722-181717?style=for-the-badge&logo=github" alt="GitHub" /></a>
  <a href="https://linkedin.com/in/charan-sai-sampath-bottuku"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn" /></a>
  <a href="mailto:saicharanb202026@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail" alt="Email" /></a>
</p>

</div>

---

## 🎯 Overview

This repository serves as a **centralized, read-only showcase** of my Data Engineering projects—keeping each underlying project repository untouched while providing a unified view of architecture, data modeling, SQL patterns, and pipeline reliability.

- **Target Roles:** Junior Data Engineer · Associate Data Engineer · Python Data Engineer · ETL Developer
- **Location:** Hyderabad, India
- **Education:** M.Sc. in Data Science, VIT (2025–2027) | B.Tech (EEE), ANITS (2018–2022)
- **Experience:** Programming Analyst at **NextRow Digital** (Nov 2025 – May 2026) · Associate at **WNS** (Aug 2024 – Apr 2025)

---

## 🏗️ End-to-End Portfolio Architecture

```mermaid
flowchart TB
    subgraph Ingestion["1. Ingestion & Parsing"]
        A1[PDF & CSV Bank Statements<br/>pdfplumber / pypdf]
        A2[Gmail API Polling<br/>OAuth2 / Webhooks]
        A3[Simulated Event Stream<br/>Redpanda / Kafka]
    end

    subgraph Processing["2. Transformation & Validation"]
        B1[Merchant Normalization & Regex Rules<br/>Pandas]
        B2[Schema Validation & Guardrails<br/>Pydantic / PydanticAI]
        B3[SQL Analytics<br/>CTEs & Window Functions]
    end

    subgraph Storage["3. Relational & Vector Persistence"]
        C1[(SQLite<br/>CHECK + UNIQUE Deduplication)]
        C2[(PostgreSQL / Supabase pgvector<br/>ON CONFLICT Idempotency)]
    end

    subgraph Serving["4. Serving, BI & Quality"]
        D1[Streamlit & PDF Reports]
        D2[FastAPI Services]
        D3[Power BI Dashboards]
        D4[unittest & Golden Evals]
    end

    A1 --> B1 --> C1 --> D1
    A2 --> B2 --> C2 --> D2
    B3 --> D3
    C1 -.-> D4
    C2 -.-> D4
```

---

## 📦 Featured Projects

### 1. [VaultFlow — Personal Finance & Budgeting Data Pipeline](https://github.com/charan722/vaultflow) *(Flagship)*
- **Problem:** Raw bank/credit card statements (PDF & CSV) across currencies lack standardized merchant names, categories, and deduplicated storage.
- **Architecture:** Three-layer Python pipeline (`processing.py` → `database.py` → `app.py`).
- **Engineering Highlights:**
  - Automated PDF/CSV ingestion (`pdfplumber`, `pypdf`) with merchant string normalization and regex categorization.
  - Relational SQLite schema with `PRAGMA foreign_keys = ON`, `CHECK` constraints, indexes, and `UNIQUE(date, merchant, amount, account)` deduplication.
  - Automated unit tests (`test_dashboard.py`) and localized USD/INR PDF statement export.

### 2. [AI Customer Support Pipeline](https://github.com/charan722/ai-customer-support) *(PostgreSQL & FastAPI)*
- **Problem:** High-volume support threads require reliable, idempotent ingestion without duplicate processing or silent failures.
- **Engineering Highlights:**
  - PostgreSQL (`psycopg`) event-claiming state machine using `ON CONFLICT (gmail_message_id) DO UPDATE`, retry attempt counters, and `Jsonb` result storage.
  - FastAPI service with `PydanticAI` structured outputs, `pgvector` retrieval, structured `logging`, and golden-set evaluations (`evals/run_evals.py`).

### 3. [Customer Behavior Analysis](https://github.com/charan722/Customer-Behavior-Analysis) *(SQL & BI)*
- **Problem:** Evaluate customer retention, discount sensitivity, and category-level product performance.
- **Engineering Highlights:**
  - Analytical SQL (`Customer_Behavior_Analysis.sql`) using **CTEs (`WITH`)**, **Window Functions (`ROW_NUMBER() OVER (PARTITION BY category ...)`)**, conditional `CASE` segmentation, and subqueries paired with a Power BI dashboard.

### 4. [Second Brain](https://github.com/charan722/second-brain) *(Dual-Memory Ingestion)*
- **Engineering Highlights:** Modular FastAPI ingestion and chunking pipeline combining relational SQLite with `sqlite-vec` vector indexing and phased test suites (`test_phase1..3.py`).

---

## 🛠️ Verified Technical Stack

| Category | Technologies |
| :--- | :--- |
| **Languages** | Python, SQL, Bash |
| **ETL & Processing** | Pandas, `pdfplumber`, `pypdf`, Regex Rules, Data Normalization & Deduplication |
| **Databases** | PostgreSQL (`psycopg`, `pgvector`), SQLite, MySQL |
| **APIs & Containers** | FastAPI, Streamlit, Docker Compose, Pydantic / PydanticAI |
| **BI & Testing** | Power BI, `unittest`, `uv`, Git / GitHub |
