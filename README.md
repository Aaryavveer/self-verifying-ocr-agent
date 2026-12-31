# Self-Verifying OCR AI Agent

An experimental AI agent designed to extract structured information from scanned business documents, identify potential extraction errors and perform corrective actions before accepting the output.

## Problem Statement

Traditional OCR systems often misread characters, lose document structure and incorrectly extract numerical values. Vision-based language models can understand document context but may generate unsupported information.

This project evaluates whether tool-assisted AI agents and independent verification can improve document extraction reliability compared to traditional OCR and single-call vision models.

## System Workflow

Image → OCR → Extract → Validate → Retry or Escalate → Evaluate

## Implementation Levels

| Level | Approach | Status |
|---|---|---|
| 1 | Traditional OCR and rule-based extraction | Completed |
| 2 | Vision model with structured JSON output | Completed |
| 3 | Tool-assisted self-verifying AI agent | Completed |
| 4 | Independent critic and human review | Pending |
| 5 | ParseBench table extraction benchmark | Planned (Optional) |

## Dataset

The project uses the SROIE (Scanned Receipts OCR and Information Extraction) dataset.

A fixed sample of 50 receipts is selected using a random seed of 42. The same receipts are used across Levels 1–4 to maintain consistency during evaluation.

Dataset: [SROIE Dataset v2](https://www.kaggle.com/datasets/urbikn/sroie-datasetv2)

## Extracted Fields

- Company name
- Date
- Address
- Total amount

## Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python 3 |
| Development Environment | Google Colab, Jupyter Notebook |
| OCR Engine | Tesseract OCR, PyTesseract |
| Vision AI | Gemini 3.5 Flash-Lite |
| AI Integration | Google GenAI SDK |
| Agentic AI | Native Function Calling, Autonomous Tool Selection |
| Image Processing | Pillow (PIL) |
| Data Processing | Pandas, NumPy |
| Structured Output | Pydantic, JSON |
| Text Normalization | Regular Expressions, Unicode Normalization |
| Fuzzy Matching | RapidFuzz (Levels 1 and 2) |
| Agent Observability | OpenTelemetry |
| Decision Tracing | Structured Decision Recording, Custom Event Logging |
| Data Visualization | Matplotlib, Plotly |
| Report Generation | python-docx |
| Dataset | SROIE 2019, KaggleHub |
| Evaluation | Precision, Recall, F1, Field-Level Accuracy |
| Credential Management | Google Colab Secrets |
| Version Control | Git, GitHub, GitHub Desktop |

## Benchmark Results

| Metric | Level 1 | Level 2 | Level 3 | Level 4 |
|---|---:|---:|---:|---:|
| Normalized Exact-Match F1 | 36.17% | 83.00% | 91.00% | — |
| Relaxed F1 | 41.49% | 86.00% | N/A | — |
| API Calls/Page* | 0 | 1.00 | 3.88 | — |
| Seconds/Page | 2.3035 | 3.9978 | 16.64 | — |
| Human Review Rate | N/A | N/A | N/A | — |

Relaxed matching is applied only in Levels 1 and 2 to company names and addresses using a 90% similarity threshold. Level 3 uses revised normalized exact matching without fuzzy matching.

Under identical revised normalization rules, Level 2 achieves 90% F1 and Level 3 achieves 91% F1.

*API calls/page represents successful model rounds, excluding failed attempts. Processing times exclude the complete cost of initial failed runs and recovery. The experimental decision-tracing run is excluded from benchmark results.

## Key Observations

- Level 1 achieved an initial F1 score of 30.24%, which increased to 36.17% after normalization and 41.49% with relaxed matching.
- Level 2 achieved an exact-match F1 score of 83% using Gemini's vision-based extraction.
- Level 3 achieved a normalized exact-match F1 score of 91%, with 182 out of 200 fields correctly extracted.
- Under identical revised normalization rules, Level 2 achieved 90% F1 and Level 3 achieved 91% F1.
- Level 3 achieved 100% accuracy in date and total extraction, while company and address extraction achieved 82% each.
- Autonomous tool selection allows the agent to perform OCR, image cropping, rotation, date normalization and field validation.
- Step-wise agent tracing records AI inputs, responses, tool arguments, tool results and model-generated decision justifications.
- Decision recording improves interpretability but introduces additional API calls and processing overhead.

## Evaluation Criteria

- Field-level extraction accuracy
- Precision, Recall and F1 Score
- External API calls per page
- Processing time per page
- Autonomous tool usage
- Decision trace completeness
- Human review rate (Level 4)
- Error detection precision (Level 4)
- Failure case analysis

## Reproducibility

The same 50 SROIE receipts and ground-truth annotations are used across all completed implementation levels.

Evaluation normalization was revised during Level 3. Comparisons under identical normalization rules are reported separately to ensure consistency.

Ground-truth annotations are used exclusively for offline evaluation and are not accessible to the extraction agent.

API credentials are stored using Google Colab Secrets and are not committed to the repository.

The decision-tracing experiment is evaluated separately from the original Level 3 benchmark.

## Project Status

- [x] Level 1: Traditional OCR and Rule-Based Extraction
- [x] Level 2: Vision-Based Document Extraction
- [x] Level 3: Self-Verifying Agentic Document Extraction
- [x] Step-wise Agent Tracing
- [x] Structured Decision Justification
- [ ] Level 4: Critic Agent and Human-in-the-Loop Verification
- [ ] Level 5: Extended Benchmark Evaluation (Optional)

The next stage focuses on independent verification through a critic agent, uncertainty detection and human review.

The objective is to determine whether agentic self-correction and independent verification improve extraction reliability sufficiently to justify additional computational overhead.
