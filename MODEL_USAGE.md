# MODEL_USAGE.md — PROTACTIER model and usage guide

Model-card style guide for **PROTACTIER** (PROTein ACTivity TIERing), the model
delivered in the manuscript *"PROTACTIER: Fusing Protein- and
Molecule-Language-Model Towers for Target Classification and Zero-Shot
Functional Target Mining"* (IEEE JBHI submission). Everything below is taken
from the manuscript's Methods and the delivered configuration; nothing is
invented. **Citation: cite the manuscript.**

---

## 1. What PROTACTIER is

PROTACTIER is a **wide multi-tower encoder** that couples few-shot multi-target
functional-evidence classification with **zero-shot functional-target mining**,
delivered at the ensemble level.

- **Protein side** — one tower per pretrained protein language model,
  mean-pooled over residues (special tokens removed; sequences beyond a model
  window are split into chunks of at most 1022 residues whose pooled vectors
  are averaged, so target length never gates the encoder). The delivered
  encoder carries **ten pretrained towers**: five ESM-2 variants (8M–3B),
  ProtBERT, **ProtT5-XL**, and ProtGPT2, plus two newer-generation models,
  ESM-C 600M and ESM-3 (small configuration). The internal-benchmark layer
  runs an eight-tower subset without the two newest-generation models; both
  layers share identical fusion, objective, and delivery code, and the tower
  register is their single declared difference. Every tower is frozen at
  pre-training; only projections, fusion, and the head train.
- **Molecule side** — four deterministic RDKit blocks from the canonical SMILES
  (ECFP4 folded to 2048 bits; 167 MACCS keys; 13 physicochemical descriptors
  under a signed log transform; L2-normalized character 2/3/4-gram hash block,
  2048 dimensions) concatenated with the mean-pooled last-hidden-state
  embedding of **ChemBERTa-zinc-base-v1** (a 77M-parameter RoBERTa model
  pre-trained on the ZINC corpus; **768-dimensional** block; inputs truncated
  at 256 tokens). Delivered block widths: 2048 + 167 + 13 + 2048 + 768.
- **Fusion** — a **learned tower attention**: each tower vector is projected to
  width 128 and per-sample softmax weights over the projected towers combine
  them into one protein vector; the molecular path is a wide linear projection
  of the concatenated blocks to width 512; **one shared head scores the pair**.
  Richer interaction modules (an explicit cross-modal feature pair, a
  cross-attention block with molecules querying proteins, and a **rank-16
  antisymmetric low-rank bilinear interaction**) were implemented and ablated;
  removing any single module moves cross-validation AUC by at most 0.0024, and
  **the delivered configuration retains attention fusion with those modules
  disabled**.
- **Training objective** — class-weighted binary cross-entropy (positive
  weight rescaled per batch to the observed negative-to-positive ratio, with an
  all-negative-batch guard), **sharpness-aware minimization (SAM)**, and
  **tower dropout** that zeroes the entire tower modality of a sample.
- **Delivery** — an ensemble protocol: **twenty full-fit members** are trained
  independently (identical except for the random seed); each member's scores
  are rank-normalized; a **fixed-seed permutation splits them into five
  disjoint four-member groups (5 × 4)**; each delivered run scores a library
  with the **mean rank of its four members**. The grouping ships as part of the
  delivered artifact, not as a reporting choice.

## 2. Environment and dependencies

No `requirements.txt` ships in the code workspace; the following is **inferred
from the imports** of the training / evaluation scripts:

- Python 3.11 (the workspace's bytecode is CPython 3.11)
- PyTorch (CUDA GPU required in practice — every PLM-tower embedding harvest and
  training run takes a serial GPU lock)
- Hugging Face `transformers` — `T5EncoderModel` / `T5Tokenizer` (ProtT5-XL),
  `BertModel` / `BertTokenizer` (ProtBERT), `AutoModelForCausalLM` /
  `AutoTokenizer` (ProtGPT2), `AutoModel` / `EsmTokenizer` (ESM-2 family),
  ChemBERTa encoders
- RDKit (fingerprints, MACCS keys, descriptors, scaffold and structure
  depictions)
- NumPy, scikit-learn (metrics, decompositions), SciPy (statistics), psutil
  (host telemetry)

Weights of all pretrained towers are pulled from their public Hugging Face
checkpoints; **no model weights or checkpoints are redistributed in this
repository**.

## 3. Input / output format

- **Input** — one pair: a molecule as a **canonical SMILES string** + a target
  as an **amino-acid sequence**. Target identity enters the encoder only
  through the pretrained tower embeddings of the target sequence.
- **Output** — one **pair evidence score** per pair. Per-seed scores are raw
  model scores (higher = more functional-like); the delivered ensemble score is
  the **mean over members of the per-seed rank-normalized score in (0,1]**.
- **How to read the score** — it is a **rank, not a probability** (Figure 2J);
  it separates functional-evidence from binding-only evidence classes, and it
  is **not potency** — evidence class demonstrably differs from pChEMBL potency
  (Figure 2E), and the score correlates negatively with molecular weight
  (Spearman −0.42 / −0.65 on the two external sets), so ranked lists should be
  read jointly with the stratification panels delivered in `data/`.
- **Label caliber** — labels are **evidence classes** (`functional_or_other` =
  1 functional vs `binding_only` = 0): a pair is functional when the majority
  of its public assay rows report functional evidence; ties and all-negative
  groups go to binding-only. **Never phrase these classes as
  active/inactive.**

## 4. Delivered configuration

Values below are the **delivered configuration** as stated in the manuscript's
Methods (the machine-readable source cfg `final_main_v3.json` is deliberately
**not hosted** in this repository per the authors' release policy; the values
here are cross-checked against the manuscript text):

| Setting | Delivered value |
|---|---|
| Optimizer | AdamW |
| Learning rate | 8e-4 |
| Weight decay | 1e-3 |
| Epochs | 40 (early stopping) |
| Early-stopping patience | 8 (monitors the internal validation split) |
| Batching | Dynamic, capped at **512 rows per step** |
| SAM ρ | 0.05 (retained by architecture selection) |
| Tower dropout (delivered) | **0.7** |
| Fusion / head | Learned tower attention (width-128 tower projections) + shared head; interaction modules disabled |
| Delivery | 20 seeds → five disjoint 4-member ensembles, mean-rank scoring |

## 5. Two caliber disciplines (never mix)

1. **Label caliber** — the task is *functional-evidence vs binding-only
   evidence* classification. The classes encode what kind of evidence the
   assay records carry (majority vote, ties → binding-only). They are **not**
   active/inactive calls and **not** potency bands.
2. **Configuration caliber** — the **selection-stage default is tower dropout
   0.5 with weight decay 1e-4**, while the **delivered configuration is tower
   dropout 0.7 with weight decay 1e-3**. Baseline comparisons and ablation
   panels quote these as **two separate calibers, never blended**; every
   cross-panel comparison is like-for-like within one caliber. When citing
   numbers from `data/` or `intermediate_results/`, check which caliber the
   payload belongs to before comparing.

## 6. Zero-shot protocol

External evaluation is **strictly zero-shot** for PROTACTIER and every
baseline:

- **No anchors** — the external gate was re-locked to k = 0 (anchored-deployment
  curves are demoted to supplementary analysis) by a pre-declared amendment;
- **No adaptation layer**;
- **No target-specific refitting** — the same fitted model ranks unlabeled
  external libraries with no target-specific training;
- **No externally chosen threshold** — no threshold and no hyperparameter is
  chosen on any external set; all adaptation and hyperparameter choices were
  frozen before any main-model external result was inspected.

## 7. Reproduction route (entry points)

This repository hosts data and intermediate artifacts; the code files below
live in the authors' code workspace and are **not redistributed here**. Their
entry points, for reference:

**Main pipeline (`code/`)**

| Script | Role | Entry |
|---|---|---|
| `embed_targets.py` | Harvest whitelisted PLM tower embeddings for target sequences | `__main__` |
| `build_train_v3.py` | Build the training benchmark (chemokine-GPCR rows + five new families, label-stratified caps) | `__main__` |
| `experiments.py` | Main experiment orchestrator: phases A config selection, B switch ablation, C prune, D final CV, E external protocol, F paired DeLong + Holm, G PERF-GATE | `python experiments.py --phase select\|ablate\|final\|external\|gate` |
| `experiments2.py` | Iteration-1 experiment variant | `__main__` |
| `main_model.py` | Model definition (the innovation carrier; each switch = one ablation row) | imported |
| `protocol.py` | Evaluation protocol, locked before any held-out look | imported |
| `baselines.py` / `baselines_zs.py` | The 8 deep baselines (budget-equal) and their zero-shot external evaluation | `__main__` |
| `stats_gate.py` / `gate_build.py` | Statistics + PERF-GATE (locked) and the gate builder | `__main__` |
| `census.py` | Read-only workspace census (`python census.py [--json]`) | `__main__` |

**Diagnostics and figure/ablation builders (`code/diag/`)**

| Script | Role |
|---|---|
| `diag/build_figures_data.py` | Builds the figure-panel data pack (one independent payload per panel → `data/`) |
| `diag/build_ablation_data.py` | Builds the ablation pack C01–C15 (→ `intermediate_results/ablation_data/`) |
| `diag/seed_ens.py`, `seed_ens_v4c.py`, `seed_ens_wd.py` | Seed-ensemble gain curves (k = 1..20, member subsets) |
| `diag/final_wide.py` | Train-layer proof for the delivered wide + td0.7 + wd1e-3 config (5-fold CV × 2 seeds) |
| `diag/wide_*.py` (grid / ext / combo / reweight / formal…) | Wide-path hyperparameter grids and external runs |
| `diag/chemberta_feat.py`, `chemberta_formal.py`, `chemberta_ens.py` | ChemBERTa block features, formal runs, ensembling |
| `diag/oof_stack.py`, `rank_fusion.py`, `tau_inference.py`, `two_stage.py` | Inference-time strategy diagnostics |
| `diag/mining_fig1.py`, `mining_fig2.py` | Mining panels |

Their measured outputs at the intermediate stage are hosted in
`intermediate_results/` (selection grids, ensemble curves, uncertainty
analyses, run logs); final aggregate results are reported in the manuscript,
and per the authors' release policy this repository hosts intermediate
artifacts.

---

*Citation: cite the manuscript (IEEE JBHI submission). Figure-backing data are
in `data/` (see `data/README.md`); intermediate artifacts in
`intermediate_results/`; the supplementary document in `supplementary/`.*
