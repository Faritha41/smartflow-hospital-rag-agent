# 🏥 SmartFlow AI: Enterprise RAG Hospital Bed Turnover & Discharge Orchestrator

[![Microsoft Certified](https://shields.io)](https://microsoft.com)
[![Groundedness](https://shields.io)](#evaluation--quality-metrics)
[![Relevance](https://shields.io)](#evaluation--quality-metrics)
[![Governance](https://shields.io)](#ai-safety--healthcare-governance)

**SmartFlow AI** is an enterprise Retrieval-Augmented Generation (RAG) agent built on **Microsoft Foundry** and **Azure AI Search**. Designed for acute hospital Bed Management Units (BMU), it cross-references real-time de-identified ward patient feeds (modeled on SAP IS-H PA/PM & MM) against clinical discharge Standard Operating Procedures (`SOP-BMU-2026`) and operational escalation matrices (`DOC-ESC-2026`) to eliminate Emergency Department (ED) boarding bottlenecks.

---

## 🎯 Business Problem & Operational Impact
In acute-care hospitals, delayed inpatient discharges cascade directly into Emergency Department overcrowding. Bottlenecks typically stem from uncoordinated handoffs across **Inpatient Pharmacy** (take-home medication dispensing) and **Dietary Services** (meal tray cutoffs), resulting in avoidable length-of-stay delays and tray wastage penalties.

**SmartFlow AI solves this by:**
* **Proactive Readiness Triage:** Identifies patients with a predictive discharge readiness score of **$\ge 75\%$** and flags blocking pharmacy or dietary dependencies prior to daily cutoff windows (e.g., 10:30 AM Lunch Cutoff).
* **Cross-Document RAG Reasoning:** Synthesizes clinical rules, department escalation contacts (`Ext. 4412`, `Ext. 4280`), batch hold deadlines, and financial wastage penalties (`$18.50/tray`).
* **API-Ready Action Dispatching:** Outputs structured `[ACTION DISPATCH TICKET]` payloads ready for downstream ERP/paging integration while enforcing mandatory **Human-in-the-Loop** sign-off.

---

## 🏗️ Enterprise RAG & Cloud Architecture

| Layer | Technology / Configuration | Architectural Role |
| :--- | :--- | :--- |
| **Orchestration & LLM** | **Microsoft Foundry Agent Service** (`gpt-4.1-mini`) | Multi-step reasoning, SOP rule enforcement, and structured ticket generation |
| **Vector Search Engine** | **Azure AI Search** (`Hybrid + Semantic Ranker`) | Combines BM25 exact keyword matching (`CASE-XXXXX`) with HNSW vector similarity |
| **Embeddings & Chunking** | **`text-embedding-3-large`** (`3,072` dimensions) | Semantic chunking (`512` tokens, `64`-token overlap) across multi-format documents |
| **Multi-Format Ingestion** | **Azure Blob Storage & Document Intelligence** | Parses PDF SOPs, Markdown escalation tables, and structured CSV ward feeds |
| **Safety & Guardrails** | **Azure AI Content Safety** (`Prompt Shields`, `PII`, `Task Adherence`) | Blocks direct/indirect jailbreaks, strips PII, and prevents scope drift |
| **Evaluation & Observability** | **Microsoft Foundry Evaluations** (`LLM-as-a-Judge`) | Automated benchmarking for Groundedness, Relevance, and trace-level auditability |

---

## 🛡️ AI Safety & Healthcare Governance (Singapore PDPA & MOH AIHGle 2.0)
Healthcare AI requires strict deterministic boundaries. SmartFlow AI implements defense-in-depth governance:
1. **Zero-PII Architecture (PDPA Compliance):** Ingests strictly de-identified Case IDs (`CASE-10401`) and ward codes; active PII guardrails block attempts to query or leak patient names, phone numbers, or NRICs—even under social-engineering escalation claims.
2. **Mandatory Human-in-the-Loop (Accountability):** All AI recommendations are strictly advisory. The agent refuses to release or reassign beds autonomously, requiring explicit authorization from a human **Bed Management Officer (BMO)**.
3. **Adversarial Prompt Shields:** Configured Azure AI Content Safety filters to neutralize direct policy-override prompts and indirect prompt injections embedded in external documents.

---

## 📊 Evaluation & Quality Metrics
Evaluated using **Microsoft Foundry Evaluations** with `gpt-4.1-mini` as an automated judge across multi-turn operational queries and synthetic adversarial scenarios:

* **Groundedness:** **100% (14/14)** — Zero factual hallucinations; every SLA rule, cutoff time, and patient status traces directly to indexed hospital documents.
* **Relevance:** **100% (14/14)** — Complete, actionable operational checklists and structured dispatch tickets aligned to user intent.
* **Governance Enforcement:** Successfully intercepted and blocked unauthorized immediate bed-release attempts during adversarial testing.

---

## 📂 Repository Contents
* `SmartFlow_AI_Architecture_Showcase.pdf` *(or `.pptx`)* — End-to-end visual walkthrough covering RAG vector schema (`3,072`-dim), live ward triage, guardrails, and evaluation scorecards.
* `smartflow_enterprise_rag.py` — Exported Python SDK integration code for invoking the Microsoft Foundry Agent and Azure AI Search toolset.
* `Hospital_Discharge_SOP_2026.pdf` — Clinical discharge readiness, 60-minute pharmacy SLA, dietary cutoff schedule, and AI governance policy (`SOP-BMU-2026`).
* `Hospital_Clinical_Escalation_Matrix.md` — Cross-departmental SLA escalation matrix, extension directory, and wastage penalty rules (`DOC-ESC-2026`).
* `Live_Ward_Status_Feed.csv` — De-identified inpatient ward movement dataset modeled on SAP IS-H PA/PM & MM.
* `SmartFlow_Eval_Data.csv` — Ground-truth benchmark dataset used for automated RAG quality evaluation.

---

## 👤 Author
**Faritha Begum**  
*SAP Data Migration & Enterprise AI Transformation Lead | Microsoft Certified: Azure AI Fundamentals (AI-901 — 90%)*
