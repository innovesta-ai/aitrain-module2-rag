# Business Discovery Worksheet

> **Organization:** Innovesta Bank | **Date:** ________ | **Prepared by:** ________

---

## 1. Stakeholder Map

| Name | Role | Department | Influence (H/M/L) | Interest (H/M/L) | Stance (A/N/S) | Notes |
|------|------|------------|-------------------|-------------------|----------------|-------|
| Margaret Chen | CEO | Executive | H | H | **A** (Advocate) | Publicly championing AI transformation; allocated $5M budget |
| David Park | CFO | Finance | H | M | **N** (Neutral) | Needs hard ROI numbers; concerned about cost overruns |
| Sandra Williams | COO | Operations | M | H | **A** (Advocate) | Owns ticket routing; wants 8-min handle time target |
| Rajesh Patel | CTO | Technology | H | H | **A** (Advocate) | Driving cloud migration to Supabase; wants MLOps pipeline |
| Lisa Thompson | CDO | Data & Analytics | M | H | **A** (Advocate) | Built the data warehouse; wants self-service analytics |
| Michael Brown | CISO | Security | H | M | **S** (Skeptic) | Concerned about data exfiltration, model attacks, PII exposure |

**Stance Key:** A = Advocate (supportive), N = Neutral (undecided), S = Skeptic (resistant)

---

## 2. Pain Points & Quantified Impact

| # | Pain Point | Current State | Business Impact | Affected Stakeholders |
|---|-----------|---------------|-----------------|----------------------|
| 1 | Customer churn | 8% annual churn rate | **$90M/year** in lost revenue (450K x 8% x $2,500 LTV) | CEO, CFO |
| 2 | Slow ticket resolution | 15-min average handle time | **Customer dissatisfaction**, agent burnout, 8K tickets/month backlog | COO, CTO |
| 3 | Policy search bottleneck | 15-30 min per policy lookup | **2,000+ queries/month** consuming compliance team bandwidth (~$400K/yr) | CDO, CISO |
| 4 | SQL/data bottleneck | Analysts queue requests for days | **50 analysts** losing ~5 hrs/week waiting for data pulls | CDO, CFO |

---

## 3. AI Opportunity Descriptions

**Solution 1 -- Churn Prediction Model**
An XGBoost classifier trained on RFM features and behavioral signals predicts which customers are likely to leave within 90 days, enabling proactive retention campaigns that could prevent 20% of at-risk churn.

**Solution 2 -- Ticket Classifier**
An NLP-based classifier auto-routes incoming ServiceNow tickets to the correct department and priority level, reducing average handle time from 15 minutes to the 8-minute target.

**Solution 3 -- Policy RAG Q&A**
A retrieval-augmented generation system indexes 2,000+ SharePoint policy documents and answers compliance questions in seconds with source citations, replacing 15-30 minute manual searches.

**Solution 4 -- SQL Data Agent**
A natural-language-to-SQL agent lets business users query the data warehouse directly, eliminating the analyst bottleneck and freeing 250 analyst-hours per week.

---

## YOUR TURN

Add a stakeholder and pain point from your own organization:

| Name | Role | Department | Influence (H/M/L) | Interest (H/M/L) | Stance (A/N/S) | Notes |
|------|------|------------|-------------------|-------------------|----------------|-------|
| | | | | | | |

| # | Pain Point | Current State | Business Impact | Affected Stakeholders |
|---|-----------|---------------|-----------------|----------------------|
| | | | | |

**Your AI Opportunity (1-2 sentences):**

> ________________________________________________________________________
