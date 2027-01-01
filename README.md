# PROTACTIER — IEEE JBHI submission artifacts

**PROTACTIER: Fusing Protein and Molecular Language Model Towers for Target
Classification and Zero-Shot Functional Target Mining**

PROTACTIER (PROTein ACTivity TIERing) is a wide multi-tower encoder that pairs
a protein-language-model tower side (ten pretrained towers, including
ProtT5-XL and ESM-C 600M) with a molecular feature path of four deterministic
RDKit blocks plus a ChemBERTa-zinc-base-v1 (768-d) language-model block, fused
by learned tower attention, and delivered as five disjoint four-member seed
ensembles over twenty random seeds; one pipeline couples few-shot multi-target
functional-evidence classification with zero-shot functional-target mining of
unlabeled screening libraries.

This repository hosts the **review accompaniment materials** of the IEEE JBHI
submission: the figure-backing data payloads, the model usage guide, the
intermediate results of the campaign, and the supplementary document. No model
weights or checkpoints are hosted here. **Citation: cite the manuscript.**

## Repository layout

| Path | Content |
|---|---|
| [`MODEL_USAGE.md`](MODEL_USAGE.md) | Model-card style usage guide: what PROTACTIER is, environment and dependencies, input/output format, the delivered configuration table, the two caliber disciplines, the zero-shot protocol, and the reproduction route (entry points) |
| [`data/`](data/README.md) | Figure-backing data payloads for all six main figures (113 items: one independent payload per panel, npz/json, plus shared molecule/scaffold assets) with a full data dictionary in `data/README.md` |
| [`intermediate_results/`](intermediate_results/README.md) | Intermediate artifacts: v3 campaign logs (`logs_v3/`), the ablation pack (`ablation_data/`, C01–C15), and diagnostics payloads (`diag/`); exclusion record in `intermediate_results/MISSING.md` |
| [`supplementary/`](supplementary/) | The manuscript's supplementary material (`supplementary.pdf` with its `supplementary.tex` source) |

## Relationship to the manuscript

The three statements below are the canonical artifact declarations intended to
be referenced from the manuscript.

### Code Availability

PROTACTIER's training, evaluation, ablation, and mining entry points are
documented in [`MODEL_USAGE.md`](MODEL_USAGE.md) §7 (Reproduction route),
covering the main pipeline scripts (`embed_targets.py`, `build_train_v3.py`,
`experiments.py`, `baselines.py`, `protocol.py`, `stats_gate.py` and the
diagnostic builders under `code/diag/`). The source files themselves reside in
the authors' code workspace and are not redistributed in this repository; per
the authors' release policy this repository hosts materials, data, and
intermediate artifacts. Final aggregate results are reported in the manuscript.

### Data Availability

All figure-backing data of the manuscript are publicly hosted in this
repository under [`data/`](data/README.md) — 113 items covering every lettered
panel of Figures 1–6 as independent payloads (NumPy `.npz`/`.npy` arrays and
JSON records), together with the shared molecule, fingerprint, scaffold, and
delivery assets, and a data dictionary in `data/README.md`. Labels throughout
are **evidence classes** — functional evidence vs binding-only evidence,
assigned by majority vote over public assay records with ties assigned to
binding-only (encoded as the `functional_or_other` field) — and are never
active/inactive judgments; evidence class is distinct from pChEMBL potency.
The measured intermediate artifacts (campaign logs, ablation pack C01–C15,
diagnostics payloads) are hosted under
[`intermediate_results/`](intermediate_results/README.md); the source data
derive from ChEMBL. Final aggregate results are reported in the manuscript;
per the authors' release policy this repository hosts intermediate artifacts,
and the deliberately excluded files are itemized in
[`intermediate_results/MISSING.md`](intermediate_results/MISSING.md).

### Supplementary location

The manuscript's supplementary material is hosted in this repository at
[`supplementary/`](supplementary/) — `supplementary.pdf` (compiled) together
with its `supplementary.tex` LaTeX source — and can be cited from the
manuscript as the persistent public download location for the Supplementary
Information (per-target tower register Table S1, tokenization boundary Table
S2, and the trivial-rule comparison Table S3 among other supplementary
sections).

## Provenance and license note

All payloads here are measured outputs of the delivered PROTACTIER protocol
described in the manuscript; nothing is synthesized or hand-edited. Source
data derive from ChEMBL public assay records. Weights of the pretrained
towers referenced by the model (ESM-2, ProtBERT, ProtT5-XL, ProtGPT2, ESM-C,
ESM-3, ChemBERTa-zinc-base-v1) remain under their original upstream licenses
and are not redistributed here.

**Citation: cite the manuscript** — *PROTACTIER: Fusing Protein and
Molecular Language Model Towers for Target Classification and Zero-Shot
Functional Target Mining* (IEEE Journal of Biomedical and Health Informatics,
under review).
