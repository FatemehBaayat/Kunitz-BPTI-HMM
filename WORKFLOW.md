# Workflow — Kunitz/BPTI Profile HMM

> **Project goal:** Build a structure-guided profile Hidden Markov Model (HMM) for detecting the Kunitz/BPTI protease inhibitor domain (Pfam **PF00014**) and evaluate its predictions on reviewed UniProtKB/Swiss-Prot sequences.

This document describes the workflow implemented in the final Jupyter notebook. It distinguishes **multiple structural alignment with mTM-align** from **pairwise structural quality control with TM-align**, and reports the final dataset sizes and evaluation results. See [README.md](README.md) for the project overview and main findings.

## Workflow at a glance

```text
RCSB PDB search (135 entries)
       ↓
PF00014 annotation, chain-ID and sequence validation
       ↓
233 validated PDB:chain sequences
       ↓
MMseqs2 clustering (90% identity / 90% coverage)
       ↓
14 representative chains
       ↓
mTM-align multiple structural alignment
       ↓
TM-align pairwise structural QC (91 comparisons)
       ↓
14 structures retained; final alignment: 93 columns
       ↓
Gap-based alignment trimming: 56 columns
       ↓
HMMER hmmbuild: 56 match states
       ↓
Swiss-Prot benchmarks + removal of training-like positives
       ↓
hmmsearch, E-value parsing and no-hit handling
       ↓
Threshold optimization, final metrics and error analysis
       ↓
Repeated two-fold cross-validation of threshold selection
       ↓
Custom HMM versus curated Pfam sequence-logo comparison
```

## Contents

### Stage 1 — Structure-Based Dataset Preparation
1. [PDB Structure Retrieval](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#1-pdb-structure-retrieval)
2. [Chain-Level Sequence Extraction and Validation](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#2-chain-level-sequence-extraction-and-validation)
3. [Length-Based Filtering](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#3-length-based-filtering)
4. [Sequence Clustering with MMseqs2](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#4-sequence-clustering-with-mmseqs2)
5. [Representative Structure Selection](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#5-representative-structure-selection)
6. [PDB Chain Extraction](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#6-pdb-chain-extraction)

### Stage 2 — Structural Alignment and HMM Construction
7. [Multiple Structural Alignment](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#7-multiple-structural-alignment)
8. [Pairwise Structural Quality Control](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#8-pairwise-structural-quality-control)
9. [Structural Outlier Decision and Final Alignment](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#9-structural-outlier-decision-and-final-alignment)
10. [Profile HMM Construction](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#10-profile-hmm-construction)
11. [HMM Profile Inspection](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#11-hmm-profile-inspection)
12. [HMM Logo Comparison](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#12-hmm-logo-comparison)

### Stage 3 — Swiss-Prot Benchmarking
13. [Swiss-Prot Benchmark Datasets](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#13-swiss-prot-benchmark-datasets)
14. [Removal of Training-Like Positives](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#14-removal-of-training-like-positives)
15. [Hard Negative Benchmark Construction](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#15-hard-negative-benchmark-construction)
16. [HMM Search and E-value Extraction](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#16-hmm-search-and-e-value-extraction)
17. [No-Hit Handling](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#17-no-hit-handling)

### Stage 4 — Model Evaluation
18. [Threshold Optimization](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#18-threshold-optimization)
19. [Performance Evaluation and Confusion Matrix](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#19-performance-evaluation-and-confusion-matrix)
20. [Repeated Cross-Validation of Threshold Selection](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#20-repeated-cross-validation-of-threshold-selection)
21. [False Positive and False Negative Analysis](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#21-false-positive-and-false-negative-analysis)

### Stage 5 — Biological Interpretation
22. [Final Interpretation and Limitations](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#22-final-interpretation-and-limitations)

---

### Additional Information
- [Generated Files and Execution Notes](https://github.com/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/WORKFLOW.md#generated-files-and-execution-notes)

---

## Stage 1 — Structure-based dataset preparation

### 1. PDB structure retrieval

Experimentally resolved Kunitz/BPTI-related structures were selected from the **RCSB Protein Data Bank** using the following search criteria:

| Criterion | Value |
|---|---|
| Pfam annotation | `PF00014` |
| Experimental resolution | ≤ 3.5 Å |
| Polymer-entity sequence length | 45–80 amino acids |

The initial search returned **135 PDB entries**. The tabular PDB report (`pdb_report.csv`) was used as the starting point for the subsequent validation step. The PDB entry count is not the same as the number of protein chains.

### 2. Chain-level sequence extraction and validation

The PDB report was processed in Python. Because a PDB entry may include multiple polymer entities or chains, the workflow did not treat each entry as a single domain sequence.

For each candidate entry, the **RCSB API** was queried to check the PF00014 annotation, retrieve the canonical polymer-entity sequence and obtain the correct **author chain identifiers** (`auth_asym_ids`). Duplicate PDB:chain records and unsupported chain identifiers were excluded. The resulting validated records were written in FASTA format using `PDB_ID:chain_ID` identifiers.

**Result:** **233 validated PDB:chain sequences**, saved in `pdb_seqs.txt`.

### 3. Length-based filtering

The 45–80-residue length criterion was applied during sequence validation to focus on short Kunitz/BPTI-like domain chains and avoid including clearly unrelated or much longer chains. This filter, together with PF00014 annotation checks and deduplication, produced the 233-chain dataset used for clustering.

### 4. Sequence clustering with MMseqs2

To reduce sequence redundancy while retaining structural diversity, three MMseqs2 identity/coverage settings were compared:

| Minimum sequence identity | Coverage | Representatives |
|---:|---:|---:|
| 80% | 80% | 11 |
| **90%** | **90%** | **14** |
| 95% | 95% | 20 |

The **90% identity / 90% coverage** setting was selected:

```bash
mmseqs easy-cluster pdb_seqs.txt pdb_cluster_90 tmp90 \
  --min-seq-id 0.9 -c 0.9 --cov-mode 1
```

The selected 14 representative sequences were saved as `pdb_cluster_rep_seq.fasta` for the downstream workflow. Selection of the 90% result was checked against the expected representative count.

### 5. Representative structure selection

PDB and chain identifiers were extracted from the representative FASTA headers and deduplicated. **Fourteen** representative `PDB_ID:chain_ID` pairs were written to `pdb_id.rep`.

### 6. PDB chain extraction

The selected PDB structures were downloaded into `pdbs/`. The corresponding single chains were extracted from PDB `ATOM` records using the fixed-column **chain identifier at column 22** (`line[21]` in Python). Extracted chain sequences were checked against their reference sequences before the chain files were retained in `chains/`.

The paths of the resulting **14 single-chain structure files** were written, one per line, to `chains_list.txt` for structural alignment.

---

## Stage 2 — Structural alignment and HMM construction

### 7. Multiple structural alignment

**mTM-align** was used to align the representative protein structures and obtain a structure-guided multiple sequence alignment. The initial result was saved as `alignment.fasta`. The alignment was then examined for sequence length, gap fraction and cysteine content before the pairwise structural analysis.

### 8. Pairwise structural quality control

**TM-align**, a separate pairwise structure-alignment tool, was run on every unordered pair of the 14 representative structures:

**14 × 13 / 2 = 91 pairwise comparisons.**

Pairwise **RMSD** and **TM-score** values were parsed into matrices. The workflow generated heatmaps and plots of each structure's mean RMSD and mean TM-score. A structural representative met the primary exclusion criterion if either:

- its **mean TM-score was ≤ 0.5**, or
- its **mean RMSD was ≥ 2.0 Å**.

An additional IQR-based analysis was used to flag potential, less extreme outliers for inspection; it did **not** automatically imply removal.

### 9. Structural outlier decision and final alignment

**No structures met the primary structural-exclusion criteria. All 14 representatives were retained.**

The IQR screen flagged `4U30_W` as a *possible* low-TM-score outlier (mean TM-score **0.858592**, compared with an IQR lower cutoff of approximately **0.8670**). Its mean RMSD was approximately **1.0323 Å**, and it did not meet the primary exclusion thresholds. Therefore, it was retained with the other structures.

The validated structure list was saved as `chains_list_no_outliers.txt`. A final **mTM-align** run using this list produced `alignment_no_outliers.fasta`:

| Final alignment measure | Result |
|---|---:|
| Retained structures | **14** |
| Global TM-score | **0.904164** |
| Core length (`Lcore`) | 37 |
| Mean aligned length (`Lali`) | 52.3077 |
| Multiple-alignment columns | **93** |

The file name `no_outliers` indicates the alignment after QC; **it does not mean that any structure was removed**.

### 10. Profile HMM construction

To reduce gap-heavy alignment positions, columns containing **more than 50% gaps** were removed. The alignment was trimmed from **93 to 56 columns**, preserving all **14 sequences**, and saved as `alignment_clean_trimmed.fasta`.

A profile HMM was constructed with **HMMER 3.4**:

```bash
hmmbuild --amino -n Kunitz_BPTI kunitz.hmm alignment_clean_trimmed.fasta
```

The resulting `kunitz.hmm` contained **56 match states** (`LENG 56`) and was built from **14 input sequences** (`nseq 14`).

### 11. HMM profile inspection

The text representation of `kunitz.hmm` was inspected to verify its model name, length, amino-acid alphabet, sequence count, emission parameters and match/insert/delete transition parameters. This confirmed that the file contains a position-specific probabilistic HMM rather than only an aligned sequence set.

### 12. HMM logo comparison

A sequence logo was generated from the custom `kunitz.hmm` using **Skylign** and compared with the curated **Pfam PF00014** logo.

- Custom model: **56 HMM positions**.
- Curated Pfam reference: **53 positions**.
- The comparison illustrates conserved residues, including the cysteine-rich pattern characteristic of the Kunitz/BPTI domain.

Since the two profiles differ in length and alignment, their position numbers should **not** be interpreted as a one-to-one mapping. The combined figure was saved as `kunitz_logo_comparison.png`.

---

## Stage 3 — Swiss-Prot benchmarking

### 13. Swiss-Prot benchmark datasets

Reviewed **UniProtKB/Swiss-Prot** sequences were used to evaluate the HMM:

| Dataset | Sequences | Label definition |
|---|---:|---|
| Initial positives | **398** | Annotated with Pfam `PF00014` |
| Negatives | **574,229** | Without the PF00014 annotation |

The positive dataset was subsequently filtered for high similarity to the training representatives as described below.

### 14. Removal of training-like positives

The ungapped representative sequences were compared against the positive dataset using **BLASTP**. Positives meeting **both** of the following conditions were removed from the evaluation set:

- sequence identity **≥ 95%**, and
- aligned length **≥ 50 amino acids**.

This removed **17 training-like positives** from 398, leaving **381 evaluation positives** in `positive_kunitz_independent.fasta`. The removed identifiers were saved in `training_like_positive.ids`.

This reduces direct overlap between training representatives and evaluation positives, but does **not** guarantee the absence of all evolutionary or family-level relatedness.

### 15. Hard-negative benchmark construction

A balanced but compositionally challenging negative subset was prepared from the PF00014-negative Swiss-Prot sequences. Candidate sequences had:

- lengths from **40 to 300 amino acids**,
- **at least four cysteines**, and
- **no `X` residues**.

From **73,125 candidates**, **381 sequences** were sampled using random seed **42** to match the number of filtered positives. These were saved to `negative_kunitz_hard.fasta`.

Two benchmarks were therefore evaluated:

| Benchmark | Positives | Negatives | Total |
|---|---:|---:|---:|
| **Full Swiss-Prot** | 381 | 574,229 | **574,610** |
| **Hard balanced** | 381 | 381 | **762** |

The hard-negative subset was defined by sequence composition, not by an independent model's classification errors.

### 16. HMM search and E-value extraction

The constructed HMM was used to search the filtered positives, full negatives and hard negatives with HMMER `hmmsearch`:

```bash
hmmsearch -Z 1000 --max --tblout output.tbl kunitz.hmm input.fasta
```

The `--max` option disables heuristic filters, and `-Z 1000` applies the specified database-size correction. From the `--tblout` records, the **best-domain E-value** (field 8 in the standard whitespace-separated output) was extracted for each reported hit.

A sequence was classified as Kunitz-positive when its **best-domain E-value ≤ the selected threshold**.

### 17. No-hit handling

Not every sequence returned a reported HMMER hit. To avoid excluding such sequences from the denominator of the evaluation, the workflow identified all FASTA records absent from the hit tables and assigned a **placeholder E-value of 100** to those no-hit records.

The complete per-sequence prediction tables were written as:

- `all_predictions_random.tsv` — full Swiss-Prot benchmark.
- `all_predictions_hard.tsv` — hard balanced benchmark.

These tables contained **574,610** and **762** labeled records, respectively. The value 100 is a computational placeholder for non-hits, not a measured HMMER E-value.

---

## Stage 4 — Model evaluation

### 18. Threshold optimization

Candidate E-value thresholds between `1` and `1e-20` were evaluated. At each threshold, the model's predictions were compared with the benchmark labels. **Matthews correlation coefficient (MCC)** was the principal optimization metric, with F1-score, recall and specificity used for tie-breaking.

| Benchmark | Optimized E-value threshold |
|---|---:|
| Hard balanced | **`1`** |
| Full Swiss-Prot | **`1e-5`** |

The **final operational threshold was `1e-5`**, chosen from the **full Swiss-Prot** benchmark. Because this threshold was optimized on that benchmark, the reported full-benchmark results should **not** be presented as a fully independent external-test estimate.

### 19. Performance evaluation and confusion matrix

The final operational threshold of `1e-5` was applied to the full Swiss-Prot benchmark:

| Metric | Value |
|---|---:|
| True positives (TP) | **376** |
| True negatives (TN) | **574,228** |
| False positives (FP) | **1** |
| False negatives (FN) | **5** |
| Precision | 0.997347 |
| Recall | 0.986877 |
| Specificity | 0.999998 |
| F1-score | **0.992084** |
| MCC | **0.992093** |

**Confusion matrix** — true classes are rows, predicted classes are columns:

| | Predicted negative | Predicted positive |
|---|---:|---:|
| True negative | 574,228 | 1 |
| True positive | 5 | 376 |

At its own optimized threshold (`1`), the **hard balanced** benchmark had **381 TP, 380 TN, 1 FP and 0 FN** (MCC approximately **0.997379**). These values are not directly interchangeable with the results on the much larger full benchmark.

### 20. Repeated cross-validation of threshold selection

To investigate the stability of threshold choice, the already computed HMM E-values from the **full benchmark** were evaluated using **50 repetitions of stratified two-fold cross-validation**, yielding **100 held-out evaluations**.

For each split, the optimal threshold was selected on one fold, then evaluated on the other fold. **The HMM itself was fixed; it was not retrained inside each split.**

| Held-out metric | Mean | Standard deviation |
|---|---:|---:|
| MCC | **0.989031** | **0.004773** |
| F1-score | 0.989006 | 0.004792 |
| Recall | 0.985562 | 0.006781 |
| Specificity | 0.999995 | 0.000007 |
| Precision | 0.992579 | 0.010181 |

The thresholds were selected with these frequencies across the 100 evaluations:

| E-value threshold | Frequency |
|---|---:|
| `1e-2` | 1 |
| `1e-3` | 10 |
| `1e-4` | 14 |
| **`1e-5`** | **57** |
| `1e-7` | 18 |

The cross-validation results were saved to `threshold_cross_validation_full.tsv`. This analysis evaluates **threshold-selection robustness** for a fixed profile HMM rather than end-to-end retraining/generalization of the HMM.

### 21. False-positive and false-negative analysis

At the selected full-benchmark threshold, one negative sequence was classified as positive (`P84555`, best-domain E-value **`3.3e-7`**), and five annotated positives were classified as negative.

One missed positive (`Q8MVC4`) had an E-value of **`1.1e-5`**, close to but above the selected cutoff. Other false negatives had weaker matches. Detailed sequence-level results were saved in the final false-positive and false-negative TSV files.

---

## Stage 5 — Biological interpretation

### 22. Final interpretation and limitations

The structure-guided HMM reproduced recognizable conservation patterns in the Kunitz/BPTI family, notably conserved cysteine-rich sequence features seen in the custom-versus-Pfam logo comparison. The retained structural representatives were consistent under the stated structural QC criteria.

The benchmarks showed high MCC and F1-score, but several limitations matter when interpreting these results:

1. The operational threshold was optimized on the same full benchmark used for its final reported metrics.
2. The repeated cross-validation tested **selection of an E-value threshold**, not independent rebuilding of the HMM from held-out protein families.
3. Removing highly similar positives reduces obvious training/evaluation overlap but does not ensure full evolutionary independence.
4. Positive/negative labels are based on PF00014 annotations, and the balanced hard-negative set was selected by explicit composition rules.
5. The custom and Pfam HMM logos have different model lengths; visual similarity does not imply residue-by-residue positional equivalence.

Thus, the results support strong discrimination **within the analyzed benchmarks**, not a guaranteed performance level for all previously unseen proteomes.

---

## Generated files and execution notes

### Main generated files

| File | Role |
|---|---|
| `pdb_seqs.txt` | 233 validated PDB-derived chain sequences |
| `pdb_cluster_rep_seq.fasta` | 14 selected representative sequences |
| `pdb_id.rep` | Representative PDB:chain identifiers |
| `chains_list.txt` | Single-chain PDB files for initial structural alignment |
| `chains_list_no_outliers.txt` | Final validated list of all 14 retained structures |
| `alignment_no_outliers.fasta` | Final 14-sequence, 93-column structure-guided alignment |
| `alignment_clean_trimmed.fasta` | 56-column alignment used for HMM construction |
| `kunitz.hmm` | 56-match-state profile HMM |
| `training_like_positive.ids` | 17 excluded training-like positive IDs |
| `positive_kunitz_independent.fasta` | 381 positive evaluation sequences |
| `negative_kunitz_hard.fasta` | 381 sampled hard negatives |
| `all_predictions_random.tsv` | Complete full-benchmark scores and labels |
| `all_predictions_hard.tsv` | Complete balanced-benchmark scores and labels |
| `threshold_optimization_results_hard.tsv` | Hard-benchmark threshold metrics |
| `threshold_optimization_results_random_full.tsv` | Full-benchmark threshold metrics |
| `benchmark_threshold_comparison.tsv` | Benchmark-specific threshold comparison |
| `threshold_cross_validation_full.tsv` | Results of all 100 held-out threshold evaluations |
| `final_metrics_random_full_threshold.tsv` | Full-benchmark final metrics |
| `final_confusion_matrix_random_full_threshold.tsv` | Full-benchmark confusion matrix |
| `final_false_positives_random_full_threshold.tsv` | Full-benchmark false-positive sequences |
| `final_false_negatives_random_full_threshold.tsv` | Full-benchmark false-negative sequences |
| `kunitz_logo_comparison.png` | Custom and curated Pfam logo comparison |

Additional structural QC and evaluation figures produced by the notebook include `pairwise_rmsd_heatmap.png`, `pairwise_tm_score_heatmap.png`, `mean_rmsd_lineplot.png`, `mean_tm_score_lineplot.png`, `mcc_vs_threshold.png`, `precision_recall_vs_threshold.png`, `fp_fn_vs_threshold.png`, and `cv_threshold_stability.png`.

### GitHub organization versus Colab paths

The notebook works primarily in **`/content/Kunitz-BPTI-HMM/`** after loading project input files from Google Drive. Its output commands generally save files **in that working directory**, rather than directly into the GitHub `DATA/` or `RESULTS/` subfolders.

When publishing results to GitHub, place the selected generated files into the corresponding `DATA/processed/`, `RESULTS/alignments/`, `RESULTS/hmm/`, `RESULTS/tables/`, and `RESULTS/figures/` folders. **These repository locations are an organizational convention; the files must be uploaded separately.**

The notebook requires its original input data, including `pdb_report.csv`, `positive_kunitz.fasta` and `negative_kunitz.fasta`, or a documented way to obtain them. The full Swiss-Prot negative FASTA may be too large for convenient GitHub hosting. The Skylign images are obtained separately and used to construct the final combined logo.

**Reproducibility status:** the saved notebook outputs were reviewed, but an independent end-to-end execution in a completely fresh Colab runtime has not been verified. Reproducing the exact counts requires the same benchmark inputs, dependencies and clustering settings.

## Data sources and software

- [RCSB Protein Data Bank](https://www.rcsb.org/) — experimental protein structures and entity annotations.
- [UniProtKB/Swiss-Prot](https://www.uniprot.org/) — reviewed evaluation sequences.
- [Pfam PF00014 / InterPro](https://www.ebi.ac.uk/interpro/entry/pfam/PF00014/) — curated Kunitz/BPTI family reference.
- [MMseqs2](https://github.com/soedinglab/MMseqs2) — sequence clustering.
- [mTM-align](https://yanglab.qd.sdu.edu.cn/mTM-align) — multiple structural alignment.
- [TM-align](https://zhanggroup.org/TM-align/) — pairwise structure comparisons.
- [HMMER](http://hmmer.org/) — profile construction and search.
- [NCBI BLAST+](https://blast.ncbi.nlm.nih.gov/) — removal of highly similar training-like positives.
- [Skylign](https://skylign.org/) — HMM sequence-logo visualization.
