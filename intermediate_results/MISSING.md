# MISSING.md — what was deliberately not hosted in `intermediate_results/`

This file records everything that was considered for `intermediate_results/`
and excluded, with the reason. Nothing was excluded silently.

## Size rule (>50 MB per file)

**No file exceeded the 50 MB single-file limit.** The largest files across the
hosted sources are:

| File | Size | Status |
|---|---|---|
| `logs_v3/protect/p_nteb_console.log` | 34 MB | hosted |
| `logs_v3/master_v3_baselines.log` | 18 MB | hosted |
| `logs_v3/protect/p_monitor.log` | 2.5 MB | hosted |

So the size rule removed nothing.

## Excluded by the no-weights rule

| Source file | Size | Reason |
|---|---|---|
| `results/diag_tau_seed0.pt` | 8.2 MB | model checkpoint/weights (temperature-scaling diagnostic, seed 0) — weights and checkpoints are excluded globally and are never hosted in this repository |

## Excluded final aggregate files (results/ not hosted)

Final aggregate results are reported in the manuscript; per the authors'
release policy this repository hosts **intermediate artifacts**. The following
final-delivery / aggregate families from the `results/` workspace were
therefore **not** hosted:

- `final_main.json`, `final_main_v2.json`, `final_main_v3.json`,
  `final_main_v3_prev_gated.json`, `final_main_v4.json`, `final_main_v4b.json`
  — final delivered-configuration summaries
  (`final_main_v3.json` is the delivered cfg + train-layer source; its
  configuration values are restated, and cross-checked against the manuscript,
  in `MODEL_USAGE.md` §4)
- `PERF_GATE.json`, `PERF_GATE_v3.json` — final performance-gate verdicts
- `external_main*.json` (all variants) — final external/zero-shot delivery
  summaries
- `selection*.json` — selection-stage locked configuration records
- `ablation.json`, `ext_grid_v2.json`, `loss_grid_v2.json`,
  `protocol_lock.json`, `embed_telemetry.jsonl` — locked/aggregate protocol
  records
- `baselines/`, `baselines_v3/`, `baselines_v3_prev_guard/`,
  `PIPELINE_NEEDS_ATTENTION*` — final baseline summary directories and
  pipeline flags

## Not copied (out of scope by content type)

- `code/diag/__pycache__/` — bytecode caches are excluded globally.
- Source trees (`code/`, `code/diag/*.py|*.sh`) — scripts, not results; the
  repository hosts data and intermediate artifacts only (see `MODEL_USAGE.md`
  §7 for the entry-point reference).

## Hosted inventory (what IS here)

| Path | Files | Content |
|---|---|---|
| `logs_v3/` | 42 | v3 campaign run logs (`EVENTS.txt`, `master_v3_{baselines,external,final,gate,select,zs}.log`, `monitor.txt`) and the `protect/` watchdog telemetry (guard/monitor/sentinel/watchdog/console logs, `census.json`, `gpu.json`, `launch_env.json`, `master_state.json`) |
| `ablation_data/` | 16 | Ablation pack C01–C15 + `manifest.json` (one ablation axis per file, every variant entry carries its source file) |
| `diag/` | 22 | Diagnostics intermediates: 21 `diag_*.json` payloads (seed-ensemble gain curves, wide grids, tower-dropout ladders, ChemBERTa ensemble, OOF stacking, rank fusion, τ inference, two-stage, module switches) + `diag_chemberta_ens_v3_scores.npz` (raw 20 × n per-seed scores for both external sets) |
