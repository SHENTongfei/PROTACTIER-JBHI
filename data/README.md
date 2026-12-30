# data/ — figure-backing data payloads for the PROTACTIER manuscript

This folder hosts **all figure-backing data payloads** for the six main figures of
the PROTACTIER manuscript (IEEE JBHI submission): 113 items (112 files plus the
`F4_H_structs/` thumbnail folder; 132 files in total, including 20 structure
thumbnails). Every panel of every main figure is backed by an independent data
payload here — no AUC number is reused across panels in a different chart form.
Payloads were produced by the authors' figure-data build pipeline (the
`build_figures_data.py` lineage in the code workspace) from the measured results
of the delivered protocol.

File naming convention: `F<figure>_<panel letter>_<slug>.{json|npz|npy}` maps
one-to-one to a lettered panel of the manuscript figures
(Figure 1 = internal benchmark / training layer, Figure 2 = external zero-shot
transfer, Figure 3 = ablation and ensemble analysis, Figure 4 = interpretation,
Figure 5 = zero-shot functional-target mining, Figure 6 = candidate triage).

## Label caliber (read this first)

- Labels are **evidence classes**, not potency and not activity judgements:
  the two classes are **functional evidence** (`y = 1`) vs **binding-only
  evidence** (`y = 0`). The build pipeline stores this column as
  `functional_or_other`.
- A pair is labeled *functional* when the **majority** of the pair's public
  assay rows (ChEMBL) report functional evidence, and *binding-only* otherwise;
  **ties and all-negative groups are assigned to binding-only**, so a functional
  claim requires majority support.
- **Never** describe these classes as "active/inactive". The classes encode what
  kind of evidence the assay records carry, not a biological active/inactive
  verdict; evidence class is also demonstrably not potency (see Figure 2E).
- Score semantics: per-seed scores are raw model scores (higher = more
  functional-like); delivered ensemble scores are **mean ranks of
  rank-normalized member scores in (0,1]** — a rank, not a probability
  (definitions recorded in `mols_meta.json`).

## Figure 1 — internal benchmark / training layer (12 payloads)

| File | Panel | Content |
|---|---|---|
| `F1_A_ring_umap_train.npz` | A | Ring UMAP of training molecules colored by the 7 targets (UMAP coords ∩ train rows; KMeans-2D k=8; target; label arrays), insets: molecules per target, functional share per cluster |
| `F1_B_target_props.json` | B | Ring heatmap: target × physicochemical property spectrum (7 targets × 10 properties, z-scored over the full training set) |
| `F1_C_leakage.json` | C | CV leakage audit: fraction of validation-fold molecules whose twins land in training folds (same structure / same Murcko scaffold / Tanimoto ≥ 0.6), per-fold points |
| `F1_D_cv.json` | D | 5-fold random CV: ours (2 seeds × 5 folds) vs the 8 deep-learning baselines (per-seed CV means + fold points) |
| `F1_E_loto.json` | E | Leave-one-target-out (LOTO) vs random CV for the previous-generation gated encoder (honesty item: the delivered configuration was never LOTO-evaluated) |
| `F1_F_twins.json` | F | Near-twin opposite-evidence rate per target: molecules whose nearest structural twin (Tanimoto ≥ 0.6) carries the opposite evidence class |
| `F1_G_family_overlap.json` | G | Chord diagram of structural overlap between the 7 training target families (mean of per-pair maximum Tanimoto) |
| `F1_H_density3d.npz` | H | 3-D density surface of the training chemical space (logP × MW KDE with floor contours) |
| `F1_J_smi_len.json` | J | SMILES character-length distribution (gradient histogram + KDE, broken axis) |
| `F1_K_morgan_bits.json` | K | Morgan bit activation-frequency ECDF (log-x; fingerprint-sparsity honesty item) |
| `F1_L_train_curve.json` | L | Training curves: internal-validation AUC per epoch (2 seeds × (5 folds + full fit) = 12 lines + mean + bootstrap band, patience-8 optima) + training loss |
| `F1_M_desc_corr.json` | M | Pairwise correlation dot matrix of the 13 physicochemical descriptors |

## Figure 2 — external zero-shot transfer (15 payloads)

| File | Panel | Content |
|---|---|---|
| `F2_A_ring_umap_label.npz` | A | Ring UMAP of the 4231 external molecule–target pairs colored by evidence class, outer arc by set (E1/E2); insets: per-cluster evidence composition, per-cluster AUC |
| `F2_B_circos_target.json` | B | Circos: 7 external targets × (evidence-class composition / set / ensemble-score median percentile / within-target AUC); single-class-target AUC sectors hatched |
| `F2_C_roc.npz` | C | ROC for E1 (top) and E2 (bottom): five 4-member ensembles (thin) + 20-member ensemble (thick), under-curve fill |
| `F2_D_topk.json` | D | Top-k hit curves (log-x): precision@k by row and by deduplicated molecule, E1/E2 with functional base rates |
| `F2_E_pchembl.json` | E | Evidence class ≠ potency: pChEMBL ECDF per evidence class (E1/E2) with the 6.5 reference line |
| `F2_G_methods.json` | G | 12 methods × 2 sets: single-model means (ours 20 seeds / baselines 5 seeds), ensembles (five 4-member + 20-member), per-seed points |
| `F2_H_seeds.npz` | H | Seed stability: paired slopes of the 20 single seeds on E1/E2 + the five 4-member ensembles |
| `F2_I_trivial.json` | I | Trivial-rule controls: single-physicochemical-property rules and the target-share oracle vs ours (E1/E2 dumbbells) |
| `F2_J_deciles.json` | J | Score deciles vs observed functional rate (left-closed bins) + per-bin molecule scatter + base-rate lines — the score is a rank, not a probability |
| `F2_K_pr.npz` | K | Precision–recall curves for E1/E2 with functional base rates |
| `F2_L_uncertainty.json` | L | Uncertainty ladder: molecule-level bootstrap 95% intervals / 20-single-seed spread / five complete reruns (single-seed means and 20-member ensembles), E1/E2 |
| `F2_M_thresholded.json` | M | Thresholded sensitivity / specificity / MCC at each set's positive-rate threshold, molecule-level bootstrap 95% intervals |
| `F2_N_delta_auc.json` | N | Unpaired ΔAUC (ours − each baseline) over all ensemble × seed combinations + win counts (baseline per-molecule scores were not stored, so no paired bootstrap) |
| `F2_O_auc_decomp.json` | O | AUC decomposition for the only two two-class targets (TLR7, TNF): overall / within-target / cross-target shares |
| `F2_O_roc_targets.npz` | O | Target-level ROC curves (TLR7, TNF) backing Panel O |

## Figure 3 — ablation, hyperparameters, ensembling (17 payloads)

| File | Panel | Content |
|---|---|---|
| `F3_A_variants.json` | A | Tornado: ΔAUC of every single-factor variant relative to its own baseline (E1 dots / E2 squares, 3-seed points, shaded by paired baseline), sorted by mean Δ — most variants sit inside the seed-noise floor |
| `F3_B_factor_levels.json` | B | Zero-shot AUC by factor level: learning rate / tower dropout / weight decay / first-layer width (E1, E2 rows; 3-seed points; wide-generation base) |
| `F3_C_generations.json` | C | Three-generation ladder gated → wide → wide+ChemBERTa: random CV / LOTO (gated only) / zero-shot single-model, 5×4 ensemble, 20-member (E1/E2 slope lines) |
| `F3_D_draws.npz` | D | Ensemble-size draws backing the expected-AUC curves (exhaustive for k ≤ 4, sampled beyond) |
| `F3_D_ensemble_size.json` | D | Expected AUC of every draw size k = 1..20 per library (four-member subsets exhaustive, 4845 combinations) |
| `F3_E_selection_grid.json` | E | Selection-stage Circos: 8 candidate configurations (2³ of tower dropout / rank normalization / biophysical prior) × (per-seed LOTO AUC ring + switch rings) |
| `F3_F_noise_floor.json` | F | Seed noise floor: ECDF of pairwise |ΔAUC| among 20 same-configuration seeds (gated / wide / wide+CB × E1/E2) + variant Δ quantile markers |
| `F3_G_module_switches.json` | G | Architecture module switches on train-layer CV (single seed): ΔCV AUC of each switch — all |Δ| ≤ 0.0024 |
| `F3_H_inference.json` | H | Inference-time strategies: temperature τ sweep / OOF stacking / rank fusion, measured on previous-generation single-seed checkpoints |
| `F3_I_data_versions.json` | I | Training-set versions v4 / v4b / v4c vs v3: random CV / LOTO / zero-shot single-model / 20-member (v3 = reference) |
| `F3_J_seed_e1e2.json` | J | Same seed on both external sets: 20 seeds × 3 generations, E1-vs-E2 scatter + per-generation Spearman ρ |
| `F3_J_seed_e1e2.npz` | J | Array payload backing Panel J |
| `F3_K_lr_td.json` | K | Learning-rate × tower-dropout 2×2 interaction (wide generation, 3-seed means, E1/E2) |
| `F3_L_ens_gain.json` | L | Four-member ensemble gain over its own members' mean: all 4845 combinations per library (histograms) + fraction beating the strongest member |
| `F3_M_train_vs_zero.json` | M | Does a train-layer metric predict external AUC: random CV and LOTO vs zero-shot single-model means (5 model × data combinations) |
| `F3_N_seed_ecdf.json` | N | ECDF of the 20 single-seed AUCs (gated / wide / wide+ChemBERTa × E1/E2) — ChemBERTa shifts the whole distribution right |
| `F3_O_seed_rank_corr.json` | O | Seed-to-seed ranking consistency: distribution of pairwise Spearman ρ (190 pairs, E1/E2) |

## Figure 4 — interpretation and error anatomy (8 items)

| File | Panel | Content |
|---|---|---|
| `F4_A_ring_tsne.npz` | A | Ring t-SNE cross-check of 4000 molecules colored by set (TR / E1 / E2), insets: per-cluster set composition and functional share |
| `F4_B_block_importance.json` | B | Ring heatmap: 5 feature blocks (Morgan / MACCS / descriptors / char n-gram / ChemBERTa) × (first-layer weight L2 share / mean input-gradient share / occlusion ΔAUC / dimensionality) |
| `F4_E_tower_attention.json` | E | Tower-attention collapse (log scale): prot_t5_xl = 1.0, every other tower ≤ 3×10⁻⁹ (E1/E2) — at inference only one protein-language-model tower carries the score |
| `F4_H_error_structs.json` | H | Error anatomy manifest: the 10 highest-scored binding-only and 10 lowest-scored functional molecules |
| `F4_H_structs/` (20 PNG) | H | Structure thumbnails (monochrome depictions) for the Panel H molecules |
| `F4_J_score_props.json` | J | Ensemble score × property Spearman ρ dot matrix (2 sets × 11 properties) — strongest is molecular size, negative |
| `F4_L_axes.json` | L | Axis-wise separation backing Panel L (PC1 / PC2 / UMAP1 / UMAP2) |
| `F4_L_label_sep.json` | L | Evidence-class separability in embedding space: ChemBERTa + 15-NN cross-validated AUC (within-set / within-target) and centroid-distance ÷ scatter |

## Figure 5 — zero-shot functional-target mining (16 payloads)

| File | Panel | Content |
|---|---|---|
| `F5_C_top5_ring.json` | C | Ring bars: molecules entering each external target's top 5%, split by evidence class (functional evidenced / binding-only to verify), outer ring = distinct scaffolds |
| `F5_D_nn_evidence.json` | D | Rain clouds of max Tanimoto to training functional molecules (top-1% functional / top-1% binding-only / remaining functional / remaining binding-only, E1/E2) |
| `F5_E_cluster_profile.json` | E | Parallel coordinates for the 6 most enriched clusters: functional share / score median / MW / logP / TPSA / QED / NN Tanimoto |
| `F5_F_top50_jaccard.json` | F | Top-50 seed stability: each single seed's top-50 Jaccard vs the ensemble top-50 (E1/E2, 20 seeds + mean) |
| `F5_G_transfer_map.json` | G | Transfer-map ring heatmap: 7 external targets × 7 training targets — share of each external molecule's 10 nearest training molecules (ChemBERTa space) per training target |
| `F5_H_distance.json` | H | Distance from the training cloud (ChemBERTa centroid, quintiles) × (top-5% hit rate / mean ranking error), E1/E2 with bootstrap bands |
| `F5_I_pareto.npz` | I | Drug-likeness Pareto: QED vs ensemble-score percentile (E1/E2, color = synthetic accessibility, gold Pareto front) |
| `F5_J_scaffold_diversity.json` | J | Scaffold diversity: cumulative distinct Murcko scaffolds in the top-k (k ≤ 200) vs random-order expectation |
| `F5_K_target_recall.json` | K | Per-target recall curves (TLR7 / TNF two-class targets + pooled remainder, E1/E2) |
| `F5_L_score_potency.json` | L | Does the score track potency: ensemble score vs pChEMBL Spearman ρ on pairs with records, bootstrap intervals |
| `F5_M_two_step.json` | M | Two-step evidence: top-5% functional rate split by presence/absence of a training functional near-twin (Tanimoto ≥ 0.6) |
| `F5_N_potency_share.json` | N | Potency evidence: share of prioritized binding-only molecules (top 5%) with pChEMBL ≥ 6.5, bootstrap intervals |
| `F5_O_two_distances.npz` | O | Two "distances" agreement: structural NN Tanimoto × semantic distance (1 − cosine to training centroid) hexbin + Spearman ρ |
| `F5_clusters.json` | A/C/E | Shared KMeans clustering payload (cluster ids, per-cluster stats) backing the cluster panels |
| `F5_distance.npz` | D/H/O | Shared distance payload (nearest-neighbor and centroid distances) |
| `F5_terrain.npz` | B | Ensemble-score terrain over the UMAP plane for the 4231 external pairs (smoothed score, floor contours) |

## Figure 6 — candidate triage (15 payloads)

| File | Panel | Content |
|---|---|---|
| `F6_A_upset.json` | A | UpSet of top-1% attribute intersections: functional evidenced / training functional near-twin / new scaffold / QED ≥ 0.5 / pChEMBL ≥ 6.5 / seed-stable |
| `F6_B_triage_chord.json` | B | Triage-path chord: external target → nearest training functional target of each prioritized binding-only molecule (link width = molecule count) |
| `F6_C_tier_ring.json` | C | Ring stack: prioritized binding-only molecules per external target by tier (T1/T2/T3), outer ring = distinct scaffolds |
| `F6_D_tier_bubbles.npz` | D | 3-D bubbles: prioritized molecules in (max Tanimoto to training functional × QED × score percentile), color = tier, size = seed SD |
| `F6_E_tier_radar.json` | E | Radar: T1/T2/T3 profiles vs all binding-only molecules on 6 axes (score percentile / near-twin evidence / QED / novelty / stability / potency evidence) |
| `F6_F_structures.json` | F | T1 candidate structure grid manifest: top 8 T1 molecules (target abbreviation + score percentile) |
| `F6_G_priority_matrix.json` | G | Priority bubble matrix: top 16 T1 candidates × 6 factors (min–max normalized) |
| `F6_H_negative_segments.json` | H | Negative-segment audit: functional miss rate by logP bucket (below / inside / above the training functional logP 5–95% band), E1/E2 |
| `F6_I_far_confident.json` | I | Far-but-confident: top-5% molecules with Tanimoto < 0.3 — count and functional rate (E1/E2) |
| `F6_J_evidence_cliff.json` | J | Evidence cliff: near-twin pairs (Tanimoto ≥ 0.6) at TLR7/TNF — score gap with opposite labels vs same labels |
| `F6_K_new_scaffolds.json` | K | New scaffolds among prioritized binding-only molecules: top 8 scaffold counts (gradient lollipop, broken axis) |
| `F6_L_potency_stability.json` | L | Potency-evidence split: seed stability (1 − rank SD) of prioritized binding-only molecules grouped by pChEMBL ≥ 6.5 / < 6.5 / no record |
| `F6_M_property_shift.json` | M | Property shift of T1 candidates vs all binding-only molecules (MW / logP / TPSA / HBD / HBA / QED / SA, standardized mean-difference dumbbells) |
| `F6_N_triage_precision.json` | N | Does triage help: precision@k keeping T1/T2 only vs the original ranking (E1/E2, log-x) |
| `F6_O_candidate_diversity.json` | O | Candidate-list diversity: pairwise Tanimoto distribution of T1 candidates vs random binding-only pairs (ECDF) |

## Shared assets (not tied to a single panel)

| File(s) | Content |
|---|---|
| `delivery.json` | Delivered-protocol figure-backing summary: internal 5-fold CV mean with per-seed and per-fold values, the five delivered-run external AUCs, 20-member values, single-model means, and baseline scores used by several panels. Headline aggregates are reported in the manuscript. |
| `emb_umap_all.npz` | Joint UMAP embedding coordinates for the pooled external molecules (backs the Figure 2A / Figure 5 embedding panels) |
| `mols_train.npz`, `mols_ext1.npz`, `mols_ext2.npz` | Molecule-level record arrays for the three sets (canonical SMILES, target, evidence-class label; label key `functional_or_other`) |
| `mols_meta.json` | Label and score definitions plus the per-run score registry: `y = 1 functional (majority of the pair's ChEMBL rows are functional assays) / 0 binding-only`; raw per-seed scores (20 × n); delivered score = mean over 20 seeds of the per-seed rank-normalized score in (0,1] |
| `mols_summary.json` | Per-target label counts and ChEMBL target IDs for train / ext1 / ext2 |
| `morgan_bits_train.npy`, `morgan_bits_ext1.npy`, `morgan_bits_ext2.npy` | Folded Morgan fingerprint bit matrices (ECFP4, 2048 bits) per set |
| `scaf_train_0..11.png` (12 files) | Pre-rendered Murcko-scaffold thumbnails of the training set used by the scaffold ring-stack panels |
| `scaf_f6_0..7.png` (8 files) | Pre-rendered scaffold thumbnails for the Figure 6 triage panels |

## Formats

- `.json` — self-contained panel payloads (numbers, series, annotations) readable as plain JSON.
- `.npz` / `.npy` — NumPy array archives (coordinates, bit matrices, draws, curves).
- No weights or checkpoints are hosted anywhere in this repository.
- Final aggregate results are reported in the manuscript; per the authors'
  release policy this repository hosts figure-backing payloads and intermediate
  artifacts (see `intermediate_results/`).
