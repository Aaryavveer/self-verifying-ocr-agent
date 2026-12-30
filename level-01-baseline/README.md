# Level 1: Baseline OCR Implementation

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1fA01oDesPwUYHRIsf4bSWStvuMcUbf8w)

## Tools used

Google Colab, [SROIE dataset from Kaggle](https://www.kaggle.com/datasets/urbikn/sroie-datasetv2), Tesseract OCR 5.3.4, Python, Pillow, Pandas, KaggleHub and RapidFuzz.

## Implementation Architecture

![Implementation architecture](assets/architecture.png)

Objective: Establish a reproducible traditional OCR baseline for extracting company, date, address and total from scanned receipts without a vision model or external inference API.

## 1. Dataset selection and OCR

SROIE version 4 was downloaded using KaggleHub. Fifty receipts were randomly selected from 347 annotated test images using seed 42. The [selection manifest](selected_receipts.json) preserves the exact benchmark for subsequent levels.

![Fixed receipt selection](assets/dataset.png)

*Figure 2. Fixed receipt selection (Colab, p. 2).*

Images are converted to grayscale using Pillow and passed to Tesseract with page segmentation mode 6, which assumes a single uniform text block.

![OCR function](assets/ocr.png)

*Figure 3. OCR function and sample text (Colab, p. 5).*

## 2. Rule-based field extraction

Python regular expressions and line positions convert raw OCR text into structured JSON. Missing fields are returned as null.

| Field | Extraction rule |
|---|---|
| Company | First nonempty OCR line |
| Date | First numeric date matching the regular expression |
| Address | Up to six lines after company; stop at keywords such as TEL or GST |
| Total | Last eligible amount on a TOTAL line, excluding selected subtotal and tax keywords |

![Structured prediction](assets/prediction.png)

*Figure 4. Sample JSON prediction (Colab, p. 7).*

## 3. Ground truth and evaluation

Each image is paired with its original entity annotation. Predictions, ground truth, raw OCR text, processing time and correctness flags are recorded in a DataFrame. There are 200 expected fields across 50 receipts.

![Ground truth](assets/ground-truth.png)

*Figure 5. Sample ground truth (Colab, p. 8).*

A correct field counts as TP. An incorrect nonempty prediction counts as both FP and FN; a missing expected field counts as FN. TN is not meaningful in this fixed-field benchmark.

- Precision = TP / (TP + FP)
- Recall = TP / (TP + FN)
- F1 = 2 × Precision × Recall / (Precision + Recall)

## 4. Initial baseline results

All 50 receipts were processed in approximately 115 seconds. Initially, 57 fields were correct and no receipt had all four fields correct. Average processing time was 2.3035 seconds per page, with zero external inference API calls.

![Initial evaluation](assets/initial-evaluation.png)

*Figure 6. Initial evaluation (Colab, p. 12).*

![Initial field accuracy](assets/initial-field-accuracy.png)

*Figure 7. Initial field accuracy (Colab, p. 13).*

## 5. Revised evaluation

Normalization standardizes capitalization, whitespace, punctuation, dates and amounts, and removes trailing company registration numbers. This addresses formatting differences without changing OCR predictions.

Relaxed matching uses RapidFuzz with a 90% similarity threshold for company and address only. Dates and totals still require exact normalized matches.

![Revised evaluation](assets/revised-evaluation.png)

*Figure 8. Revised scores (Colab, p. 24).*

| Metric | Initial | Strict (normalized) | Relaxed |
|---|---:|---:|---:|
| TP | 57 | 68 | 78 |
| FP | 120 | 108 | 98 |
| FN | 143 | 132 | 122 |
| Precision | 32.20% | 38.64% | 44.32% |
| Recall / field accuracy | 28.50% | 34.00% | 39.00% |
| F1 | 30.24% | 36.17% | 41.49% |

![Revised field accuracy](assets/revised-field-accuracy.png)

*Figure 9. Revised field accuracy (Colab, p. 25).*

| Field | Initial | Strict | Relaxed |
|---|---:|---:|---:|
| Company | 8% | 16% | 26% |
| Date | 72% | 72% | 72% |
| Address | 4% | 4% | 14% |
| Total | 30% | 44% | 44% |

Strict matching is the primary benchmark. Relaxed matching is supplementary because the threshold was selected after inspecting errors and can accept meaningful textual differences.

## 6. F-beta comparison

F0.5 prioritizes precision, F1 balances precision and recall, and F2 prioritizes recall. These scores are calculated from the existing counts, without rerunning OCR.

| Matching | F0.5 | F1 | F2 |
|---|---:|---:|---:|
| Initial | 31.39% | 30.24% | 29.17% |
| Strict | 37.61% | 36.17% | 34.84% |
| Relaxed | 43.14% | 41.49% | 39.96% |

F0.5 is proposed for financial extraction when incorrect values are more costly than missing values that can be reviewed. F1 remains the original assignment benchmark. Field accuracy and missing-field rate should accompany F0.5 to avoid rewarding excessive abstention.

## 7. Failure analysis

| Receipt ID | Observed failure |
|---|---|
| X51007846396 | Year misread as 2516; GST amount selected instead of final total. |
| X51005663300 | Header noise selected instead of company name. |
| X51005301666 | SUKIT instead of BUKIT; total 278.80 missed. |
| X51006008105 | Company registration number included; tax summary selected instead of final total. |
| X51005764031 | Invalid date 01-62-2018; currency prefix mismatch corrected by normalization. |

![Failure example](assets/failure-example.png)

*Figure 10. AEON receipt with multiple total values (Colab, p. 18).*

## 8. Reproduction and output files

Open the Colab notebook using the badge above. Install Tesseract and the Python dependencies in the notebook, download `urbikn/sroie-datasetv2/versions/4`, and use the included selection manifest. Run extraction and the final revised evaluation cells.

The [results folder](results/) contains summary CSVs reconstructed from the recorded baseline results. The original receipt-level CSV and notebook are not included in this README update; retain your existing notebook and raw results. The original export cells preceded revised scoring, so regenerate summary and failure flags if necessary.

## Conclusion

Traditional OCR is fast and requires no external inference API, but fixed layout assumptions and recognition errors limit accuracy. Normalized strict F1 improved from 30.24% to 36.17% through evaluation changes alone. Level 2 tests direct vision extraction on the same receipts; later levels introduce bounded self-verification and independent review.
