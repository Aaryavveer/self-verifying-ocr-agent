# Level 3: Self-Verifying Agentic Document Extraction

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1CTnwVGTxWUYtAedQULud1KAUPLuSwDfv)

## Tools used

Google Colab, Python, Gemini 3.5 Flash-Lite, Google Gen AI SDK, Tesseract OCR, Pydantic, Pillow, Pandas, KaggleHub, OpenTelemetry and Plotly.

## Implementation architecture

```mermaid
flowchart TD
 A[Receipt image] --> B[Gemini extraction and assessment]
 B --> C{Further verification needed?}
 C -->|Yes, within budget| D[Select and execute tool]
 D --> E[Return tool result to Gemini]
 E --> B
 C -->|No or final round| F[Structured JSON and schema validation]
 F --> G[Offline normalized exact-match evaluation]
```

Objective: allow the model to select verification and corrective actions autonomously, rather than relying on a single vision extraction. Python executes tools and enforces stopping limits. Ground truth is reserved for offline evaluation.

## 1. Agent tools

| Tool | Purpose |
|---|---|
| `run_ocr` | Obtain Tesseract text from the working image |
| `crop_image` | Select a receipt region |
| `rotate_image` | Correct image orientation |
| `normalize_date` | Standardize dates and remove timestamps |
| `validate_date` | Check calendar validity and date format |
| `validate_field` | Check basic field constraints |

Gemini selects tool names and arguments through native function calling. Tool results are returned to the model. The original benchmark uses a maximum of eight model rounds; the recovery implementation also enforces a 12-tool budget and disables tools on the final round. Validation checks plausibility, not factual correctness.

## 2. Dataset and recovery

The notebook uses the same 50 selected SROIE receipts and four fields (company, date, address, total). The initial benchmark completed 16 receipts; 34 failed following rate limiting. A rate-limited retry and recovery loop completed the remaining receipts. Initial and recovery outputs are retained separately. The final merged results contain 50 successful receipts.

## 3. Evaluation results

| Evaluation | TP | FP | FN | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| Strict | 158 | 42 | 42 | 79% | 79% | 79% |
| Revised normalized exact match | 182 | 18 | 18 | 91% | 91% | 91% |

Revised matching standardizes dates, monetary values, case and whitespace, and removes selected address punctuation and whitespace. No fuzzy matching is used. These rules were developed on the same receipt set; results are development-set measurements.

![Field extraction results](assets/field-results.png)

| Field | Revised normalized accuracy |
|---|---:|
| Company | 82% |
| Date | 100% |
| Address | 82% |
| Total | 100% |

![Error distribution](assets/error-distribution.png)

## 4. Comparison with earlier levels

![Controlled comparison](assets/controlled_comparison.png)

Under the same revised evaluation rules, Level 2 scores 90% and Level 3 scores 91%. The earlier recorded Level 2 strict score was 83%; it is not directly comparable with the revised 91%. The historical company score changes from 88% to 78% under the revised evaluator; this discrepancy should be audited before attributing changes to extraction quality.

## 5. Computational cost

The merged benchmark records 16.64 seconds/page, 3.88 successful model rounds/page and 5.78 operational tool calls/page. These are not end-to-end attempt counts: the initial and recovery runs have different retry conditions. Recovery recorded 138 API attempts and zero rate-limit errors.

![Tool usage](assets/tool-usage.png)

## 6. Step-wise agent tracing and decision recording

The separate tracing experiment records AI inputs and outputs, tool arguments and results, timestamps, model-generated decision justifications and stopping status. A seventh tool, `record_decision`, captures observations, uncertainty, selected action, justification and expected outcome. These are explicit model statements, not private internal reasoning.

| Single receipt experiment | Without decision tool | With decision tool |
|---|---:|---:|
| Model rounds | 6 | 14 |
| Operational tool calls | 5 | 6 |
| Decision recording calls | 0 | 7 |
| Seconds | 36.00 | 71.08 |

The decision-aware run uses a separate 16-round budget and is not part of the 50-receipt benchmark. The seven decision records cover six operational actions and finalization. The recorded Tesseract output contains `24/06/2516`; Gemini selected `24/06/2018` from its visual interpretation, normalized and validated it. The dataset date is `24/06/2018`. The trace provides evidence of the disagreement and the model's stated response to it.

**Agent report:** [Step-wise Word report](agent-trace/agent_stepwise_trace.docx) · [Readable log](agent-trace/agent_stepwise_trace.log) · [Complete JSON trace](agent-trace/complete_execution_trace.json) · [Tool configuration](agent-trace/agent_configuration.json)

The exported trace is SDK-level, not a packet capture. Some configuration values are serialized callable representations. The original OpenTelemetry spans have separate trace IDs. The trace contains receipt text and opaque SDK metadata; review before public publication.

## 7. Run in Colab

1. Open `Level_3_Self_Verifying_Agent.ipynb` in Colab.
2. Add `GEMINI_API_KEY` to Colab Secrets and enable notebook access. Never commit a key.
3. Upload `results/level2_results.csv` and `results/selected_receipts.json` when prompted.
4. Run the setup cells (including system Tesseract installation and Kaggle dataset download). The notebook is a preserved development record, with exploratory cells, retries and repeated function definitions. Execute sections deliberately rather than blindly using Run all; API calls incur quota and possibly cost.
5. Run the benchmark or tracing sections as required. The final decision experiment is separate from the benchmark.

## Repository contents

- `Level_3_Self_Verifying_Agent.ipynb` — original notebook with recorded outputs.
- `assets/` — benchmark visualizations.
- `results/` — manifest, input CSV, benchmark predictions, recovery, metrics and comparison CSVs.
- `agent-trace/` — original agent report, log, JSON trace, configuration and sample receipt.
- `reports/` — Colab PDF and earlier combined Levels 1–3 report (predates decision tracing).
- `requirements.txt` — Python dependencies; Tesseract is a separate system dependency.

The notebook and reports are preserved rather than refactored or re-executed. Historical plots comparing all levels use different evaluation rules and should be interpreted as recorded scores, not controlled improvements.
