# Level 1: Baseline OCR Implementation

## Objective

Establish a traditional OCR baseline for extracting structured information from scanned receipts without using large language models or external AI APIs.

## Tools Used

Google Colab, SROIE Dataset, Tesseract OCR, Python, Pillow, Pandas, Regex and RapidFuzz.

## Implementation

1. Select 50 receipts using a fixed random seed.
2. Convert receipt images into grayscale.
3. Extract raw text using Tesseract OCR.
4. Apply rule-based extraction using Python and regular expressions.
5. Generate structured JSON containing company, date, address and total.
6. Compare extracted values against ground-truth annotations.
7. Calculate extraction accuracy, F1 score and processing time.

## Results

| Metric | Initial | Normalized | Relaxed |
|---|---:|---:|---:|
| Precision | 32.20% | 38.64% | 44.32% |
| Recall | 28.50% | 34.00% | 39.00% |
| F1 Score | 30.24% | 36.17% | 41.49% |

- Receipts processed: 50
- Expected fields: 200
- API calls per page: 0
- Average processing time: 2.3035 seconds

## Field-Level Accuracy

| Field | Strict Accuracy | Relaxed Accuracy |
|---|---:|---:|
| Company | 16% | 26% |
| Date | 72% | 72% |
| Address | 4% | 14% |
| Total | 44% | 44% |

## Limitations

- OCR misreads characters in low-quality receipt images.
- Company names may contain additional registration numbers.
- Rule-based address extraction struggles with varying document layouts.
- Multiple numerical values can cause incorrect total extraction.
- Formatting differences can affect exact-match evaluation.

## Evaluation Refinement

The evaluation methodology was revised to normalize currency prefixes, date formats, punctuation and spacing.

A supplementary relaxed evaluation using 90% string similarity was introduced for company names and addresses. Dates and totals continue to require exact normalized matches.

The relaxed threshold was introduced after inspecting baseline errors and is not an official SROIE evaluation standard.

## Conclusion

The baseline establishes a reference for subsequent implementations. Its limitations demonstrate the need to investigate contextual document understanding, validation and tool-assisted self-correction.

## Notebook

[View Level 1 Implementation](baseline_ocr.ipynb)
