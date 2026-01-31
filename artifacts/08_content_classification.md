# Content Classification Matrix

> **Organization:** Innovesta Bank | **Date:** ________ | **Prepared by:** ________

---

## 1. Classification Levels

| Level | Label | Description | Example Documents |
|-------|-------|-------------|-------------------|
| **L1** | Public | Information freely available to customers and the public | General FAQs, marketing brochures, product feature sheets, branch hours |
| **L2** | Internal | Information for all Innovesta employees | PTO policy, expense guidelines, org charts, IT onboarding docs |
| **L3** | Restricted | Information for specific roles/departments only | Underwriting criteria, compliance procedures, risk thresholds, vendor contracts |
| **L4** | Confidential | Highly sensitive; need-to-know basis | Fraud detection rules, audit findings, incident response playbooks, board minutes |

---

## 2. Document Inventory by Level

| Level | Est. Document Count | Primary Source | Owner |
|-------|-------------------|----------------|-------|
| L1 Public | ~200 | SharePoint (Marketing) | Marketing Team |
| L2 Internal | ~800 | SharePoint (HR, IT, Ops) | COO (Sandra Williams) |
| L3 Restricted | ~700 | SharePoint (Compliance, Risk) | CISO (Michael Brown) |
| L4 Confidential | ~300 | SharePoint (Restricted library) | CISO (Michael Brown) |
| **Total** | **~2,000** | | |

---

## 3. RAG Implications by Level

| Level | Who Can Query | Citation Rules | Logging | Access Control Method |
|-------|--------------|----------------|---------|----------------------|
| **L1 Public** | All users (including customers if external-facing) | Show full source text and document title | Standard query logs | None required |
| **L2 Internal** | All authenticated Innovesta employees | Show source document title and section | Standard query logs | Supabase RLS: `role = 'employee'` |
| **L3 Restricted** | Department-specific roles (compliance, risk, underwriting) | Show document title only; NO verbatim quotes without approval | Enhanced audit log with user ID, query, response | Supabase RLS: `department IN ('compliance','risk')` |
| **L4 Confidential** | Named individuals only (CISO, CEO, auditors) | No citations in response; answer only with "consult [document]" reference | Full audit trail; manager notification on access | Supabase RLS: `user_id IN (whitelist)` |

---

## 4. Implementation Checklist

| Step | Description | Status |
|------|-------------|--------|
| 1 | Tag all SharePoint documents with classification level metadata | Not started |
| 2 | Create Supabase `document_classification` table with level, department, owner | Not started |
| 3 | Implement RLS policies per level (see table above) | Not started |
| 4 | Configure RAG retrieval to filter by user role BEFORE similarity search | Not started |
| 5 | Build citation formatter that respects per-level citation rules | Not started |
| 6 | Set up audit logging for L3/L4 queries | Not started |
| 7 | Quarterly review of document classifications with CISO | Not started |

---

## 5. Edge Cases & Decisions

| Scenario | Decision |
|----------|----------|
| Document contains both L2 and L3 content | Classify at the **higher** level (L3); consider splitting the document |
| User asks a question that spans multiple classification levels | Return only content at or below the user's clearance level |
| Document classification is unknown or missing | Default to **L3 Restricted** until reviewed; flag for owner review |
| Retired/superseded policy still in SharePoint | Mark as `archived`; exclude from RAG index; retain for audit trail |

---

## YOUR TURN

Classify your organization's documents:

| Document / Category | Level (L1-L4) | Owner | Who Should Query? |
|---------------------|---------------|-------|-------------------|
| | | | |
| | | | |
| | | | |
| | | | |

**What is your default classification for untagged documents?** ________________

**Who approves classification changes?** ________________
