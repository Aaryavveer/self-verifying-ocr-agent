# Level 2: Vision-Based Document Extraction

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1iKtVsGbt895MuCtPxfFwtTip5JlLTKHJ)

## Tools used

Google Colab, SROIE dataset from Kaggle, Gemini 3.5 Flash-Lite, Google Gen AI SDK, Pydantic, Pillow, Pandas, RapidFuzz and Python.

## Implementation Architecture

![Implementation architecture](assets/architecture.png)

Objective: Evaluate direct image-to-JSON extraction without external OCR or independent content verification. Use the same receipts and matching criteria as Level 1.

## 1. Model selection and structured output

The Gemini client is initialized using a key stored in Colab Secrets. The final model is gemini-3.5-flash-lite. The Pydantic schema requires four keys, each accepting a string or null. Temperature is set to zero to reduce output variability.

![model schema](assets/model-schema.png)

*Figure 12. Selected model and receipt schema (Colab, p. 2).*

The prompt requests only visible information, prohibits guessing, distinguishes final total from tax and subtotal, and requests null for unidentified fields. JSON validation checks structure and types, not factual correctness.

![prompt](assets/prompt.png)

*Figure 13. Extraction prompt (Colab, p. 3).*

## 2. Single receipt extraction

The receipt is converted to RGB and passed directly to the model with the prompt. The response is parsed into a Python dictionary using Pydantic. The initial PRINT EXPERT SDN BHD example returned a total of 100.00 and took 7.749 seconds.

![single extraction](assets/single-extraction.png)

*Figure 14. Vision API call and JSON response (Colab, p. 5).*

## 3. Dataset and batch processing

SROIE version 4 contains 347 annotated test receipts in the discovered test directory. The selected_receipts.json manifest from Level 1 is loaded to reuse 50 unique images and their corresponding annotations. Ground truth is used for evaluation only.

![dataset](assets/dataset.png)

*Figure 15. Fixed receipt manifest and dataset checks (Colab, p. 7).*

The batch stores receipt ID, extraction time, API call count, error status, predictions and ground truth in level2_results.csv. Each successful receipt is checkpointed so completed work can be reused.

## 4. API interruption and recovery

HTTP 503 service errors interrupted the batch. The notebook reloads the checkpoint, filters successful records and resumes only unfinished receipts. The initial batch uses a five-second delay and the resumed batches use ten seconds. The recorded successful counts were 12, 23, 35 and finally 50.

![recovery](assets/recovery.png)

*Figure 16. Checkpoint recovery and completion (Colab, p. 13).*

These are transport-level recovery attempts, not agentic retries to improve extracted values. The final table records one successful call per receipt; at least three failed requests are visible in the notebook, so actual benchmark attempts were at least 53 (1.06 per page), excluding standalone tests and any unrecorded SDK retries.

## 5. Evaluation methodology and results

Strict evaluation compares normalized strings, dates and amounts. Relaxed evaluation additionally accepts company and address similarity of at least 90% using RapidFuzz. Dates and totals remain exact after normalization. Incorrect non-empty values count as both FP and FN; missing expected values count as FN.

![evaluation](assets/evaluation.png)

*Figure 17. Final evaluation output (Colab, p. 17).*

All 50 receipts passed the completion, uniqueness and error-status checks. Of 200 expected fields, 166 matched strictly and 172 matched under relaxed evaluation. No fields were missing in the final predictions.

| Matching | TP | FP | FN | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| Strict | 166 | 34 | 34 | 83% | 83% | 83% |
| Relaxed | 172 | 28 | 28 | 86% | 86% | 86% |

## 6. Level 1 vs Level 2 benchmark

![field comparison](assets/field-comparison.png)

*Figure 18. Strict field accuracy comparison (Colab, p. 20).*

Strict F1 increased by 46.83 percentage points and relaxed F1 by 44.51 points. Average successful extraction time increased by 1.6943 seconds (approximately 74%). Level 2 timing excludes pacing delays, failed calls and waiting between resumed runs; it is not end-to-end batch latency.

| Metric | Level 1 | Level 2 |
|---|---:|---:|
| Strict F1 | 36.17% | 83% |
| Relaxed F1 | 41.49% | 86% |
| Company (strict) | 16% | 88% |
| Date (strict) | 72% | 62% |
| Address (strict) | 4% | 84% |
| Total (strict) | 44% | 98% |
| Seconds/page | 2.3035 | 3.9978 |

## 7. F-beta score comparison

![f beta](assets/f-beta.png)

*Figure 19. F-beta comparison (Colab notebook output, pp. 22–23).*

F-beta = (1 + beta²) × P × R / (beta² × P + R). F0.5 gives greater weight to precision, F1 balances precision and recall, and F2 gives greater weight to recall. When P = R, the expression simplifies to P for every positive beta. Level 2 predicts every field, so FP = FN and all three scores are identical within each matching method.

| Level / matching | F0.5 | F1 | F2 |
|---|---:|---:|---:|
| Level 1 strict | 37.61% | 36.17% | 34.84% |
| Level 1 relaxed | 43.14% | 41.49% | 39.96% |
| Level 2 strict | 83% | 83% | 83% |
| Level 2 relaxed | 86% | 86% | 86% |

F0.5 is proposed over F2 because incorrect financial information may be more costly than a missing value that can be sent for verification. This assumes a review mechanism is available. Retain strict F1 for the original benchmark and report field accuracy and missing-field rate to avoid rewarding excessive abstention.

## 8. Failure analysis and next steps

Date accuracy decreased from 72% to 62%. One observed example is X51007846396.jpg, where Gemini returned 24/06/2018 22:40:45 instead of 24/06/2018. The current date parser does not remove time components. This is an evaluation-format mismatch rather than proof of an incorrect calendar date.

![failure example](assets/failure-example.png)

*Figure 20. Sample prediction versus ground truth (Colab, p. 9).*

Six text mismatches are accepted by relaxed scoring. The remaining individual error causes cannot be established from aggregate outputs alone; the complete results CSV is needed for a receipt-by-receipt audit. Level 3 should test targeted crop, rotation, re-OCR and validation, with bounded retries and explicit stopping rules. Any change to evaluation normalization must be applied to both baselines.

## Conclusion

Direct vision extraction improved strict field accuracy from 34% to 83%, with the strongest Level 2 result in total extraction (98%). Date formatting remains a weakness. The model has no independent verification mechanism, and the observed API interruptions add operational overhead. Level 3 will test whether verification can reduce the remaining 34 strict mismatches.

## Reproduction

Open the [notebook](Level_2_Vision_Based_Extraction.ipynb), configure `GEMINI_API_KEY` in Colab Secrets and upload the original `selected_receipts.json` manifest. Dataset: `urbikn/sroie-datasetv2/versions/4`. Never commit API keys.

The original selection manifest and receipt-level results CSV are not included; download them from Colab. The [summary CSVs](results/) are transcribed from notebook outputs.
