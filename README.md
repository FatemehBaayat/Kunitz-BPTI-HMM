<p align="center">
  <img src="./kunitz_banner.png" width="100%">
  <br>
  <sub>Adapted from <a href="https://doi.org/10.3390/ijms232314785">Protein 3D Hydration: A Case of Bovine Pancreatic Trypsin Inhibitor (2022), Fig. 1</a> · CC BY 4.0</sub>
</p>


# Kunitz-BPTI-HMM

### Structure-guided protein domain recognition

**Structural Bioinformatics · Computational Biology · Protein Family Modeling**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/NOTEBOOK/Kunitz_BPTI_HMM_workflow.ipynb)
[![Pfam](https://img.shields.io/badge/Pfam-PF00014-345B80)](https://www.ebi.ac.uk/interpro/entry/pfam/PF00014/)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![HMMER](https://img.shields.io/badge/HMMER-3.4-397D73)

---

[Abstract](#abstract) · [Methodology](#methodology) · [Results](#results) · [Biological Interpretation](#biological-interpretation) · [Repository](#repository-organization) · [Reproducibility](#reproducibility)

| Structural representatives | HMM match states | Final benchmark MCC | Training consistency |
|:---:|:---:|:---:|:---:|
| **14** | **56** | **0.992884** | **14/14** |

---

## Abstract

Kunitz/BPTI domains are compact protein domains whose characteristic fold is commonly stabilized by three disulfide bonds. Their roles in protease inhibition, host defense and coagulation make them relevant to functional annotation, pharmaceutical research and protein engineering.

This project integrates structural alignment, profile Hidden Markov Model (HMM) construction and sequence-based classification to identify Kunitz/BPTI domains (Pfam PF00014).

Fourteen representative structures were selected from 233 validated PDB chains and used to construct a 56-match-state profile HMM.

On the final fragment-free Swiss-Prot benchmark, the model achieved an MCC of **0.992884** and an F1-score of **0.992888** at an operational E-value threshold of `1e-3`.

Complementary analyses examined threshold stability, classification errors, residue conservation and taxonomic distribution.

**Keywords:** Kunitz/BPTI · Profile HMM · Structural Alignment · Protein Domain Prediction · HMMER · Swiss-Prot

### Structural Reference

The experimentally determined Kunitz structure PDB 1AAP is among the structural representatives used in this project.

- [PDB 1AAP — Structural information](https://www.rcsb.org/structure/1AAP)
- [Interactive 3D molecular structure](https://www.rcsb.org/3d-view/1AAP)
- [Pfam PF00014 — Protein family information](https://www.ebi.ac.uk/interpro/entry/pfam/PF00014/)

---

## Methodology

### Computational Workflow

```text
PDB structure selection
233 validated PDB chains
              |
              v
MMseqs2 clustering
14 representative structures
              |
              v
Structural alignment and quality control
mTM-align / TM-align
              |
              v
Alignment trimming
93 to 56 columns
              |
              v
Profile HMM construction
HMMER / 56 match states
              |
              v
Training consistency test
14 of 14 sequences detected
              |
              v
Swiss-Prot benchmark preparation
Training-like sequence exclusion
              |
              v
Preliminary evaluation
Protein fragment exclusion
              |
              v
Final threshold optimization
Repeated cross-validation
              |
              v
Biological interpretation
Errors / Conservation / Taxonomy
```

*Figure 1. Overview of the computational workflow, from structural dataset preparation to biological interpretation.*

The complete computational implementation is available in the [Jupyter notebook](./NOTEBOOK/Kunitz_BPTI_HMM_workflow.ipynb).

Detailed methodological descriptions, parameters and commands are provided in [WORKFLOW.md](./WORKFLOW.md).

### 1. Structural Dataset Selection

The initial RCSB PDB search considered the following criteria:

- Pfam annotation: PF00014.
- Experimental resolution: 3.5 Å or better.
- Polymer entity sequence length: 45–80 amino acids.

The initial search contained 135 PDB entries. Chain-level validation, sequence filtering and duplicate removal produced 233 validated PDB-derived sequences.

Three MMseqs2 clustering configurations were compared:

| Sequence identity | Coverage | Representatives |
|:---:|:---:|:---:|
| 80% | 80% | 11 |
| **90%** | **90%** | **14** |
| 95% | 95% | 20 |

The 90% identity and coverage configuration was selected to reduce sequence redundancy while retaining sufficient structural diversity.

### 2. Structural Alignment and HMM Development

Multiple structural alignment was performed using mTM-align, followed by additional pairwise structural quality control using TM-align.

| Parameter | Result |
|---|---:|
| Initial PDB entries | 135 |
| Validated PDB chains | 233 |
| Structural representatives | 14 |
| Pairwise structural comparisons | 91 |
| Excluded structural outliers | 0 |
| Global TM-score | 0.904164 |
| Original alignment columns | 93 |
| Trimmed alignment columns | 56 |
| HMM match states | 56 |
| Effective sequence number | 1.71 |
| Relative entropy per position | 0.994 |

All 14 representative structures were retained following structural quality control.

Experimentally modified variants with noncanonical cysteine patterns were investigated and retained based on their structural similarity to the Kunitz fold.

Alignment columns containing more than 50% gaps were removed before HMM construction.

The final profile HMM was constructed using HMMER:

```bash
hmmbuild --amino -n Kunitz_BPTI kunitz.hmm alignment_clean_trimmed.fasta
```

### 3. Training Consistency

All 14 training sequences were successfully recognized by the constructed HMM.

![Training consistency](https://img.shields.io/badge/Training_Consistency-14%2F14-397D73?style=flat-square)

| Measure | Result |
|---|---:|
| Detected training sequences | 14/14 |
| Detection rate | 100% |
| Minimum E-value | 4.0e-31 |
| Maximum E-value | 2.8e-22 |

This analysis assesses internal model consistency rather than independent predictive performance.

**Related outputs:**

- [Final profile HMM](./RESULTS/HMM/kunitz.hmm)
- [Trimmed structural alignment](./DATA/Alignment/alignment_clean_trimmed.fasta)
- [Training consistency results](./RESULTS/HMM/training_consistency_final.tsv)
- [Structural metadata](./RESULTS/Structural_Validation/structure_metadata_check.tsv)
- [Structural variant analysis](./RESULTS/Structural_Validation/structure_variant_check.tsv)

### 4. Benchmark Design

Reviewed UniProtKB/Swiss-Prot sequences were classified according to the presence or absence of PF00014 annotation.

The initial datasets contained 398 annotated positive proteins and 574,229 proteins without PF00014 annotation.

Seventeen training-like positive proteins were identified using BLASTP-based sequence similarity filtering and excluded from performance evaluation.

Protein fragments were subsequently removed to construct the final evaluation datasets.

| Benchmark | Positives | Negatives |
|---|---:|---:|
| Preliminary full | 381 | 574,229 |
| Preliminary hard-balanced | 381 | 381 |
| Final fragment-free full | 352 | 564,961 |
| Final fragment-free hard-balanced | 352 | 352 |

The hard-negative benchmark was constructed using sequence-length and cysteine-composition criteria to select more challenging negative examples.

### 5. HMM Search and Threshold Optimization

Benchmark sequences were searched against the constructed profile HMM using HMMER.

```bash
hmmsearch --max -Z 1000 --tblout output.tbl kunitz.hmm input.fasta
```

The best-domain E-value was used as the classification score.

A fixed reference search-space size of 1,000 was specified using `-Z 1000` to maintain a consistent E-value scaling convention across benchmark evaluations.

Sequences with no reported hit were retained in the evaluation and assigned a placeholder E-value of 100.

Matthews correlation coefficient (MCC) was used as the primary threshold optimization metric.

---

## Results

### Final Fragment-Free Benchmark

![MCC](https://img.shields.io/badge/MCC-0.992884-397D73?style=flat-square)
![F1 Score](https://img.shields.io/badge/F1_Score-0.992888-397D73?style=flat-square)
![Threshold](https://img.shields.io/badge/E--value_Threshold-1e--3-345B80?style=flat-square)

| Performance metric | Full benchmark |
|---|---:|
| Positive proteins | 352 |
| Negative proteins | 564,961 |
| Operational threshold | 1e-3 |
| True positives | 349 |
| True negatives | 564,959 |
| False positives | 2 |
| False negatives | 3 |
| Sensitivity | 0.991477 |
| Specificity | 0.999996 |
| Precision | 0.994302 |
| **F1-score** | **0.992888** |
| **MCC** | **0.992884** |

The operational threshold was optimized on the final full benchmark.

The hard-balanced benchmark was additionally evaluated to investigate model performance against more challenging negative sequences.

Detailed results for both benchmarks are available in the [final benchmark comparison](./RESULTS/Final_Evaluation/final_comparison_no_fragments.tsv).

### Benchmark Performance Visualization

![Final fragment-free evaluation](./RESULTS/Final_Evaluation/final_fragment_free_evaluation.png)

*Figure 2. Final fragment-free benchmark evaluation, including threshold optimization, classification performance, prediction errors and threshold-selection stability.*

[View evaluation results](./RESULTS/Final_Evaluation/) · [Download figure PDF](./RESULTS/Final_Evaluation/final_fragment_free_evaluation.pdf)

### Confusion Matrix

Rows represent true classes, and columns represent predicted classes.

| Actual class | Predicted negative | Predicted positive |
|---|:---:|:---:|
| Negative | **564,959** | 2 |
| Positive | 3 | **349** |

### Effect of Fragment Exclusion

| Metric | With fragments | Without fragments |
|---|---:|---:|
| Positive proteins | 381 | 352 |
| Negative proteins | 574,229 | 564,961 |
| Optimized threshold | 1e-5 | 1e-3 |
| True positives | 376 | 349 |
| False positives | 1 | 2 |
| False negatives | 5 | 3 |
| MCC | 0.992093 | 0.992884 |
| F1-score | 0.992084 | 0.992888 |
| Held-out mean MCC | 0.989031 | 0.989441 |
| Held-out MCC SD | 0.004773 | 0.003634 |
| Modal threshold frequency | 57/100 | 29/100 |

Fragment exclusion was associated with a small increase in MCC and a 23.9% reduction in the observed standard deviation of held-out MCC.

However, numerical threshold selection became less concentrated.

These differences are descriptive because the threshold-selection and cross-validation conditions were not identical.

### Threshold Cross-validation

Threshold-selection stability was assessed using:

- 50 repetitions of stratified two-fold cross-validation.
- 100 held-out evaluations.
- MCC-based threshold optimization.

| Final held-out MCC | Result |
|---|---:|
| Mean | **0.989441** |
| Standard deviation | 0.003634 |

Cross-validation assessed threshold selection for the fixed HMM rather than independently retraining the HMM in each fold.

**Related outputs:**

- [Final benchmark comparison](./RESULTS/Final_Evaluation/final_comparison_no_fragments.tsv)
- [Full threshold optimization](./RESULTS/Final_Evaluation/threshold_optimization_full_no_fragments.tsv)
- [Hard threshold optimization](./RESULTS/Final_Evaluation/threshold_optimization_hard_no_fragments.tsv)
- [Repeated cross-validation results](./RESULTS/Final_Evaluation/threshold_cross_validation_full_no_fragments.tsv)
- [Preliminary evaluation](./RESULTS/Preliminary_Evaluation/)

---

## Biological Interpretation

### 1. Classification Error Analysis

Classification errors were investigated using UniProt annotations, domain characteristics, cysteine counts and HMM alignment coverage.

| Analysis | UniProt accessions |
|---|---|
| Preliminary false positive | [P84555](https://www.uniprot.org/uniprotkb/P84555/entry) |
| Final apparent false positives | [Q09JW3](https://www.uniprot.org/uniprotkb/Q09JW3/entry), [Q09JW4](https://www.uniprot.org/uniprotkb/Q09JW4/entry) |
| Final false negatives | A0A1Q1NL17, O62247, D3GGZ8 |
| Recovered preliminary false negatives | Q8MVC4, Q8WPG5 |

The two final apparent false positives possess InterPro annotations supporting Kunitz superfamily membership despite the absence of PF00014 annotation.

Original benchmark labels were retained to preserve consistency with the PF00014-based gold standard.

#### Recovered Preliminary False Negatives

Seven annotated domains from two recovered preliminary false negatives were investigated individually.

| Protein | Organism | Annotated Kunitz domains |
|---|---|---:|
| [Q8MVC4](https://www.uniprot.org/uniprotkb/Q8MVC4/entry) | *Ixodes scapularis* | 5 |
| [Q8WPG5](https://www.uniprot.org/uniprotkb/Q8WPG5/entry) | *Ornithodoros kalahariensis* | 2 |
| **Total** | | **7** |

The individual domains exhibited substantial variation in HMM recognition, alignment coverage and cysteine counts.

These observations illustrate potential contributions of sequence divergence, partial profile alignment and differences in residue conservation to domain detection.

Domain-level E-values were not treated as directly interchangeable with the original full-protein benchmark scores.

[Biological error analysis](./RESULTS/Biological_Error_Analysis/) · [Recovered domain comparison](./RESULTS/Biological_Error_Analysis/recovered_fn_domain_comparison.tsv)

### 2. Sequence Conservation

![Kunitz HMM and Pfam sequence logo comparison](./RESULTS/Sequence_Logo/kunitz_logo_comparison.png)

*Figure 3. Comparison of the custom structure-based Kunitz profile HMM and the curated Pfam PF00014 sequence logo.*

Quantitative residue conservation analysis investigated six characteristic cysteine positions and additional conserved amino acids.

| Conserved residue | Trimmed alignment position |
|---|---:|
| Phenylalanine (F) | 33 |
| Tyrosine (Y) | 35 |
| Glycine (G) | 36 |
| Glycine (G) | 37 |
| Asparagine (N) | 43 |

These five residues were conserved across all 14 representative sequences.

Direct one-to-one positional equivalence between the custom and Pfam profiles was not assumed because the underlying models have different lengths and alignments.

[Sequence logo results](./RESULTS/Sequence_Logo/) · [Residue conservation table](./RESULTS/Sequence_Logo/kunitz_residue_conservation.tsv)

### 3. Taxonomic Distribution

A separate descriptive analysis was performed using the complete annotated dataset, including protein fragments and the 17 previously excluded training-like sequences.

| Annotated proteins | Annotated proteins detected | Total HMM predictions |
|:---:|:---:|:---:|
| **398** | **395** | **402** |

![Taxonomic distribution comparison](./RESULTS/Taxonomic_Analysis/kunitz_taxonomy_final_comparison.png)

*Figure 4. Comparison of annotated PF00014 proteins and HMM-predicted proteins across taxonomic groups.*

| Taxonomic group | Annotated | HMM predicted |
|---|---:|---:|
| Chordata | 223 | 224 |
| Arthropoda | 95 | 99 |
| Cnidaria | 57 | 58 |
| Mollusca | 16 | 16 |
| Nematoda | 6 | 4 |
| Annelida | 1 | 1 |
| **Total** | **398** | **402** |

All 17 training-like proteins were successfully detected.

Protein fragments and training-like sequences were included in this separate descriptive analysis, but not in the final benchmark performance calculations.

The predicted taxonomic distribution showed substantial agreement with the annotated Swiss-Prot distribution.

[Taxonomic analysis](./RESULTS/Taxonomic_Analysis/) · [Download figure PDF](./RESULTS/Taxonomic_Analysis/kunitz_taxonomy_final_comparison.pdf)

---

## Repository Organization

```text
Kunitz-BPTI-HMM/
|
|-- DATA/
|   |-- PDB/
|   |   |-- Representative_Chains/
|   |-- Alignment/
|   |-- Benchmark/
|
|-- NOTEBOOK/
|   |-- Kunitz_BPTI_HMM_workflow.ipynb
|
|-- RESULTS/
|   |-- HMM/
|   |-- Structural_Validation/
|   |-- Preliminary_Evaluation/
|   |-- Final_Evaluation/
|   |-- Biological_Error_Analysis/
|   |-- Sequence_Logo/
|   |-- Taxonomic_Analysis/
|
|-- README.md
|-- WORKFLOW.md
```

### Principal Research Outputs

| Resource | Access |
|---|---|
| Computational notebook | [View notebook](./NOTEBOOK/) |
| Detailed methodology | [View workflow](./WORKFLOW.md) |
| Trained profile HMM | [kunitz.hmm](./RESULTS/HMM/kunitz.hmm) |
| Structural sequence alignment | [FASTA alignment](./DATA/Alignment/alignment_clean_trimmed.fasta) |
| Structural validation | [Validation results](./RESULTS/Structural_Validation/) |
| Final benchmark comparison | [Benchmark table](./RESULTS/Final_Evaluation/final_comparison_no_fragments.tsv) |
| Biological interpretation | [Error analysis](./RESULTS/Biological_Error_Analysis/) |
| Sequence conservation | [Conservation results](./RESULTS/Sequence_Logo/) |
| Taxonomic distribution | [Taxonomic results](./RESULTS/Taxonomic_Analysis/) |

---

## Reproducibility

The project was developed using Python and Google Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/NOTEBOOK/Kunitz_BPTI_HMM_workflow.ipynb)

### Execution

1. Open the notebook in Google Colab.
2. Mount Google Drive.
3. Prepare the required PDB and Swiss-Prot input datasets.
4. Execute the notebook sequentially.
5. Provide externally generated sequence logo images when required.
6. Inspect the exported alignments, models, tables and figures.

The expected working directory is:

```text
/content/Kunitz-BPTI-HMM/
```

The corresponding Google Drive directory is:

```text
/content/drive/MyDrive/Kunitz-BPTI-HMM/
```

### Required Input Files

The original workflow requires the relevant input datasets, including:

```text
pdb_report.csv
positive_kunitz.fasta
negative_kunitz.fasta
```

The sequence logo comparison also requires the externally generated logo images.

Files organized within GitHub subdirectories must be copied into the expected working directory, or the notebook paths must be adjusted accordingly.

### Reproducibility Statement

The original Swiss-Prot download date and release were not recorded. Equivalent retrieval queries and subsequent metadata retrieval information are documented in the notebook.

Exact reproduction of the reported benchmark counts requires access to the original input datasets.

Internet access is required for software installation and database queries.

A complete independent fresh-runtime reproduction has not been verified.

---

## Resources

### Databases and Computational Tools

| Resource | Application |
|---|---|
| [RCSB Protein Data Bank](https://www.rcsb.org/) | Experimental protein structures |
| [UniProtKB/Swiss-Prot](https://www.uniprot.org/) | Reviewed benchmark sequences |
| [Pfam PF00014](https://www.ebi.ac.uk/interpro/entry/pfam/PF00014/) | Protein family annotation |
| [InterPro](https://www.ebi.ac.uk/interpro/) | Biological domain interpretation |
| [MMseqs2](https://github.com/soedinglab/MMseqs2) | Sequence clustering |
| [mTM-align](https://yanglab.qd.sdu.edu.cn/mTM-align) | Multiple structural alignment |
| [TM-align](https://zhanggroup.org/TM-align/) | Structural quality control |
| [HMMER](http://hmmer.org/) | Profile HMM construction and search |
| [BLAST+](https://blast.ncbi.nlm.nih.gov/) | Training-like sequence identification |
| [Skylign](https://skylign.org/) | Sequence logo visualization |

### Python Environment

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Biopython](https://img.shields.io/badge/Biopython-397D73)
![Matplotlib](https://img.shields.io/badge/Matplotlib-345B80)

---

## Limitations

The following methodological and biological limitations should be considered when interpreting the reported results:

- The structural training dataset contains only 14 representative structures.
- Experimentally modified variants may influence conservation patterns.
- Negative class labels depend on the absence of PF00014 annotation.
- Training-like sequence exclusion does not guarantee complete evolutionary independence.
- The operational threshold was optimized on the evaluation benchmark.
- Cross-validation evaluates threshold selection rather than HMM retraining.
- E-values depend on the specified HMMER search-space convention (`-Z 1000`).
- Taxonomic distributions reflect Swiss-Prot representation and annotation coverage.
- Biological error analysis does not establish experimentally confirmed domain membership.

Independent external validation is required to establish generalization beyond the evaluated benchmarks.

---

## Conclusion

The structure-guided Kunitz/BPTI profile HMM successfully recognized all 14 training sequences and achieved an MCC of **0.992884** on the final fragment-free Swiss-Prot benchmark.

Structural, statistical and biological analyses provided complementary insights into protein domain recognition, threshold stability, sequence conservation and taxonomic distribution.

Future work could include expansion of the structural dataset, alternative HMM configurations and independent external validation.

---

**Kunitz-BPTI-HMM**

*Structural Bioinformatics · Computational Biology · Protein Domain Prediction*

[Back to top](#kunitz-bpti-hmm)
