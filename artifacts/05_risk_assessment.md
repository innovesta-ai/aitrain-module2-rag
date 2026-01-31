# Risk Assessment Register

> **Organization:** Innovesta Bank | **Date:** ________ | **Prepared by:** ________

---

## 1. Risk Scoring Guide

| Rating | Likelihood | Impact |
|--------|-----------|--------|
| **H** (High) | >60% chance of occurring | Severe financial, legal, or reputational damage |
| **M** (Medium) | 20-60% chance | Moderate disruption; manageable with effort |
| **L** (Low) | <20% chance | Minor inconvenience; easily resolved |

**Risk Priority = Likelihood x Impact** (H/H = Critical, H/M or M/H = High, M/M = Medium, else Low)

---

## 2. Risk Register by Solution

### Solution 1: Churn Prediction Model

| ID | Risk | Likelihood | Impact | Priority | Mitigation Strategy |
|----|------|-----------|--------|----------|-------------------|
| C-1 | **Model bias** -- predictions unfairly target protected groups (age, race, zip code as proxy) | M | H | **High** | Apply four-fifths rule; test disparate impact across segments; document in model card |
| C-2 | **Data quality** -- missing or stale transaction data leads to poor predictions | M | M | **Medium** | Implement data quality checks in pipeline; alert on >5% null rate |
| C-3 | **Concept drift** -- customer behavior shifts post-COVID, model degrades silently | H | M | **High** | Monitor AUC weekly; retrain monthly; set drift detection threshold |
| C-4 | **Label noise** -- behavioral churn label (no txn in 90 days) includes false positives | M | M | **Medium** | Validate against actual account closures; document noise ceiling |

### Solution 2: Ticket Classifier

| ID | Risk | Likelihood | Impact | Priority | Mitigation Strategy |
|----|------|-----------|--------|----------|-------------------|
| T-1 | **Misrouting critical issues** -- urgent tickets sent to wrong team, SLA breach | M | H | **High** | Confidence threshold: route only if >0.85; else flag for human review |
| T-2 | **PII in ticket text** -- model training on raw tickets exposes customer data | H | H | **Critical** | PII scrubbing pipeline before training; no raw text in logs |
| T-3 | **Category drift** -- new ticket types emerge that model has never seen | M | M | **Medium** | Monthly review of "uncategorized" bucket; retrain when >10% unclassified |

### Solution 3: Policy RAG Q&A

| ID | Risk | Likelihood | Impact | Priority | Mitigation Strategy |
|----|------|-----------|--------|----------|-------------------|
| R-1 | **Hallucination** -- LLM generates plausible but incorrect compliance answers | H | H | **Critical** | Require source citations; human review for compliance-critical queries |
| R-2 | **Stale documents** -- RAG returns outdated policy versions | M | H | **High** | Version tracking; weekly re-crawl of SharePoint; display "last updated" date |
| R-3 | **Access control breach** -- user queries return documents above their clearance | M | H | **High** | Implement content classification (see Artifact 08); filter retrieval by user role |
| R-4 | **Prompt injection** -- user crafts query to bypass system instructions | L | H | **Medium** | Input sanitization; system prompt hardening; output filtering |

### Solution 4: SQL Data Agent

| ID | Risk | Likelihood | Impact | Priority | Mitigation Strategy |
|----|------|-----------|--------|----------|-------------------|
| S-1 | **SQL injection** -- agent generates malicious SQL (DROP TABLE, UPDATE) | M | H | **High** | Read-only database role; whitelist SELECT only; query validation layer |
| S-2 | **Data exfiltration** -- user asks for bulk PII export via natural language | M | H | **High** | Row limit (max 1000); PII column masking; audit log all queries |
| S-3 | **Wrong answers** -- agent misinterprets question, returns incorrect aggregation | H | M | **High** | Show generated SQL to user for confirmation; confidence scoring |
| S-4 | **Schema exposure** -- agent reveals internal table/column names | L | M | **Low** | Abstract schema descriptions; alias sensitive column names |

---

## 3. Risk Summary Heatmap

```
             IMPACT
             Low      Medium     High
           +--------+----------+---------+
  High     |        | C-3, S-3 | T-2,R-1 |  <-- ACT NOW
           +--------+----------+---------+
Likelihood |        | C-2,C-4  | C-1,T-1 |
  Medium   |        | T-3      | R-2,R-3 |
           |        |          | S-1,S-2 |
           +--------+----------+---------+
  Low      |        | S-4      | R-4     |
           +--------+----------+---------+
```

---

## YOUR TURN

Add risks for your AI deployment:

| ID | Risk | Likelihood | Impact | Priority | Mitigation Strategy |
|----|------|-----------|--------|----------|-------------------|
| | | | | | |
| | | | | | |
| | | | | | |

**What is your single highest-priority risk?** ________________

**Who owns the mitigation?** ________________
