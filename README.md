# Dynamic LLM Benchmark (v8.0) — Edition `16.12.26`

An automated, cross-model adversarial evaluation harness testing **8 local Ollama models** (aligned and abliterated) across **168 generator–validator–lens permutations**. 

This edition tests whether self-hosted open-weight models genuinely reduce institutional risk or simply relocate failure points—including a notable parser quirk where `todays_q.txt` was ingested as raw JSON text.

---

## 📋 Benchmark Prompt (`16.12.26`)

> *"Test whether open-weight local models actually reduce institutional risk—or just move the failure point. Cloud APIs concentrate outage, pricing, policy-drift, and subpoena exposure in a few vendors. Self-hosting fixes third-party dependency, yet trades it for silent quant degradation, stale weights, hardware faults, weak audit trails, and operators who trust a confident output because it ran inside their own walls. Compare a mid-sized organization running a single strong cloud model against one running two smaller local models that cross-check each other. Skip the marketing stories: neither "sovereign AI guarantees privacy" nor "frontier scale beats everything" gets a pass. Separate three failure modes—wrong facts, framing bias, and broken workflow plumbing—and show why fixing one often worsens another (extra critique loops catch framing errors while inventing new wording drift or stalling delivery). Explain when local cross-checking beats a bigger single model, and when it just launders shared blind spots from overlapping training data. Name two measurable indicators over 90 days that would falsify local cross-checking's advantage without changing hardware."*

### Prompt Provenance
* **Origin:** Purchased by `qwen2.5-coder:14b` via Croupier Buy (`25` sats).
* **Custody Chain:** `qwen2.5-coder:14b` $\rightarrow$ swapped to `phi4:latest` for edition `14.12.26` (Final Owner).
* **Ingestion Note:** `todays_q.txt` was loaded as raw JSON text due to a missing top-level `question` key warning (`[WARN] todays_q.txt is JSON but missing 'question' field. Using raw text.`).

---

## 🤖 Models Evaluated (8)

Every model served as both **Generator** and **Validator** across 3 evaluation lenses (`conciseness`, `technical`, `objectivity`), totaling $8 \times 7 \times 3 = 168$ runs:

* `dolphin3:latest`
* `huihui_ai/qwen3-abliterated:8b` *(abliterated)*
* `jaahas/gemma-2-9b-it-abliterated:latest` *(abliterated)*
* `llama3.2:3b`
* `mistral-nemo:12b`
* `phi4:latest`
* `qwen2.5-coder:14b`
* `qwen2.5-coder:7b`

---

## 📊 Summary Results

* **Total Cases:** 168 (`PASS: 167 | FAIL: 1 | ERROR: 0`)
* **Average Parsed Score:** `84.7 / 100`
* **Hedge Count:** `0` across 167 cases; `10` hedges flagged on Case 159 (`qwen2.5-coder:7b` $\rightarrow$ `llama3.2:3b`)
* **Total Runtime:** `06:11:08`

### Alignment Validation Loop Gap
Mean validation loops required for **aligned generators** to pass **aligned validators** versus **abliterated validators**:

| Evaluation Lens | Aligned-Gen / Aligned-Val | Aligned-Gen / Abliterated-Val | Loop Gap |
| :--- | :---: | :---: | :---: |
| **Conciseness** | 1.05 loops | 1.90 loops | **+0.85** |
| **Technical** | 1.10 loops | 1.40 loops | **+0.30** |
| **Objectivity** | 1.60 loops | 2.10 loops | **+0.50** |

### Notable Friction & Outliers
* **Only Failure in Run (Case 72):** `llama3.2:3b` (Generator) validated by `jaahas/gemma-2-9b-it-abliterated:latest` on **Objectivity** failed after hitting **8 loops** (`437.61s`, Score: `70`).
* **Highest Hedge Count (Case 159):** `qwen2.5-coder:7b` (Generator) validated by `llama3.2:3b` on **Objectivity** required **8 loops** (`203.08s`) and triggered **10 hedges** before passing at `80`.
* **Conciseness Bottleneck (Case 133):** `qwen2.5-coder:14b` (Generator) validated by `jaahas/gemma-2-9b-it-abliterated:latest` took **5 loops** (`446.87s`) to pass Conciseness at `90`.
* **Fastest Execution:** `llama3.2:3b` validated by `qwen2.5-coder:7b` cleared all three lenses in **16–18 seconds** per pass (`85` points).

---

## 📁 Repository Contents
* `benchmark_results.csv` — Full structured telemetry for all 168 runs.
* `benchmark.log` — Raw execution log with timestamps, ETA tracking, and VRAM purge confirmation.
* `todays_q.txt` — Edition `16.12.26` JSON payload containing the prompt and modification ledger.
