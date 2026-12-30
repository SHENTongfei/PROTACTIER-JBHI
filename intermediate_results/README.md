# intermediate_results/ — intermediate artifacts of the PROTACTIER campaign

Measured intermediate artifacts of the PROTACTIER v3 campaign: run logs, the
ablation pack, and the diagnostics payloads produced by the `code/diag/`
utilities. **Final aggregate results are reported in the manuscript; per the
authors' release policy this repository hosts intermediate artifacts** — the
final-delivery summaries (`final_main_v3.json`, `PERF_GATE*.json`, and the
other final aggregates) are deliberately not hosted; see
[MISSING.md](MISSING.md) for the complete exclusion record.

- `logs_v3/` — campaign logs: `EVENTS.txt` (process events),
  `master_v3_{baselines,external,final,gate,select,zs}.log` (per-phase master
  logs), `monitor.txt` (status console), and `protect/` (watchdog telemetry:
  guard / monitor / sentinel / watchdog / console logs, `census.json`,
  `gpu.json`, `launch_env.json`, `master_state.json`).
- `ablation_data/` — one file per ablation axis, `C01_molecule_encoder.json`
  … `C15_inference_fusion.json`, plus `manifest.json` mapping every axis to
  its variants and the source file each value was measured from.
- `diag/` — diagnostics payloads `diag_*.json` (seed-ensemble gain curves,
  wide-path grids, tower-dropout ladders, ChemBERTa ensemble, OOF stacking,
  rank fusion, temperature-τ inference, two-stage, module switches) plus
  `diag_chemberta_ens_v3_scores.npz` (raw 20 × n per-seed scores on both
  external sets — the score-level source behind the ensemble analyses).

Label caliber throughout: **functional vs binding-only evidence classes**
(majority vote over assay rows, ties → binding-only) — never active/inactive.
Configuration caliber: selection default (tower dropout 0.5, weight decay
1e-4) vs delivered configuration (tower dropout 0.7, weight decay 1e-3) are
two separate calibers; check `MODEL_USAGE.md` §5 before comparing numbers.
