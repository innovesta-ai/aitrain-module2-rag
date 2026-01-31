# Technical Discovery Worksheet

> **Organization:** Innovesta Bank | **Date:** ________ | **Prepared by:** ________

---

## 1. System Landscape

| System | Vendor | Data Type | API Capability | AI Relevance |
|--------|--------|-----------|---------------|--------------|
| **Finacle** | Infosys | Transactional (accounts, balances, transactions) | REST API, batch export | Churn features (RFM), SQL Agent data source |
| **Salesforce** | Salesforce | CRM (customer profiles, interactions, campaigns) | REST + Bulk API | Churn labels, retention campaign delivery |
| **ServiceNow** | ServiceNow | Tickets (incidents, requests, SLAs) | REST API, webhooks | Ticket classifier training data, routing destination |
| **SharePoint** | Microsoft | Documents (policies, procedures, guidelines) | Graph API, search API | RAG corpus (2,000+ policy docs) |

---

## 2. Data Quality Scorecard

**System: Finacle (Core Banking)**

| Dimension | Score (1-5) | Evidence | Action Needed |
|-----------|-------------|----------|---------------|
| **Completeness** | 4/5 | <2% null values in key fields | Minor gap-filling for dormant accounts |
| **Accuracy** | 4/5 | Reconciled against GL monthly | Validated via audit trail |
| **Timeliness** | 3/5 | Batch refresh every 24 hours | Need near-real-time for churn triggers |
| **Consistency** | 4/5 | Single source of truth for balances | Some date-format mismatches in exports |
| **Uniqueness** | 5/5 | Deduplicated customer IDs | No known duplicates |
| **Overall** | **20/25** | Production-ready for ML with minor fixes | |

---

## 3. Integration Points (ASCII Diagram)

```
                    +------------------+
                    |   Supabase DB    |
                    | (Central Store)  |
                    +--------+---------+
                             |
            +----------------+----------------+
            |                |                |
    +-------v------+  +-----v-------+  +-----v-------+
    |   Finacle    |  |  Salesforce  |  |  ServiceNow |
    | (Core Bank)  |  |   (CRM)     |  |  (Tickets)  |
    |  REST API    |  |  Bulk API   |  |  REST API   |
    +--------------+  +-------------+  +-------------+
                                              |
                                       +------v-------+
                                       |  SharePoint  |
                                       | (Documents)  |
                                       |  Graph API   |
                                       +--------------+

    Data Flow:
    - Finacle --> Supabase:  Nightly batch (accounts, txns)
    - Salesforce --> Supabase:  Real-time webhook (interactions)
    - ServiceNow --> Supabase:  Real-time webhook (tickets)
    - SharePoint --> pgvector:  Weekly crawl (policy docs for RAG)
```

---

## 4. Key Integration Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Central data store | Supabase (PostgreSQL) | Existing infra, pgvector for embeddings |
| ETL approach | Batch + real-time hybrid | Finacle batch (cost), ServiceNow real-time (SLA) |
| Document ingestion | SharePoint Graph API weekly crawl | Policy docs change infrequently |
| Auth & access | Supabase RLS + service roles | Row-level security for multi-tenant queries |

---

## YOUR TURN

Add your organization's systems to the landscape:

| System | Vendor | Data Type | API Capability | AI Relevance |
|--------|--------|-----------|---------------|--------------|
| | | | | |
| | | | | |
| | | | | |

Score one of your systems on data quality:

| Dimension | Score (1-5) | Evidence | Action Needed |
|-----------|-------------|----------|---------------|
| Completeness | | | |
| Accuracy | | | |
| Timeliness | | | |
| Consistency | | | |
| Uniqueness | | | |
| **Overall** | **/25** | | |
