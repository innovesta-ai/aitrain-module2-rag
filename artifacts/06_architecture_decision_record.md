# Architecture Decision Records (ADRs)

> **Organization:** Innovesta Bank | **Date:** ________ | **Author:** ________

---

## ADR-001: Vector Database Selection

| Field | Detail |
|-------|--------|
| **Status** | Accepted |
| **Date** | 2026-01-15 |
| **Deciders** | Rajesh Patel (CTO), Lisa Thompson (CDO), Engineering Team |

### Context

Innovesta Bank needs vector storage for the Policy RAG Q&A system. The system will store embeddings for 2,000+ policy documents (~500 after chunking = ~15,000 vectors) and serve semantic search queries at ~2,000 queries/month.

### Options Considered

| Option | Pros | Cons |
|--------|------|------|
| **pgvector (Supabase)** | Already have Supabase; no new vendor; SQL-compatible; RLS for access control | Limited scale ceiling (~1M vectors); no built-in ANN tuning |
| **Pinecone** | Purpose-built; scales to billions; managed service | New vendor; additional cost ($70/mo+); data leaves our infra |
| **Weaviate** | Open-source; hybrid search; GraphQL API | Operational overhead; self-hosting required; team unfamiliar |
| **Chroma** | Lightweight; easy local dev; Python-native | Not production-hardened; no access control; in-memory limits |

### Decision

**pgvector on Supabase.**

### Rationale

1. Innovesta already runs Supabase -- no new vendor approval, procurement, or security review.
2. 15,000 vectors is well within pgvector's comfortable range (<1M).
3. Supabase RLS provides document-level access control aligned with content classification (Artifact 08).
4. SQL compatibility means the same team can manage vector and relational data.

### Consequences

- **Positive:** Zero additional infrastructure cost; unified query layer; fast time-to-deploy.
- **Negative:** If the corpus grows beyond 1M vectors, will need to re-evaluate (Pinecone or Weaviate).
- **Follow-up:** Benchmark query latency at 50K vectors; set threshold for migration trigger.

---

## ADR-002: Embedding Model Selection

| Field | Detail |
|-------|--------|
| **Status** | Accepted |
| **Date** | 2026-01-18 |
| **Deciders** | Rajesh Patel (CTO), Engineering Team |

### Context

The Policy RAG Q&A system needs text embeddings for semantic search over chunked policy documents. The embedding model must balance quality, cost, and latency for ~2,000 queries/month plus periodic batch embedding of updated documents.

### Options Considered

| Option | Dimensions | Cost | Quality (MTEB) | Latency |
|--------|-----------|------|-----------------|---------|
| **OpenAI text-embedding-3-small** | 1536 | $0.02/1M tokens | High | ~100ms |
| **OpenAI text-embedding-3-large** | 3072 | $0.13/1M tokens | Highest | ~150ms |
| **Cohere embed-v3** | 1024 | $0.10/1M tokens | High | ~120ms |
| **sentence-transformers (all-MiniLM-L6-v2)** | 384 | Free (self-hosted) | Good | ~50ms (local) |

### Decision

**OpenAI text-embedding-3-small as primary, with sentence-transformers as offline fallback.**

### Rationale

1. text-embedding-3-small offers the best quality-to-cost ratio for our volume (~2K queries/month = ~$0.50/month).
2. 1536 dimensions is well-supported by pgvector with HNSW indexing.
3. sentence-transformers fallback ensures we can embed documents even if the OpenAI API is down.
4. Cohere rejected due to additional vendor relationship with no significant quality advantage.

### Consequences

- **Positive:** Low cost (<$1/month for queries); high retrieval quality; fast integration.
- **Negative:** API dependency for real-time queries; mixed embedding spaces if fallback is used.
- **Follow-up:** Never mix embedding models in the same vector index. Fallback triggers full re-embed.

---

## YOUR TURN: ADR Template

Copy this template for your next architecture decision:

## ADR-___: [Decision Title]

| Field | Detail |
|-------|--------|
| **Status** | Proposed / Accepted / Deprecated / Superseded |
| **Date** | YYYY-MM-DD |
| **Deciders** | Names and roles |

### Context

What is the problem? Why does this decision need to be made now?

### Options Considered

| Option | Pros | Cons |
|--------|------|------|
| Option A | | |
| Option B | | |
| Option C | | |

### Decision

**[Chosen option].**

### Rationale

1. Why this option over the others?
2. What constraints drove the decision?

### Consequences

- **Positive:** What gets better?
- **Negative:** What are the trade-offs?
- **Follow-up:** What needs to be monitored?
