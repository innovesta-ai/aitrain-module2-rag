# ROI Calculator

> **Organization:** Innovesta Bank | **Date:** ________ | **Prepared by:** ________

---

## 1. Value Quantification by Solution

### Solution 1: Churn Prediction

| Variable | Value | Source |
|----------|-------|--------|
| Total customers | 450,000 | Finacle |
| Current churn rate | 8% | Business reporting |
| Customers at risk (annual) | 36,000 | 450K x 8% |
| Prevention rate (with AI) | 20% | Industry benchmark (conservative) |
| Customers saved | 7,200 | 36K x 20% |
| Average customer LTV | $2,500 | Finance team |
| **Annual value** | **$18,000,000** | 7,200 x $2,500 |

**Formula:** `Customers x Churn Rate x Prevention Rate x LTV = Annual Value`

---

### Solution 2: Policy RAG Q&A

| Variable | Value | Source |
|----------|-------|--------|
| Monthly policy queries | 2,000 | Compliance team estimate |
| Time saved per query | 20 min (from 25 min to 5 min) | Current vs. target |
| Hours saved per month | 667 hrs | 2,000 x 20 min / 60 |
| Fully loaded hourly rate | $50/hr | HR/Finance |
| **Annual value** | **$400,000** | 667 hrs x $50 x 12 months |

**Formula:** `Queries/Month x Time Saved x Hourly Rate x 12 = Annual Value`

---

### Solution 3: Ticket Classifier

| Variable | Value | Source |
|----------|-------|--------|
| Monthly tickets | 8,000 | ServiceNow reporting |
| Time saved per ticket | 7 min (from 15 min to 8 min) | Current vs. target |
| Hours saved per month | 933 hrs | 8,000 x 7 min / 60 |
| Fully loaded hourly rate | $40/hr | HR/Finance (Tier 1 agents) |
| **Annual value** | **$448,000** | 933 hrs x $40 x 12 months |

**Formula:** `Tickets/Month x Time Saved x Hourly Rate x 12 = Annual Value`

---

### Solution 4: SQL Data Agent

| Variable | Value | Source |
|----------|-------|--------|
| Number of analysts | 50 | CDO team roster |
| Hours saved per analyst/week | 5 hrs | Estimated from current request queue |
| Weekly hours saved (total) | 250 hrs | 50 x 5 |
| Fully loaded hourly rate | $75/hr | HR/Finance (senior analysts) |
| **Annual value** | **$975,000** | 250 hrs x $75 x 52 weeks |

**Formula:** `Analysts x Hours Saved/Week x Hourly Rate x 52 = Annual Value`

---

## 2. Total Annual Value

| Solution | Annual Value |
|----------|-------------|
| Churn Prediction | $18,000,000 |
| Policy RAG Q&A | $400,000 |
| Ticket Classifier | $448,000 |
| SQL Data Agent | $975,000 |
| **Total** | **$19,823,000** |

---

## 3. Implementation Cost Estimates

| Cost Category | Year 1 | Year 2 | Year 3 |
|---------------|--------|--------|--------|
| Infrastructure (Supabase, compute) | $120,000 | $80,000 | $80,000 |
| API costs (OpenAI embeddings + LLM) | $24,000 | $36,000 | $48,000 |
| Engineering team (2 FTEs) | $400,000 | $400,000 | $400,000 |
| ML Engineer hire | $200,000 | $200,000 | $200,000 |
| Training & change management | $50,000 | $25,000 | $15,000 |
| Security & compliance review | $30,000 | $15,000 | $15,000 |
| **Total Cost** | **$824,000** | **$756,000** | **$758,000** |

---

## 4. Three-Year ROI Summary

| Metric | Year 1 | Year 2 | Year 3 | Cumulative |
|--------|--------|--------|--------|------------|
| Gross Value | $19,823,000 | $19,823,000 | $19,823,000 | $59,469,000 |
| Realization Rate | 30% | 70% | 90% | -- |
| Realized Value | $5,946,900 | $13,876,100 | $17,840,700 | $37,663,700 |
| Total Costs | $824,000 | $756,000 | $758,000 | $2,338,000 |
| **Net Value** | **$5,122,900** | **$13,120,100** | **$17,082,700** | **$35,325,700** |
| **ROI** | **622%** | **1,735%** | **2,254%** | **1,511%** |

**Payback Period:** ~2 months (Year 1 net value exceeds Year 1 cost by month 2)

**Note:** Realization rate accounts for ramp-up. Year 1 at 30% because not all solutions are deployed from Day 1.

---

## YOUR TURN

Calculate ROI for your AI solution:

| Variable | Value | Source |
|----------|-------|--------|
| Key volume metric | | |
| Current state | | |
| Target state (with AI) | | |
| Time/cost saved per unit | | |
| Fully loaded rate | | |
| **Annual value** | | |

**Your formula:**

> `____________ x ____________ x ____________ = $____________ /year`

**What is the biggest assumption in your calculation?**

> ________________________________________________________________________

**What data would validate that assumption?**

> ________________________________________________________________________
