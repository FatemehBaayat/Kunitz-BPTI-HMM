
# Kunitz-BPTI-HMM

### Structure-guided protein domain recognition

**Structural Bioinformatics · Computational Biology · Protein Family Modeling**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/NOTEBOOK/Kunitz_BPTI_HMM_workflow.ipynb)
[![Pfam](https://img.shields.io/badge/Pfam-PF00014-345B80)](https://www.ebi.ac.uk/interpro/entry/pfam/PF00014/)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![HMMER](https://img.shields.io/badge/HMMER-3.4-397D73)

<p align="center">
  <img src="https://commons.wikimedia.org/wiki/Special:FilePath/1aap_bio_r_500.jpg" width="300" alt="Experimental Kunitz domain structure">
</p>

<p align="center">
  <em>Experimental Kunitz domain structure — PDB 1AAP, RCSB Protein Data Bank.</em>
</p>

[Explore the protein in 3D](https://www.rcsb.org/3d-view/1AAP)

---

[Abstract](#abstract) · [Methodology](#methodology) · [Results](#results) · [Biological Interpretation](#biological-interpretation) · [Reproducibility](#reproducibility) · [Resources](#resources)

| Structural representatives | HMM match states | Final benchmark MCC | Training consistency |
|:---:|:---:|:---:|:---:|
| **14** | **56** | **0.992884** | **14/14** |

## Abstract

Kunitz/BPTI domains are compact protein domains whose characteristic fold is commonly stabilized by three disulfide bonds. Their roles in protease inhibition, host defense and coagulation make them relevant to functional annotation, pharmaceutical research and protein engineering.

This project integrates structural alignment, profile Hidden Markov Model (HMM) construction and sequence-based classification to identify Kunitz/BPTI domains (Pfam PF00014).

Fourteen representative structures were selected from 233 validated PDB chains and used to construct a 56-match-state profile HMM.

On the final fragment-free Swiss-Prot benchmark, the model achieved an MCC of **0.992884** and an F1-score of **0.992888** at an operational E-value threshold of `1e-3`.

Complementary analyses examined threshold stability, classification errors, residue conservation and taxonomic distribution.

**Keywords:** Kunitz/BPTI · Profile HMM · Structural Alignment · Protein Domain Prediction · HMMER · Swiss-Prot

---

## Methodology

### Computational Workflow

```mermaid
flowchart TD
    subgraph S["I. Structural Dataset"]
        A["RCSB PDB: PF00014"] --> B["233 validated chains"]
        B --> C["MMseqs2: 90% identity / coverage"]
        C --> D["14 representative structures"]
    end

    subgraph M["II. Model Construction"]
        E["mTM-align structural alignment"] --> F["TM-align quality control"]
        F --> G["Alignment trimming: 93 to 56 columns"]
        G --> H["HMMER profile construction"]
        H --> I["Training consistency: 14/14"]
    end

    subgraph V["III. Benchmark Evaluation"]
        J["Reviewed Swiss-Prot sequences"] --> K["Training-like sequence exclusion"]
        K --> L["Preliminary evaluation"]
        L --> N["Fragment exclusion"]
        N --> O["Final threshold optimization"]
        O --> P["Repeated cross-validation"]
    end

    subgraph R["IV. Biological Interpretation"]
        Q["Classification error analysis"]
        T["Residue conservation"]
        U["Taxonomic distribution"]
    end

    D --> E
    I --> J
    P --> Q
    P --> T
    P --> U

    classDef structural fill:#EAF0F5,stroke:#64829C,color:#203D55;
    classDef model fill:#E5EEF4,stroke:#517A99,color:#203D55;
    classDef evaluation fill:#E5F0ED,stroke:#51877C,color:#254D45;
    classDef biological fill:#F0EDE7,stroke:#9C8A6B,color:#554A36;

    class A,B,C,D structural;
    class E,F,G,H,I model;
    class J,K,L,N,O,P evaluation;
    class Q,T,U biological;
```

*Figure 1. Overview of the structure-guided computational workflow, from structural dataset preparation to biological interpretation.*

The complete computational implementation is available in the [Jupyter notebook](./NOTEBOOK/Kunitz_BPTI_HMM_workflow.ipynb).

Detailed methodological descriptions, parameters and commands are provided in [WORKFLOW.md](./WORKFLOW.md).

### Structural Dataset and HMM Development

| Parameter | Result |
|---|---:|
| Initial PDB entries | 135 |
| Validated PDB chains | 233 |
| MMseqs2 identity / coverage | 90% / 90% |
| Structural representatives | 14 |
| Pairwise structural comparisons | 91 |
| Excluded structural outliers | 0 |
| Global TM-score | 0.904164 |
| Original alignment columns | 93 |
| Trimmed alignment columns | 56 |
| HMM match states | 56 |
| Effective sequence number | 1.71 |
| Relative entropy per position | 0.994 |

All 14 representative structures were retained following pairwise structural quality control.

Experimentally modified variants with noncanonical cysteine patterns were investigated and retained based on their structural similarity.

Alignment columns containing more than 50% gaps were removed before HMM construction.

### Training Consistency

All 14 training sequences were successfully recognized by the constructed HMM.

| Measure | Result |
|---|---:|
| Detected training sequences | 14/14 |
| Minimum E-value | 4.0e-31 |
| Maximum E-value | 2.8e-22 |

This analysis assesses internal model consistency rather than independent predictive performance.

[Profile HMM](./RESULTS/HMM/kunitz.hmm) · [Structural alignment](./DATA/Alignment/alignment_clean_trimmed.fasta) · [Consistency results](./RESULTS/HMM/training_consistency_final.tsv)

### Benchmark Design

Reviewed UniProtKB/Swiss-Prot sequences were classified according to the presence or absence of PF00014 annotation.

Seventeen training-like positive proteins were excluded using BLASTP-based sequence similarity filtering. Protein fragments were subsequently removed to construct the final evaluation datasets.

| Benchmark | Positives | Negatives |
|---|---:|---:|
| Preliminary full | 381 | 574,229 |
| Preliminary hard-balanced | 381 | 381 |
| Final fragment-free full | 352 | 564,961 |
| Final fragment-free hard-balanced | 352 | 352 |

The hard-negative benchmark was constructed using sequence-length and cysteine-composition criteria.

The best-domain E-value was used as the classification score, with a fixed HMMER reference search-space convention (`-Z 1000`).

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

Detailed results for the full and hard-balanced benchmarks are available in the [final benchmark comparison](./RESULTS/Final_Evaluation/final_comparison_no_fragments.tsv).

### Benchmark Performance Visualization

![Final fragment-free evaluation](./RESULTS/Final_Evaluation/final_fragment_free_evaluation.png)

*Figure 2. Final fragment-free benchmark evaluation, including threshold optimization, classification performance, prediction errors and threshold-selection stability.*

[View evaluation results](./RESULTS/Final_Evaluation/) · [Figure PDF](./RESULTS/Final_Evaluation/final_fragment_free_evaluation.pdf)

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

Threshold-selection stability was assessed using 50 repetitions of stratified two-fold cross-validation, producing 100 held-out evaluations.

| Final held-out MCC | Result |
|---|---:|
| Mean | 0.989441 |
| Standard deviation | 0.003634 |

Cross-validation assessed threshold selection for the fixed HMM rather than independently retraining the HMM in each fold.

[Cross-validation results](./RESULTS/Final_Evaluation/threshold_cross_validation_full_no_fragments.tsv)

---

## Biological Interpretation

### Classification Error Analysis

Classification errors were investigated using UniProt annotations, domain characteristics, cysteine counts and HMM alignment coverage.

| Analysis | UniProt accessions |
|---|---|
| Preliminary false positive | P84555 |
| Final apparent false positives | Q09JW3, Q09JW4 |
| Final false negatives | A0A1Q1NL17, O62247, D3GGZ8 |
| Recovered preliminary false negatives | Q8MVC4, Q8WPG5 |

The two final apparent false positives possess InterPro annotations supporting Kunitz superfamily membership despite the absence of PF00014 annotation.

Seven annotated domains from the two recovered preliminary false negatives were investigated individually.

The results illustrate potential contributions of sequence divergence, partial HMM coverage and differences in residue conservation to domain detection.

Original benchmark labels were retained to preserve consistency with the PF00014-based gold standard.

<details>
<summary><b>Recovered preliminary false negatives</b></summary>

| Protein | Organism | Annotated Kunitz domains |
|---|---|---:|
| [Q8MVC4](https://www.uniprot.org/uniprotkb/Q8MVC4/entry) | *Ixodes scapularis* | 5 |
| [Q8WPG5](https://www.uniprot.org/uniprotkb/Q8WPG5/entry) | *Ornithodoros kalahariensis* | 2 |

The individual domains exhibited substantial variation in HMM recognition and alignment coverage.

Domain-level E-values were not treated as directly interchangeable with the original full-protein benchmark scores.

</details>

[Biological error analysis](./RESULTS/Biological_Error_Analysis/) · [Recovered domain comparison](./RESULTS/Biological_Error_Analysis/recovered_fn_domain_comparison.tsv)

### Sequence Conservation

![Kunitz HMM and Pfam sequence logo comparison](./RESULTS/Sequence_Logo/kunitz_logo_comparison.png)

*Figure 3. Comparison of the custom structure-based Kunitz profile HMM and the curated Pfam PF00014 sequence logo.*

Quantitative residue conservation analysis investigated six characteristic cysteine positions and additional conserved amino acids.

Fully conserved residues in the trimmed structural alignment included F33, Y35, G36, G37 and N43.

Direct one-to-one positional equivalence between the custom and Pfam profiles was not assumed.

[Residue conservation table](./RESULTS/Sequence_Logo/kunitz_residue_conservation.tsv)

### Taxonomic Distribution

![Taxonomic distribution comparison](./RESULTS/Taxonomic_Analysis/kunitz_taxonomy_final_comparison.png)

*Figure 4. Comparison of annotated PF00014 proteins and HMM-predicted proteins across taxonomic groups.*

| Annotated proteins | Annotated proteins detected | Total HMM predictions |
|:---:|:---:|:---:|
| 398 | 395 | 402 |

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

[Taxonomic analysis](./RESULTS/Taxonomic_Analysis/) · [Figure PDF](./RESULTS/Taxonomic_Analysis/kunitz_taxonomy_final_comparison.pdf)

---

## Repository Organization

```text
Kunitz-BPTI-HMM/
│
├── DATA/
│   ├── PDB/
│   │   └── Representative_Chains/
│   ├── Alignment/
│   └── Benchmark/
│
├── NOTEBOOK/
│   └── Kunitz_BPTI_HMM_workflow.ipynb
│
├── RESULTS/
│   ├── HMM/
│   ├── Structural_Validation/
│   ├── Preliminary_Evaluation/
│   ├── Final_Evaluation/
│   ├── Biological_Error_Analysis/
│   ├── Sequence_Logo/
│   └── Taxonomic_Analysis/
│
├── README.md
└── WORKFLOW.md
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

The original workflow requires the relevant input datasets, including `pdb_report.csv`, `positive_kunitz.fasta` and `negative_kunitz.fasta`.

Files organized within GitHub subdirectories must be copied into the expected working directory, or the notebook paths must be adjusted accordingly.

### Reproducibility Statement

The original Swiss-Prot download date and release were not recorded. Equivalent retrieval queries and subsequent metadata retrieval information are documented in the notebook.

Exact reproduction of the reported benchmark counts requires access to the original input datasets.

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

<details>
<summary><b>Methodological and biological considerations</b></summary>

- The structural training dataset contains 14 representative structures.
- Experimentally modified variants may influence conservation patterns.
- Negative class labels depend on the absence of PF00014 annotation.
- Training-like sequence exclusion does not guarantee complete evolutionary independence.
- The operational threshold was optimized on the evaluation benchmark.
- Cross-validation evaluates threshold selection rather than HMM retraining.
- E-values depend on the specified HMMER search-space convention.
- Taxonomic distributions reflect Swiss-Prot representation and annotation coverage.
- Biological error analysis does not establish experimentally confirmed domain membership.

Independent external validation is required to establish generalization beyond the evaluated benchmarks.

</details>

## Conclusion

The structure-guided Kunitz/BPTI profile HMM successfully recognized all 14 training sequences and achieved an MCC of 0.992884 on the final fragment-free Swiss-Prot benchmark.

Structural, statistical and biological analyses provided complementary insights into protein domain recognition, threshold stability, sequence conservation and taxonomic distribution.

Future work could include expansion of the structural dataset, alternative HMM configurations and independent external validation.

---

<p align="center">
  <strong>Kunitz-BPTI-HMM</strong>
  <br>
  <em>Structural Bioinformatics · Computational Biology · Protein Domain Prediction</em>
  <br><br>
  <a href="#kunitz-bpti-hmm">Back to top</a>
</p>
