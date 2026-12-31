# 08 — Research Intelligence & Executive Briefing

**Independent research-analysis deliverables: a 12-month landscape study of NVIDIA-affiliated academic publishing (OpenAlex public metadata), a follow-up coding-domain analysis, and a full classification-quality audit.**

## What this demonstrates

- **Research intelligence pipeline design**: deterministic collection from free public APIs (OpenAlex; arXiv/Crossref cross-checks), frozen-dataset methodology, reproducible counting.
- **Classification quality auditing**: a 203-record stratified audit of a rule-based LLM classifier (241 group entries, 5 strata, seed=42), 65 documented change records with per-record evidence, confidence levels and worked examples.
- **Executive communication**: a 19-page leadership report with real TOC and audited figures; a 9-slide briefing deck; a one-slide coding-domain brief.
- **Numerical consistency discipline**: every headline figure (1,527 / 1,373 / 360→325 / 21.3% / 164 / 10.7% / 203 / 23 / 48%) reconciled across PDF, PPTX, audit MD, XLSX and CSV; stale figures (197 / 61 / 9.9% / 135) confirmed absent.
- **QA methodology**: two dedicated QA reports documenting 21+ automated checks, defect fixes, correction passes, and honestly stated limitations (OpenAlex indexing lag, single-analyst review, medium-confidence flags).

## Contents (`nvidia-research-intelligence\`)

| File | What it is |
|---|---|
| `NVIDIA_Academic_Research_Intelligence_PUBLIC.pdf` | 19-page research report (portfolio-safe header variant) |
| `NVIDIA_Leadership_Research_Briefing_REVISED.pptx` | 9-slide executive briefing deck |
| `NVIDIA_LLM_Classification_Audit.md` | Full classification audit: 65 changes, evidence tables, definitions |
| `NVIDIA_FINAL_REVISION_QA_REPORT.md` | QA + correction-pass record (pre-share revision) |
| `NVIDIA_Research_Contribution_Analysis.xlsx` | 19-paper contribution workbook (2 sheets) |
| `Coding-Domain-Analysis\` | Follow-up study: 1-slide brief (PPTX), 4-page report (PDF, public variant), analysis MD, 32-row paper-evidence CSV, QA report |

## Independent re-verification (2026-12-30, this portfolio session)

- PDF: 19 pages; TOC page contains 30 internal links; zero `{...}` placeholder tokens; stale figures absent; no personal names / emails / private communications.
- PPTX: 9 slides; 0 off-slide shapes; 0 duplicate table rows; key figures present and consistent.
- XLSX: 2 sheets; 19 papers; audited relevance distribution 14 direct / 2 indirect / 3 unrelated, consistent with the audit overlay (Evo 2 → indirect).
- CSV: 32 rows (25 core + 7 adjacent), valid OpenAlex IDs, theme/provider-asset tags.
- Cross-document consistency: 1,527 / 1,373 / 325 (21.3%) / 203 / 164 (10.7%) identical in PDF, PPTX and audit MD.

**How to verify this set** (Python 3.11+ with `pymupdf`, `python-pptx`, `openpyxl`): open each file and check the headline figures above appear consistently; confirm the PUBLIC PDF headers read "Portfolio demonstration (public metadata)"; the two QA reports (`NVIDIA_FINAL_REVISION_QA_REPORT.md`, `Coding-Domain-Analysis\NVIDIA_Coding_Domain_QA_Report.md`) document the original build-time verification and the correction pass. Citation spot-check: the workbook's Evo 2 row cites DOI 10.1038/s41586-026-10176-5, which resolves to the published Nature paper.

## Framing, attribution and licence

- **AI-assistance disclosure:** the analysis and deliverables were prepared with AI assistance (GLM, via the author's tooling), under the author's direction, methodology decisions and quality-control review. All automated verification described below was re-run independently for this portfolio (deterministic, offline).
- **Sources and attribution:** all input data is publicly available research metadata — OpenAlex (CC0), with arXiv and Crossref cross-checks and publisher DOIs cited per paper in the workbook and CSV. Paper titles, citation counts and abstract-level interpretations are used for scholarly analysis; no NVIDIA internal or non-public material is included. Example verification: the workbook's Evo 2 entry (DOI 10.1038/s41586-026-10176-5) resolves to the actual Nature paper, confirming citation fidelity.
- This is **independent analysis of publicly available publication metadata**. It was **not commissioned, endorsed or reviewed by NVIDIA**, and its author has **no NVIDIA affiliation**.
- Figures reflect OpenAlex indexing as of the crawl dates (2026-11); final-weeks counts are a lower bound. Interpretive sections (capability map groupings, vendor-lens readings) are analytical and labeled separately from observed counts in the reports.
- Build/crawl scripts and intermediate data files were not part of the delivered package; method and evidence pointers are documented in the two QA reports and the analysis MD.

## Resume/profile mapping

Supports claims of: research analysis and executive briefing; classification-quality auditing; data verification and cross-document numerical consistency; OpenAlex/arXiv/Crossref public-metadata methodology.
