# Kunitz-BPTI-HMM

**Structure-guided profile Hidden Markov Model for identifying Kunitz/BPTI domains in reviewed UniProtKB/Swiss-Prot protein sequences.**

## Overview

This project constructs a profile Hidden Markov Model (HMM) for the **Kunitz/BPTI protease inhibitor domain (Pfam PF00014)** using protein structures retrieved from the Protein Data Bank (PDB). After sequence filtering and redundancy reduction, representative protein chains are aligned with **mTM-align** and evaluated by pairwise **TM-align** comparisons. The resulting structure-based sequence alignment is trimmed and used to build a profile HMM with **HMMER**.

The HMM is evaluated against reviewed Swiss-Prot sequences using a full, imbalanced benchmark and a balanced set of challenging negatives. The analysis includes E-value threshold optimization, classification metrics, confusion matrices, false positive/false negative inspection, and repeated two-fold cross-validation of **threshold selection for the fixed HMM**.

## Biological Background

Kunitz/BPTI domains are compact protease inhibitor domains, commonly around 50–60 amino acids in length. Bovine pancreatic trypsin inhibitor (BPTI, aprotinin) is a classical example. Conserved cysteine residues and their disulfide bonds help stabilize the fold. A sequence logo generated from the custom HMM is compared with the curated Pfam PF00014 logo to inspect its conservation pattern.

## Objectives

1. Select nonredundant, structurally resolved Kunitz/BPTI representative chains.
2. Assess their structural consistency and construct a structure-based multiple sequence alignment.
3. Build and inspect a profile HMM for the Kunitz/BPTI domain.
4. Evaluate domain detection using Swiss-Prot positive and negative sequences.
5. Examine the effect and stability of E-value thresholds, inspect prediction errors, and compare the custom HMM logo with the curated Pfam logo.

## Workflow Summary

```text
PDB PF00014 search and chain-level sequence validation
                     |
                     v
         233 validated PDB chains
                     |
                     v
          MMseqs2 redundancy reduction
        (90% identity / 90% coverage)
                     |
                     v
             14 representatives
                     |
                     v
       mTM-align multiple alignment
                     |
                     v
       Pairwise TM-align structural QC
      (91 pairs; no structures excluded)
                     |
                     v
     Final alignment: 14 x 93 columns
                     |
                     v
      Gap-based trimming: 56 columns
                     |
                     v
         HMMER hmmbuild: 56 states
                     |
                     v
  Swiss-Prot evaluation / BLASTP filtering
                     |
                     v
     hmmsearch + threshold optimization
                     |
                     v
  Full and hard-balanced benchmark metrics
                     |
                     v
  Repeated two-fold threshold cross-validation
                     |
                     v
   Error analysis and HMM/Pfam logo comparison
```

The detailed implementation and saved outputs are provided in the Jupyter notebook under [`NOTEBOOK/`](NOTEBOOK/). An additional workflow description is available in [`WORKFLOW.md`](WORKFLOW.md).

## Methods

### 1. PDB structure selection and sequence validation

The initial RCSB PDB search used the following criteria:

- Pfam annotation: **PF00014**
- Experimental resolution: **3.5 Å or better**
- Polymer entity sequence length: **45–80 amino acids**, inclusive

The initial search contained **135 PDB entries**. PDB entries, polymer entities, Pfam annotations, sequences, and **author chain identifiers** were subsequently checked using the RCSB API. After sequence-length filtering and removal of duplicate PDB:chain records, **233 validated PDB chains** were written to `pdb_seqs.txt`.

### 2. MMseqs2 clustering

Three identity/coverage combinations were compared:

| Sequence identity | Coverage | Representatives |
|---:|---:|---:|
| 80% | 80% | 11 |
| **90%** | **90%** | **14** |
| 95% | 95% | 20 |

**90% identity and 90% coverage** (MMseqs2 `--min-seq-id 0.9 -c 0.9 --cov-mode 1`) were selected to reduce redundancy while retaining sufficient structural diversity. The final representative sequences were saved as `pdb_cluster_rep_seq.fasta`, with PDB:chain identifiers in `pdb_id.rep`.

### 3. Structural alignment and quality control

The selected chains were extracted into individual PDB files and checked against the corresponding reference sequences. **mTM-align** was used for multiple structural alignment, while **TM-align** was used for all **91 pairwise comparisons** between the 14 representatives.

Mean TM-score and RMSD were used to evaluate structural consistency. Structures were considered for exclusion when their **mean TM-score was at most 0.5** or their **mean RMSD was at least 2.0 Å**. None of the 14 representatives met either exclusion criterion.

An additional interquartile-range (IQR) check flagged **4U30_W** as a possible low-TM-score outlier (mean TM-score approximately **0.8586** versus an IQR lower cutoff of approximately **0.8670**). However, its mean RMSD was approximately **1.0323 Å**, and it did not meet the main exclusion criteria. **No structure was removed; all 14 representatives were retained.**

The final mTM-align results were:

| Structural alignment measure | Result |
|---|---:|
| Retained structures | 14 |
| Global TM-score | 0.904164 |
| Lcore | 37 |
| Lali | 52.3077 |
| Alignment columns | 93 |

The 93-column alignment was trimmed by removing columns with more than 50% gaps, producing a final **56-column** multiple sequence alignment in `alignment_clean_trimmed.fasta`.

### 4. Profile HMM construction

The trimmed structure-based alignment was used to build the model with HMMER:

```bash
hmmbuild --amino -n Kunitz_BPTI kunitz.hmm alignment_clean_trimmed.fasta
```

The resulting HMM contains **56 match states**, derived from **14 representative sequences**. Its HMMER metadata and position-specific parameters were inspected. The custom model logo was also compared with the curated Pfam PF00014 sequence logo.

### 5. Swiss-Prot benchmark preparation

The evaluation began with **398 annotated PF00014-positive** reviewed Swiss-Prot sequences and **574,229 negative** reviewed Swiss-Prot sequences without the PF00014 annotation.

To reduce direct training/evaluation overlap, positive sequences matching the PDB-derived training representatives at **at least 95% sequence identity over an aligned length of at least 50 residues** were identified with BLASTP. **17 training-like positives** were excluded, leaving **381 positives** for evaluation.

Two evaluation settings were prepared:

| Benchmark | Positive sequences | Negative sequences | Total |
|---|---:|---:|---:|
| Full Swiss-Prot | 381 | 574,229 | 574,610 |
| Hard balanced | 381 | 381 | 762 |

The hard-negative pool was constructed from negative sequences **40–300 residues** long containing **at least four cysteines** and no `X` residues; **381** of these candidates were sampled with a fixed random seed (`42`). This is a more challenging composition-based negative subset, not a separately trained classifier.

**Important limitation:** removing highly similar training-like positives reduces obvious overlap but does not guarantee complete evolutionary or family-level independence between training and evaluation sequences.

### 6. HMMER search and classification

Benchmark sequences were scored with `hmmsearch` using `--max`, `-Z 1000`, and `--tblout` outputs:

```bash
hmmsearch --max -Z 1000 --tblout output.tbl kunitz.hmm input.fasta
```

The **best-domain E-value** (column 8 of the standard `hmmsearch --tblout` rows) was used as the classification score. Lower E-values indicate stronger matches; a sequence was classified as positive when **E-value ≤ threshold**. Benchmark sequences with no reported hit were retained and assigned a placeholder E-value of **100** for the purpose of classification and metric calculation.

Candidate E-value thresholds were compared using **Matthews correlation coefficient (MCC)** as the primary optimization metric, alongside F1-score, recall, specificity, precision, and accuracy.

## Results

### Optimized thresholds

| Benchmark | MCC-optimized E-value threshold |
|---|---:|
| Hard balanced | `1` |
| Full Swiss-Prot | `1e-5` |

The **final operational threshold is `1e-5`**, selected from the full Swiss-Prot benchmark. These are **benchmark-optimized** thresholds, so the final full-benchmark metrics should not be interpreted as independent external-test estimates.

### Final performance on the full Swiss-Prot benchmark

| Metric | Value |
|---|---:|
| Positive sequences | 381 |
| Negative sequences | 574,229 |
| Final E-value threshold | `1e-5` |
| True positives (TP) | 376 |
| True negatives (TN) | 574,228 |
| False positives (FP) | 1 |
| False negatives (FN) | 5 |
| Accuracy | 0.9999896 |
| Precision | 0.997347 |
| Recall / sensitivity | 0.986877 |
| Specificity | 0.9999983 |
| F1-score | **0.992084** |
| MCC | **0.992093** |

**Confusion matrix** (rows are true classes, columns are predictions):

| | Predicted negative | Predicted positive |
|---|---:|---:|
| True negative | 574,228 | 1 |
| True positive | 5 | 376 |

At the hard-benchmark-optimized threshold (`1`), the hard balanced set yielded **381 TP, 380 TN, 1 FP, and 0 FN** (MCC approximately **0.997379**). This result comes from a smaller, balanced benchmark and is not directly interchangeable with the full-benchmark result.

### Repeated threshold cross-validation

The stability of E-value threshold selection was assessed with **50 repeats of stratified two-fold cross-validation**, producing **100 held-out evaluations**. Within each fold, the threshold was selected on one partition and evaluated on the other.

| Held-out metric | Mean | Standard deviation |
|---|---:|---:|
| MCC | **0.989031** | 0.004773 |
| F1-score | 0.989006 | 0.004792 |
| Recall | 0.985562 | 0.006781 |
| Specificity | 0.999995 | 0.000007 |
| Precision | 0.992579 | 0.010181 |

Threshold-selection frequencies across the 100 evaluations:

| Selected threshold | Frequency |
|---|---:|
| `1e-2` | 1 |
| `1e-3` | 10 |
| `1e-4` | 14 |
| `1e-5` | 57 |
| `1e-7` | 18 |

The most frequently selected threshold was **`1e-5` (57/100)**, although some variability remained. **This procedure cross-validates threshold selection for the already constructed HMM; it does not retrain the profile HMM in each fold.**

### False-positive and false-negative analysis

At the final threshold, **one negative sequence** was classified as positive (`P84555`, E-value `3.3e-7`), while **five annotated positives** were not detected at that threshold. One missed positive (`Q8MVC4`) had an E-value of `1.1e-5`, just above the cutoff. The detailed sequence identifiers and scores are provided in the exported error-analysis tables.

### HMM logo comparison

The **56-position custom HMM logo** and the **53-position curated Pfam PF00014 logo** were compared to inspect the conservation of cysteine-rich Kunitz/BPTI motifs. Their positions should not be assumed to correspond one-to-one because the underlying models have different lengths and alignments.

When the updated figure has been uploaded to the repository, it can be viewed at [`RESULTS/figures/kunitz_logo_comparison.png`](RESULTS/figures/kunitz_logo_comparison.png).

## Repository Organization

The repository is organized around these main directories:

```text
Kunitz-BPTI-HMM/
├── DATA/
│   ├── raw/            # PDB report and UniProt evaluation inputs
│   └── processed/      # Extracted, clustered and filtered sequences
├── NOTEBOOK/            # Main Jupyter/Colab analysis notebook
├── RESULTS/
│   ├── alignments/     # Structure-guided FASTA alignments
│   ├── hmm/            # Final kunitz.hmm model
│   ├── tables/         # Benchmark, threshold and error-analysis tables
│   ├── figures/        # Structural QC plots and Skylign comparison
│   └── structures/     # Downloaded PDBs and extracted chain files
├── README.md
└── WORKFLOW.md
```

Key generated files include:

| Output | Purpose |
|---|---|
| `pdb_cluster_rep_seq.fasta` | Fourteen MMseqs2-selected representative sequences |
| `chains_list_no_outliers.txt` | Final list of 14 retained structures |
| `alignment_no_outliers.fasta` | Final multiple structural alignment (14 sequences, 93 columns) |
| `alignment_clean_trimmed.fasta` | Trimmed alignment used for HMM construction (56 columns) |
| `kunitz.hmm` | Final 56-match-state profile HMM |
| `threshold_optimization_results_hard.tsv` | Hard-benchmark threshold metrics |
| `threshold_optimization_results_random_full.tsv` | Full-benchmark threshold metrics |
| `benchmark_threshold_comparison.tsv` | Benchmark-specific threshold comparison |
| `threshold_cross_validation_full.tsv` | All 100 threshold cross-validation evaluations |
| `final_metrics_random_full_threshold.tsv` | Final full-benchmark performance metrics |
| `final_confusion_matrix_random_full_threshold.tsv` | Final full-benchmark confusion matrix |
| `final_false_positives_random_full_threshold.tsv` | False-positive sequence table |
| `final_false_negatives_random_full_threshold.tsv` | False-negative sequence table |
| `kunitz_logo_comparison.png` | Custom and curated PF00014 logo comparison |

*These are generated filenames from the final notebook; repository copies must be updated separately so that the published files match the reported results.*

## How to Run

The analysis was developed in **Google Colab** and uses a mounted Google Drive working folder. The notebook expects the required input files (including `pdb_report.csv`, `positive_kunitz.fasta`, and `negative_kunitz.fasta`) to be available in the active project directory, typically:

```text
/content/Kunitz-BPTI-HMM/
```

A corresponding source folder is expected at:

```text
/content/drive/MyDrive/Kunitz-BPTI-HMM/
```

1. Open the notebook under [`NOTEBOOK/`](NOTEBOOK/) in Google Colab.
2. Mount Google Drive and ensure that the required input datasets are present in the expected project folder. Files arranged under GitHub's `DATA/raw/` directory must be copied to the notebook's working directory or the paths adjusted accordingly.
3. Execute the notebook in order. It installs or checks its dependencies, including Biopython, HMMER, BLAST+, MMseqs2, mTM-align, and TM-align; internet access and compilation support are required for several steps.
4. The Skylign images are obtained separately and used by the notebook to create the comparison figure. The original source images must be available in the working directory or uploaded when prompted.
5. Inspect the exported alignments, HMM, figures, and TSV result files.

**Reproducibility note:** the recorded notebook outputs have been checked, but a complete fresh-runtime, end-to-end rerun has not been independently verified. Large Swiss-Prot input files may not be stored in this GitHub repository; obtaining the same benchmark inputs is necessary to reproduce the reported counts exactly.

## Data Sources and Tools

- [RCSB Protein Data Bank](https://www.rcsb.org/) — protein structures and associated metadata.
- [UniProtKB/Swiss-Prot](https://www.uniprot.org/) — reviewed positive and negative benchmark sequences.
- [Pfam PF00014 / InterPro](https://www.ebi.ac.uk/interpro/entry/pfam/PF00014/) — curated Kunitz/BPTI family reference.
- [MMseqs2](https://github.com/soedinglab/MMseqs2) — redundancy reduction and representative selection.
- [mTM-align](https://yanglab.qd.sdu.edu.cn/mTM-align) — multiple structural alignment.
- [TM-align](https://zhanggroup.org/TM-align/) — pairwise structural comparisons.
- [HMMER](http://hmmer.org/) — profile HMM construction and sequence search.
- [NCBI BLAST+](https://blast.ncbi.nlm.nih.gov/doc/blast-help/downloadblastdata.html) — identification of training-like evaluation positives.

## Interpretation and Limitations

The strong reported MCC and F1-scores indicate high discrimination **on the benchmarks analyzed here**. However, the full-benchmark operational threshold was optimized on that benchmark, and the repeated cross-validation evaluated **threshold selection rather than retraining the HMM**. Evaluation results may be influenced by sequence relatedness, the PF00014 annotation used to define class labels, the composition of the hard-negative sample, and the prevalence of negative sequences. They should not be taken as proof of performance on all unseen proteomes without an independent external evaluation.
