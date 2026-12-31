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

## Technology Stack

**Currently implemented:**

- Python
- Tesseract OCR
- Pillow
- Regular Expressions
- Pandas
- RapidFuzz
- Matplotlib
- Google Colab

**Planned:**

- Gemini Vision API
- Groq API
- OpenCV
- Agent tool calling
- ParseBench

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

The initial OCR baseline achieved an F1 score of 30.24%. Revised normalization accounted for differences in currency prefixes, punctuation, date formats and company registration numbers.

Company and address extraction remain challenging due to variations in receipt layout, OCR noise and the limitations of rule-based extraction.

## Evaluation Criteria

- Field-level extraction accuracy and F1 score
- External API calls per page
- Processing time per page
- Human review rate
- Error detection precision
- Failure case analysis

## Reproducibility

The same receipt selection, ground-truth annotations and evaluation methodology will be used across all applicable implementation levels.

API credentials will be stored using notebook secrets and will not be committed to the repository.

## Project Status

Currently developing Level 2: Vision-Based Document Extraction.

The objective is to determine whether agentic self-correction improves extraction reliability sufficiently to justify additional computational overhead.
