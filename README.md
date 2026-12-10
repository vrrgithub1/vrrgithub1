### Venkat Rajadurai — Executive Director & Principal Data/AI Architect
**Banking AI Governance (NIST AI RMF, SR 11-7, EU AI Act) • Databricks Unity Catalog • Snowflake • Data Vault 2.0**

21+ years designing, modernizing, and operating Tier-1 investment banking data ecosystems across **Credit Suisse** and **UBS** — including a **110TB+ enterprise data warehouse**, **6,000+ daily production jobs**, and the **UBS–Credit Suisse merger data integration (1M+ legal-entity records, ~$3M TCO reduction)**.

Through **VR Data & AI Consulting**, I build open-source, regulatory-grade banking control planes bridging **BCBS 239 / SOX lineage** with **Model Risk Management (SR 11-7) and Agentic AI Governance**.

---

### Enterprise Financial Data & AI Governance Reference Architecture

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│ 1. AUDITABLE INGESTION & HISTORIZATION (BCBS 239 / SOX / KYC Lineage)       │
│    • databricks-data-vault-engine   → Medallion + Data Vault 2.0 + PIT      │
│    • realtime-data-vault-engine     → Streaming Trade Ingestion + dbt       │
│    • auditable-data-pipeline-gov    → Great Expectations + Drift Gates      │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 2. METADATA-DRIVEN POLICY & ACCESS CONTROL PLANE (Unity Catalog)            │
│    • ai-governance-control-tower    → Zero-Trust RLS/Masking & Telemetry    │
│    • Agentic MRM Lifecycle Plane    → SR 11-7 / NIST AI RMF Risk Tiering    │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 3. MODEL EXPLAINABILITY, RED-TEAMING & QUANTITATIVE INTEGRITY               │
│    • credit-xai-governance          → SHAP Explainability & AI Firewall     │
│    • quant-vault-ai                 → Point-in-Time Vector + ML Alpha       │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Flagship Open-Source Control Planes


| **Pillar** | **Repository** | **Core Stack & Regulatory Controls** |
| ---- | ---- | ---- |
| **AI & Agentic Governance** | [ai-governance-control-tower](https://github.com/vrrgithub1/ai-governance-control-tower) | Azure Databricks, Unity Catalog RLS/Column Masking, NIST AI RMF, SR 11-7 & EU AI Act telemetry |
| **Core Banking Data Vault** | [databricks-data-vault-engine](https://github.com/vrrgithub1/databricks-data-vault-engine) | Delta Lake, dbt Core, AutomateDV, Hubs/Links/Satellites, PIT tables & BCBS 239 lineage |
| **Explainable Credit & Security** | [credit-xai-governance](https://github.com/vrrgithub1/credit-xai-governance) | SHAP fair-lending explainability, algorithmic red-teaming & behavioral guardrails |
| **Quantitative Alpha & Risk** | [quant-vault-ai](https://github.com/vrrgithub1/quant-vault-ai) | Data Vault 2.0 PIT feature store, PostgreSQL/pgvector, XGBoost & FastAPI/Streamlit |
| **Streaming & Pipeline DQ** | [realtime-data-vault-engine](https://github.com/vrrgithub1/realtime-data-vault-engine) / [auditable-data-pipeline-governance](https://github.com/vrrgithub1/auditable-data-pipeline-governance) | Real-time trade event ingestion, Great Expectations & Evidently AI drift circuit breakers |

### Connect
- LinkedIn: [Venkat Rajadurai](https://linkedin.com/in/venkat-rajadurai-49a682163)
- Advisory & Leadership: Open to Executive Director, Head of Data/AI Governance, and Principal Architect roles as well as Principal Advisory / SOW engagements via VR Data & AI Consulting.
 
