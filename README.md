# trAIn ACADEMY PRO — Module 2 Pack

Enterprise AI: From ML to RAG Pipelines (Innovesta Bank)

## Quick Setup

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Configure environment (optional — labs work without it)
cp .env.example .env
# Fill in DATABASE_URL from instructor (Slack #aitrain-pro-cohort)

# 3. Launch Jupyter
jupyter notebook notebooks/
```

## Notebooks

| # | Lab | What You Build |
|---|-----|---------------|
| 01 | Churn Prediction | XGBoost classifier → model card → fairness analysis |
| 02 | RAG Pipeline | PDF ingestion → embeddings → pgvector → RAGAS evaluation |
| 03 | Ticket Classifier | NLP pipeline → 7-category routing → FastAPI deployment |

Each notebook is self-contained. Start with `01` and work through in order.

## What's in Each Folder

- **notebooks/** — The three hands-on labs. This is where you spend your time.
- **data/policies/** — Innovesta Bank policy documents (PDF + Markdown) used by the RAG lab.
- **artifacts/** — 10 pre-filled working templates (business discovery, risk assessment, model cards, ROI calculators, etc.) for pod workshop deliverables. See `artifacts/00_artifacts_guide.md` for the full map.

## Presentation

`Module_2_Presentation.md` is the complete session deck in Gamma-ready markdown. Paste into [gamma.app](https://gamma.app) with the Zephyr theme (16:9) to generate slides.

## Need Help?

- Slack: `#aitrain-pro-cohort`
- Supabase dashboard: check your `.env` for connection details
- If notebooks fail on import: re-run `pip install -r requirements.txt`
