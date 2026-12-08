
# Computational Workflow

**Kunitz/BPTI Structure-Guided Profile HMM**

This document describes the computational steps, methodological decisions, parameter settings and generated files required to reproduce the project.

- [Project overview and results](./README.md)
- [Complete computational notebook](./NOTEBOOK/Kunitz_BPTI_HMM_workflow.ipynb)

---

## Contents

1. [Environment Setup](#1-environment-setup)
2. [Structural Data Acquisition](#2-structural-data-acquisition)
3. [Sequence Validation and Filtering](#3-sequence-validation-and-filtering)
4. [Sequence Clustering](#4-sequence-clustering)
5. [Representative Chain Preparation](#5-representative-chain-preparation)
6. [Structural Metadata and Variant Validation](#6-structural-metadata-and-variant-validation)
7. [Multiple Structural Alignment](#7-multiple-structural-alignment)
8. [Pairwise Structural Quality Control](#8-pairwise-structural-quality-control)
9. [Final Alignment and Trimming](#9-final-alignment-and-trimming)
10. [Profile HMM Construction](#10-profile-hmm-construction)
11. [Training Consistency Test](#11-training-consistency-test)
12. [Benchmark Preparation](#12-benchmark-preparation)
13. [Training-Like Sequence Exclusion](#13-training-like-sequence-exclusion)
14. [Hard-Negative Selection](#14-hard-negative-selection)
15. [HMM Search and Score Processing](#15-hmm-search-and-score-processing)
16. [Preliminary Evaluation](#16-preliminary-evaluation)
17. [Fragment Exclusion](#17-fragment-exclusion)
18. [Final Benchmark Evaluation](#18-final-benchmark-evaluation)
19. [Threshold Cross-validation](#19-threshold-cross-validation)
20. [Biological Error Investigation](#20-biological-error-investigation)
21. [Sequence Conservation Analysis](#21-sequence-conservation-analysis)
22. [Taxonomic Analysis](#22-taxonomic-analysis)
23. [Output Validation and Backup](#23-output-validation-and-backup)
24. [Reproducibility Requirements](#24-reproducibility-requirements)

---

## 1. Environment Setup

**Platform:** Google Colab

**Language:** Python

### Computational dependencies

| Tool | Application |
|---|---|
| Biopython | FASTA and protein sequence processing |
| pandas | Tabular data manipulation |
| NumPy | Numerical calculations |
| Matplotlib | Scientific visualization |
| MMseqs2 | Sequence redundancy reduction |
| mTM-align | Multiple structural alignment |
| TM-align | Pairwise structural comparisons |
| HMMER 3.4 | Profile construction and sequence search |
| BLAST+ | Sequence similarity filtering |
| Skylign | External profile logo generation |

### Working directories

```text
/content/Kunitz-BPTI-HMM/

/content/drive/MyDrive/Kunitz-BPTI-HMM/
```

Google Drive is mounted to provide access to the original input datasets and preserve selected computational outputs.

The active working directory is used for intermediate files, executable tools and generated results.

---

## 2. Structural Data Acquisition

**Input source:** RCSB Protein Data Bank.

### Search parameters

| Parameter | Selection |
|---|---|
| Pfam annotation | PF00014 |
| Experimental resolution | <= 3.5 Å |
| Polymer-entity sequence length | 45–80 amino acids |

The PDB search results were exported as a tabular report.

Experimental methods were subsequently verified for the selected representative structures.

The original PDB search record does not establish whether X-ray diffraction was explicitly selected as an initial search filter.

### Input file

```text
pdb_report.csv
```

### Next step

Retrieve and validate polymer-entity sequences and associated author chain identifiers using the RCSB API.

---

## 3. Sequence Validation and Filtering

**Input:** `pdb_report.csv`

### Processing

1. Retrieve the polymer entities associated with each PDB entry.
2. Check the PF00014 annotation.
3. Retrieve the canonical polymer-entity sequence.
4. Extract author chain identifiers from `auth_asym_ids`.
5. Apply the 45–80 amino acid length filter.
6. Remove duplicate PDB:chain combinations.
7. Write validated sequences in FASTA format.

Author chain identifiers were retained to ensure correspondence between database annotations and chain identifiers in the downloaded PDB structures.

### Output

```text
pdb_seqs.txt
```

---

## 4. Sequence Clustering

**Input:** `pdb_seqs.txt`

**Tool:** MMseqs2

### Parameter testing

Three clustering configurations were compared:

| Configuration | Minimum identity | Coverage |
|---|---:|---:|
| 80/80 | 0.80 | 0.80 |
| 90/90 | 0.90 | 0.90 |
| 95/95 | 0.95 | 0.95 |

### Selected configuration

```bash
mmseqs easy-cluster pdb_seqs.txt pdb_cluster_90 tmp90 \
  --min-seq-id 0.9 \
  -c 0.9 \
  --cov-mode 1
```

The 90/90 configuration was selected as a compromise between removing highly similar sequences and preserving sufficient representation of structural diversity.

Representative sequences were retained from the selected clustering output.

### Outputs

```text
pdb_cluster_rep_seq.fasta
pdb_id.rep
```

---

## 5. Representative Chain Preparation

**Inputs:**

```text
pdb_cluster_rep_seq.fasta
pdb_id.rep
```

### Processing

1. Extract PDB accession and author chain identifiers from representative FASTA headers.
2. Remove duplicate structure-chain identifiers.
3. Download the corresponding PDB structures.
4. Extract the selected chains from PDB ATOM records.
5. Compare extracted chain sequences with their corresponding reference sequences.
6. Record the paths of validated chain files.

PDB chain identifiers were extracted from column 22 of the PDB format:

```python
chain_id = line[21]
```

Differences between reference sequence length and experimentally represented residues were considered during chain validation.

### Generated directories and files

```text
pdbs/
chains/
chains_list.txt
```

The resulting chain list was used as the input for multiple structural alignment.

---

## 6. Structural Metadata and Variant Validation

**Inputs:** Representative PDB identifiers and extracted chain files.

### Metadata checks

For each representative, examine:

- Experimental method.
- Experimental resolution.
- Polymer-entity sequence.
- Author chain identity.
- Reference sequence length.
- Extracted structural sequence.
- Cysteine content.
- Available information about structural variants.

### Modified structural variants

Additional checks were performed for:

```text
1YLD_B
3WNY_A
5JB7_A
```

These representatives contain noncanonical cysteine patterns.

Rather than excluding them solely on the basis of cysteine counts, their sequence characteristics and structural consistency were investigated.

Their final retention was determined using the structural quality-control criteria.

The potential influence of modified variants on the alignment conservation pattern and HMM parameter estimation was also considered.

### Outputs

```text
structure_metadata_check.tsv
structure_variant_check.tsv
```

[Structural validation files](./RESULTS/Structural_Validation/)

---

## 7. Multiple Structural Alignment

**Input:** `chains_list.txt`

**Tool:** mTM-align

### Method

The representative structures were aligned using their three-dimensional structural correspondence.

Structure-guided alignment was selected because sequence-only alignment may not adequately identify structurally equivalent positions among divergent domain sequences.

### Initial alignment inspection

The generated alignment was examined for:

- Sequence identifiers.
- Alignment length.
- Gap distribution.
- Cysteine distribution.
- Consistency of representative sequences.

### Output

```text
alignment.fasta
```

---

## 8. Pairwise Structural Quality Control

**Input:** Extracted representative chain structures.

**Tool:** TM-align

### Pairwise comparisons

Generate all unordered pairs of representative structures.

For each pair:

1. Run TM-align.
2. Extract RMSD.
3. Extract both length-normalized TM-scores.
4. Retain the maximum normalized TM-score.
5. Store the pairwise measurements.

### TM-score selection

```text
Pairwise TM-score = max(TM-score normalized by chain 1,
                        TM-score normalized by chain 2)
```

The maximum provides a symmetric comparison measure without depending on the order of the input structures.

However, this convention can be more permissive for structures of unequal length.

### Structural exclusion criteria

| Parameter | Exclusion criterion |
|---|---|
| Mean TM-score | <= 0.5 |
| Mean RMSD | >= 2.0 Å |

For each representative, calculate its mean TM-score and mean RMSD across comparisons with the other representatives.

A structure meeting either primary criterion would be considered for exclusion.

### Additional IQR screening

Interquartile-range screening was used to flag potential statistical outliers.

```text
IQR = Q3 - Q1

Lower boundary = Q1 - 1.5 × IQR

Upper boundary = Q3 + 1.5 × IQR
```

IQR-based flags were treated as supplementary evidence rather than automatic exclusion criteria.

The final structural decision considered both the primary thresholds and the additional statistical screening.

### Diagnostic figures

```text
pairwise_rmsd_heatmap.png
pairwise_tm_score_heatmap.png
mean_rmsd_lineplot.png
mean_tm_score_lineplot.png
```

### Output

```text
chains_list_no_outliers.txt
```

---

## 9. Final Alignment and Trimming

**Input:** `chains_list_no_outliers.txt`

### Final structural alignment

A final mTM-align run was performed using the validated structure list.

No structures were excluded during structural quality control; therefore, the second run used the same representative set.

This repeated step maintained a consistent transition between structural validation and downstream model construction.

### Alignment trimming

Columns with more than 50% gaps were removed.

```text
Gap fraction = Number of gaps / Number of sequences

Retain column if gap fraction <= 0.50
```

Although profile HMMs explicitly model insertions and deletions, extensively gap-rich columns may contain limited evidence for defining reliable match positions in a small training alignment.

The selected trimming criterion reduces poorly supported positions but may also remove informative variable regions.

### Outputs

```text
alignment_no_outliers.fasta
alignment_clean_trimmed.fasta
```

[Final trimmed alignment](./DATA/Alignment/alignment_clean_trimmed.fasta)

---

## 10. Profile HMM Construction

**Input:** `alignment_clean_trimmed.fasta`

**Tool:** HMMER 3.4

### Model construction

```bash
hmmbuild --amino -n Kunitz_BPTI \
  kunitz.hmm alignment_clean_trimmed.fasta
```

### Parameter definitions

| Parameter | Purpose |
|---|---|
| `--amino` | Specify the amino acid alphabet |
| `-n Kunitz_BPTI` | Assign the model name |
| `kunitz.hmm` | Output profile HMM |
| `alignment_clean_trimmed.fasta` | Training alignment |

### Model inspection

Inspect the generated HMM for:

- Model name.
- Amino acid alphabet.
- Number of input sequences.
- Number of match states.
- Effective sequence number.
- Relative entropy per position.
- Position-specific emission parameters.
- Match, insertion and deletion transition parameters.

The effective sequence number reflects the amount of sequence information used during HMM parameter estimation, rather than the literal number of training sequences.

Relative entropy describes the information content of the position-specific amino acid distributions relative to the background distribution.

### Output

```text
kunitz.hmm
```

[Constructed profile HMM](./RESULTS/HMM/kunitz.hmm)

---

## 11. Training Consistency Test

**Inputs:**

```text
kunitz.hmm
alignment_clean_trimmed.fasta
```

### Processing

1. Remove alignment gaps from the training sequences.
2. Write the ungapped sequences in FASTA format.
3. Search the sequences against the constructed profile HMM.
4. Extract sequence identifiers and best-domain E-values.
5. Evaluate recognition at the preliminary and final operational thresholds.
6. Verify that every training sequence is represented in the consistency table.

The HMM remains fixed throughout this procedure.

This test assesses internal model consistency and does not constitute independent predictive validation.

### Outputs

```text
training_consistency_results.tsv
training_consistency_final.tsv
```

[Training consistency files](./RESULTS/HMM/)

---

## 12. Benchmark Preparation

**Source:** Reviewed UniProtKB/Swiss-Prot protein sequences.

### Positive class definition

Reviewed proteins with PF00014 annotation.

Equivalent retrieval query:

```text
reviewed:true AND xref:pfam-PF00014
```

### Negative class definition

Reviewed proteins without PF00014 annotation.

Equivalent retrieval query:

```text
reviewed:true AND NOT xref:pfam-PF00014
```

These queries represent reconstructed equivalents of the original dataset definitions.

The exact original query strings, download date and database release were not recorded.

### Input files

```text
positive_kunitz.fasta
negative_kunitz.fasta
```

### Label assignment

```text
PF00014 annotation present = 1

PF00014 annotation absent = 0
```

These annotation-based labels were retained throughout the benchmark and supplementary biological investigation.

---

## 13. Training-Like Sequence Exclusion

**Inputs:**

```text
pdb_cluster_rep_seq.fasta
positive_kunitz.fasta
```

**Tool:** BLASTP

### Exclusion parameters

| Parameter | Requirement |
|---|---|
| Sequence identity | >= 95% |
| Aligned length | >= 50 amino acids |

### Processing

1. Compare training representatives with the annotated positive sequences.
2. Identify positive proteins satisfying both similarity criteria.
3. Collect the corresponding protein identifiers.
4. Remove these proteins from the performance benchmark.
5. Preserve their identifiers for the supplementary taxonomic analysis.

The filtering procedure reduces direct sequence overlap but does not guarantee complete evolutionary independence.

### Outputs

```text
positive_kunitz_independent.fasta
training_like_positive.ids
```

---

## 14. Hard-Negative Selection

**Input:** `negative_kunitz.fasta`

### Selection criteria

| Feature | Requirement |
|---|---|
| Sequence length | 40–300 amino acids |
| Cysteine count | >= 4 |
| Ambiguous residue X | Absent |
| Preliminary sampling seed | 42 |

### Processing

1. Parse the negative FASTA sequences.
2. Apply the length restriction.
3. Count cysteine residues.
4. Exclude sequences containing X.
5. Construct the eligible hard-negative candidate pool.
6. Sample negative sequences to match the preliminary positive dataset size.

This composition-based selection creates a challenging negative subset containing proteins with sequence characteristics potentially resembling those of Kunitz domains.

### Output

```text
negative_kunitz_hard.fasta
```

---

## 15. HMM Search and Score Processing

**Inputs:**

```text
kunitz.hmm
positive_kunitz_independent.fasta
negative_kunitz.fasta
negative_kunitz_hard.fasta
```

**Tool:** HMMER hmmsearch

### Search configuration

```bash
hmmsearch --max -Z 1000 \
  --tblout output.tbl \
  kunitz.hmm input.fasta
```

### Search parameters

| Parameter | Function |
|---|---|
| `--max` | Disable heuristic acceleration filters |
| `-Z 1000` | Set a fixed reference search-space size |
| `--tblout` | Generate a machine-readable hit table |

The reference search-space size of 1000 was selected to maintain a consistent E-value scaling convention across benchmark searches.

It does not represent the actual number of proteins in the full Swiss-Prot benchmark.

The operational threshold must therefore be interpreted in conjunction with this search-space convention.

### Score extraction

Ignore comment lines in the HMMER output and extract the best-domain E-value from the eighth whitespace-separated field.

```python
parts = line.split()
best_domain_evalue = float(parts[7])
```

### No-hit handling

Sequences absent from the reported HMMER hits were retained in the evaluation.

A placeholder score of 100 was assigned to these sequences.

This placeholder is a computational sentinel, not an experimentally observed or HMMER-calculated E-value.

### Classification rule

```text
E-value <= threshold : predicted positive

E-value > threshold  : predicted negative
```

### Preliminary prediction tables

```text
all_predictions_random.tsv
all_predictions_hard.tsv
```

---

## 16. Preliminary Evaluation

**Inputs:** Preliminary prediction tables.

### Threshold optimization

Candidate E-value thresholds between 1 and 1e-20 were evaluated.

For each candidate threshold:

1. Convert E-values into predicted class labels.
2. Compare predictions with the annotation-based labels.
3. Calculate the confusion matrix.
4. Calculate classification metrics.
5. Rank candidate thresholds using MCC.
6. Apply the specified tie-breaking procedure.

The preliminary optimization procedure considered F1-score, recall and specificity as additional tie-breaking metrics.

### Metrics

```text
Accuracy
Precision
Recall
Specificity
F1-score
Matthews correlation coefficient (MCC)
```

MCC was selected as the principal optimization metric because of the pronounced class imbalance in the full benchmark.

Threshold optimization was performed separately for the full and hard-balanced benchmarks.

### Generated files

```text
threshold_optimization_results_hard.tsv
threshold_optimization_results_random_full.tsv
benchmark_threshold_comparison.tsv
final_metrics_random_full_threshold.tsv
final_confusion_matrix_random_full_threshold.tsv
final_false_positives_random_full_threshold.tsv
final_false_negatives_random_full_threshold.tsv
```

[Preliminary evaluation files](./RESULTS/Preliminary_Evaluation/)

---

## 17. Fragment Exclusion

**Inputs:** Original FASTA descriptions and preliminary prediction tables.

### Processing

1. Identify proteins annotated as fragments in their FASTA descriptions.
2. Collect fragment-associated identifiers.
3. Remove these identifiers from the positive prediction dataset.
4. Remove these identifiers from the negative prediction datasets.
5. Retain the original HMM scores for the remaining sequences.
6. Prepare the final fragment-free evaluation tables.

The original HMM was not rebuilt following fragment exclusion.

The search-space convention and previously computed sequence scores were retained.

### Outputs

```text
all_predictions_random_no_fragments.tsv
all_predictions_hard_no_fragments.tsv
```

---

## 18. Final Benchmark Evaluation

**Inputs:** Fragment-free prediction datasets.

### Full benchmark

Retain all eligible fragment-free positive and full negative proteins.

### Hard-balanced benchmark

Prepare a balanced subset of eligible hard negatives matching the number of retained positive proteins.

### Threshold selection

1. Evaluate the final candidate threshold grid.
2. Calculate classification metrics at each threshold.
3. Select the full-benchmark threshold using MCC.
4. Apply the selected operational threshold to the final benchmark datasets.
5. Separately identify the hard-benchmark-optimized threshold.
6. Compare the benchmark-specific performance metrics.

The hard-benchmark-optimized threshold does not replace the operational threshold selected from the full benchmark.

### Outputs

```text
all_predictions_hard_balanced_no_fragments.tsv
threshold_optimization_full_no_fragments.tsv
threshold_optimization_hard_no_fragments.tsv
final_comparison_no_fragments.tsv
```

[Final evaluation files](./RESULTS/Final_Evaluation/)

---

## 19. Threshold Cross-validation

**Inputs:** Preliminary and final full-benchmark prediction tables.

### Configuration

| Parameter | Setting |
|---|---|
| Number of folds | 2 |
| Number of repetitions | 50 |
| Stratification | By benchmark class |
| Total held-out evaluations | 100 |
| Optimization metric | MCC |
| HMM retraining | None |

### Procedure

For each repetition:

1. Construct two stratified partitions.
2. Optimize the threshold on the first partition.
3. Evaluate the selected threshold on the second partition.
4. Exchange the selection and evaluation partitions.
5. Store the selected threshold and held-out metrics.

### Aggregation

For each evaluation setting, calculate:

- Mean held-out performance.
- Standard deviation of held-out performance.
- Frequency of each selected threshold.
- Frequency of the most frequently selected threshold.

Compare the preliminary and fragment-free evaluations descriptively.

Differences in threshold grids or cross-validation conditions must be considered when interpreting changes in performance variability and threshold selection.

### Outputs

```text
threshold_cross_validation_full.tsv
threshold_cross_validation_full_no_fragments.tsv
final_fragment_free_evaluation.png
final_fragment_free_evaluation.pdf
```

[Final cross-validation table](./RESULTS/Final_Evaluation/threshold_cross_validation_full_no_fragments.tsv)

---

## 20. Biological Error Investigation

**Inputs:** Preliminary and final classification error tables.

### 20.1 Error identification

Extract proteins for which predicted labels disagree with their PF00014-based reference labels.

The investigation includes:

- Preliminary false positives.
- Preliminary false negatives.
- Final apparent false positives.
- Final false negatives.
- Preliminary false negatives recovered at the final threshold.

### 20.2 UniProt annotation retrieval

For each investigated protein, retrieve available information on:

- Accession identifier.
- Protein name.
- Organism.
- Sequence length.
- Fragment annotation.
- Pfam and InterPro cross-references.
- Annotated Kunitz domain coordinates.

Supplementary metadata retrieval was performed on 8 December 2026 using UniProt release 2026_04.

This metadata retrieval release is separate from the original benchmark release.

### 20.3 Domain feature extraction

For each annotated domain:

1. Retrieve the full protein sequence.
2. Extract the domain using its annotated coordinates.
3. Calculate domain length.
4. Count cysteine residues.
5. Save extracted domain sequences.

UniProt coordinates are one-based and inclusive.

Python sequence slicing therefore requires conversion of the starting coordinate:

```python
domain_sequence = sequence[start - 1:end]
```

### 20.4 Domain-level HMM search

Search the extracted domains against the fixed profile HMM.

For the recovered preliminary false negatives, the search used:

```bash
hmmsearch --max --noali -Z 1000 \
  -E 100 --domE 100 \
  --domtblout recovered_fn_domains.domtbl \
  kunitz.hmm recovered_fn_domains.fasta
```

Permissive reporting thresholds were used to inspect weaker domain matches.

### 20.5 HMM coverage calculation

```text
HMM coverage (%) =
100 × (HMM end - HMM start + 1) / HMM length
```

Compare domain characteristics with independent domain E-values, alignment coverage and domain scores.

Individual-domain search E-values are interpreted separately from full-protein benchmark E-values.

### 20.6 Annotation interpretation

Compare the HMM predictions with available domain and superfamily annotations.

Biological evidence is used to investigate possible annotation discrepancies and weak profile recognition.

Original benchmark labels are not retrospectively modified.

### Outputs

```text
fp_fn_analysis_no_fragments.tsv
error_uniprot_annotations.tsv
error_domain_features.tsv
error_hmm_domain_comparison.tsv

recovered_fn_metadata.tsv
recovered_fn_domains.fasta
recovered_fn_domains.domtbl
recovered_fn_domain_comparison.tsv
```

[Biological error investigation files](./RESULTS/Biological_Error_Analysis/)

---

## 21. Sequence Conservation Analysis

**Inputs:**

```text
kunitz.hmm
alignment_clean_trimmed.fasta
```

### 21.1 Profile logo generation

Generate a logo from the custom profile HMM using Skylign.

Obtain the curated Pfam PF00014 reference logo.

### 21.2 Logo comparison

Combine the custom and curated logo images into a comparison figure.

The profiles are compared for conserved sequence patterns without assuming direct positional equivalence.

### 21.3 Quantitative residue conservation

For each position in the trimmed structural alignment:

1. Count gap characters.
2. Count nongap amino acid residues.
3. Calculate residue frequencies.
4. Identify characteristic cysteine positions.
5. Identify additional highly conserved residues.
6. Record the conservation statistics.

### Frequency calculation

```text
Residue frequency (%) =
100 × Residue count / Nongap residue count
```

The calculated frequencies describe the observed alignment.

They are not equivalent to HMM emission probabilities, which are estimated using the HMMER parameterization procedure.

### Outputs

```text
kunitz_residue_conservation.tsv
kunitz_logo_comparison.png
```

[Sequence conservation files](./RESULTS/Sequence_Logo/)

---

## 22. Taxonomic Analysis

**Inputs:**

```text
positive_kunitz.fasta
training_like_positive.ids
kunitz.hmm
```

Additional inputs include the full-benchmark prediction tables.

### 22.1 Taxonomic metadata retrieval

Retrieve organism and taxonomic lineage information for the complete original annotated positive dataset.

Assign proteins to the taxonomic groups used in the notebook.

### 22.2 Training-like protein recovery

Extract the previously excluded training-like positive sequences.

Search these sequences against the fixed HMM using the project search-space convention.

Store their scores and predicted labels separately.

### 22.3 Annotated protein prediction mapping

Combine:

- Predictions for the filtered annotated positive proteins.
- Predictions for previously excluded training-like positives.
- Taxonomic metadata for the complete annotated dataset.

Protein fragments are retained in this descriptive analysis.

### 22.4 Additional HMM hits

Identify proteins without PF00014 annotation that satisfy the final operational threshold.

Retrieve the corresponding UniProt metadata and taxonomic classifications.

Record fragment status and available domain annotations.

### 22.5 Taxonomic aggregation

For each taxonomic group, calculate:

```text
Annotated count =
Number of PF00014-annotated proteins

Detected annotated count =
Number of annotated proteins predicted positive

Additional hit count =
Number of predicted positives without PF00014 annotation

Predicted count =
Detected annotated count + Additional hit count
```

Generate the annotated-versus-predicted taxonomic comparison.

This analysis is descriptive and is kept separate from the fragment-free benchmark performance calculations.

### Outputs

```text
training_like_predictions.tbl
training_like_predictions.log
training_like_predictions.tsv

kunitz_taxonomy_full_398.tsv
kunitz_taxonomy_summary.tsv
kunitz_taxonomy_distribution.png
kunitz_taxonomy_distribution.pdf

kunitz_taxonomy_predictions_398.tsv
kunitz_taxonomy_comparison.tsv

kunitz_non_annotated_hits.tsv
kunitz_non_annotated_metadata.tsv

kunitz_taxonomy_final_comparison.tsv
kunitz_taxonomy_final_comparison.png
kunitz_taxonomy_final_comparison.pdf
```

[Taxonomic analysis files](./RESULTS/Taxonomic_Analysis/)

---

## 23. Output Validation and Backup

### File validation

The notebook checks the existence of the principal generated files before final backup and publication.

The validation includes:

- Structural dataset files.
- Representative structure identifiers.
- Final alignment.
- Profile HMM.
- Training consistency tables.
- Preliminary evaluation files.
- Final evaluation files.
- Biological error investigation files.
- Sequence conservation outputs.
- Taxonomic analysis outputs.

### Backup

Selected final outputs are copied to:

```text
/content/drive/MyDrive/Kunitz-BPTI-HMM/fragment_free_results/
```

Taxonomic analysis files are stored in the corresponding taxonomic analysis subdirectory.

The validation procedure and backup file list are provided in the final notebook.

### Repository export

Selected files are organized into thematic GitHub directories.

The export procedure copies generated files without modifying their original computational contents.

Repository organization and direct access to the principal outputs are provided in [README.md](./README.md).

---

## 24. Reproducibility Requirements

### Required original inputs

```text
pdb_report.csv
positive_kunitz.fasta
negative_kunitz.fasta
```

The original logo images are also required to regenerate the combined sequence-logo figure.

### Execution requirements

- Google Colab or an equivalent computational environment.
- Access to the required input datasets.
- Installed computational dependencies.
- Internet access for external database queries.
- Compilation support where required by structural alignment tools.
- Consistent software and parameter settings.

### Execution order

Run the computational notebook sequentially, following the documented workflow stages.

Files stored in GitHub subdirectories must be copied to the expected working directory, or the notebook paths must be adjusted accordingly.

### Reproducibility considerations

Exact reconstruction of the benchmark requires the original Swiss-Prot sequence datasets because the initial database release and download date were not recorded.

The reconstructed UniProt queries describe the intended benchmark definitions but may retrieve different sequence counts from a later database release.

Saved computational outputs are included in the notebook.

A fully independent end-to-end execution in a completely fresh runtime has not been verified.

---

[Return to project overview](./README.md) · [Open computational notebook](./NOTEBOOK/)
