# Real-model results (issue #3)

Results from **real OCR extractors** on real documents, produced by the same
harness as the synthetic slice. Runs are pinned in `configs/*-<model>.yaml`
and reproduced with `scripts/run_benchmark.py`.

## Summary — the thesis holds on real data

Across both real extractors and both datasets, the ranking of confidence
signals is consistent and matches the paper's claim:

| Signal | ranks errors? | CORD AUROC (RapidOCR / PaddleOCR) |
|---|---|---|
| **learned combiner** | best | **0.89 / 0.84** |
| **grounding** | strong | 0.82 / 0.74 |
| token-prob (rec. score) | moderate | 0.69 / 0.68 |
| verbalized / consensus | uninformative (k=1) | 0.50 / 0.50 |

**Grounding-conditioned correctness** (the core hypothesis) is large on real
data: grounded fields are 84–85% correct vs ~1% for ungrounded
(gap +0.83 RapidOCR, +0.84 PaddleOCR; box acc @IoU 0.5 = 0.75 / 0.78).

**Honest limitation:** with the `text-search` field-finder over raw OCR (the
floor baseline, no structured-output model), field recall is low (~0.19) and
the base error rate is high — so conformal abstention at a 2–5% budget forces
full review (Coverage@2% ≈ 0). This is the motivation for the whole selective
framing: you report *selective risk*, not headline accuracy, and you need a
stronger extractor to raise the STP rate. The synthetic slice (strong
simulated extractor) shows the other end (Coverage@2% ≈ 1.0).

## RapidOCR (PP-OCRv6 via ONNX Runtime)

- Config: `configs/cord-rapidocr.yaml`, `configs/funsd-rapidocr.yaml`.
- CORD: F1 0.28, grounding AUROC 0.82, learned 0.89, grounding gap +0.83.
- Tables: `paper/generated/{cord,funsd}-rapidocr/`.

## PaddleOCR (PP-OCRv5 pipeline, RTX 4090)

- Config: `configs/cord-paddleocr.yaml`, `configs/funsd-paddleocr.yaml`.
- The `paddleocr-vl` adapter runs the PP-OCR **detection+recognition
  pipeline** (not the separate PaddleOCR-VL VLM); recognition scores feed the
  token-prob signal.
- CORD: F1 0.28, grounding AUROC 0.74, learned 0.84, coverage@2% 0.026,
  grounding gap +0.84, box acc@0.5 0.78.
- Tables: `paper/generated/{cord,funsd}-paddleocr/`.

## API-VLM (claude-sonnet-5, k=3) — frontier VLM comparison row

- Config: `configs/cord-apivlm.yaml`. A real structured extractor (returns
  schema fields directly), sampled 3× for self-consistency consensus.
- **Extraction:** recall **0.56** (vs 0.19 for OCR pipelines) — competitive —
  but a **0.48 hallucination rate**: the VLM invents nearly half its fields.
  This is the fluent-but-wrong regime VerifyDoc targets, on a frontier model.
- **Signals (AUROC):** learned **0.90**, verbalized **0.86**, combined 0.84,
  grounding 0.72, consensus 0.55, token-prob 0.50 (no API logits).
- **Key cross-extractor finding:** verbalized self-confidence is
  **model-dependent** — informative for the VLM (0.86) but useless for OCR
  pipelines (0.50). The prior single-model literature misses this.
- **Abstention starts working:** Coverage@5% is non-zero (learned 0.065,
  combined 0.060, verbalized 0.035) — unlike the weak OCR floor.
- Grounding remains strong: box acc@0.5 **0.96**, grounding gap **+0.81**.
- Tables: `paper/generated/cord-apivlm/`.

## Cross-extractor summary (the headline comparison)

| Signal AUROC | RapidOCR | PaddleOCR | API-VLM |
|---|---|---|---|
| learned | 0.89 | 0.84 | **0.90** |
| verbalized | 0.50 | 0.50 | **0.86** |
| grounding | 0.82 | 0.74 | 0.72 |
| token-prob | 0.69 | 0.68 | 0.50 |

The learned fusion wins everywhere; grounding is reliably strong; verbalized
only works for the capable VLM.

### Genuine VLM per-field study (method on real model outputs)

From a per-field dump of `claude-sonnet-5` on 1,648 CORD fields
(`scripts/apivlm_perfield.py`, cached in `data/apivlm_perfield.json`):

- Grounding is strongly discriminative on real VLM output: **grounded 56.3%
  correct vs ungrounded 0.3%** (gap +0.56); verbalized AUROC 0.84.
- **But grounding-conditioned conformal yields no coverage lift on CORD**: the
  grounded group's 44% error is uncertifiable at a 2–10% budget, because the
  VLM emits plausible wrong numbers that coincidentally ground on short numeric
  tokens. The method needs conditioning to isolate a *certifiable* low-error
  group — realized for FUNSD-style longer values, defeated by short ones. The
  real-VLM and simulated results agree, so the boundary is a data property, not
  an extractor artifact.

## dots.ocr (VLM) — deferred to vllm serving

Status: **partially validated, not run at scale.** The model loads and
generates via `transformers==4.51.3` + `qwen_vl_utils.process_vision_info`,
but raw `transformers.generate` fights the model's custom code across
versions (`mm_token_type_ids` handling), and the intended runtime per the
model authors is **vllm serving**. A `DotsOCRAdapter` stub exists
(`verifydoc/adapters/dots_ocr.py`); wiring it to a vllm endpoint is the clean
follow-up (tracked in issue #3). It is a *third data point* (VLM vs. the two
OCR pipelines), not load-bearing for the thesis, which the two OCR extractors
above already establish on real data.

*Every number here is regenerated by the pinned configs; re-verify model
versions before the paper.*
