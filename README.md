\<div align="center">

# Kunitz-BPTI-HMM

### Structure-Based Protein Domain Prediction

**A profile Hidden Markov Model for the Kunitz/BPTI domain (PF00014)**



\


\<img src="[https://cdn.rcsb.org/images/structures/1aap_chain-A.jpeg](https://cdn.rcsb.org/images/structures/1aap_chain-A.jpeg)" width="270" alt="Kunitz protein structure">

*Representative Kunitz fold — [PDB 1AAP](https://www.rcsb.org/structure/1AAP), RCSB PDB.*



[Overview](#overview) · [Workflow](#workflow) · [Results](#results) · [Repository](#repository-structure) · [Reproducibility](#reproducibility)

---

| Training structures | HMM match states |  Final MCC | Training consistency |
| :-----------------: | :--------------: | :--------: | :------------------: |
|        **14**       |      **56**      | **0.9929** |       **100%**       |

\</div>

---

## Overview

This project presents a structure-based computational workflow for constructing and evaluating a profile Hidden Markov Model (HMM) for the **Kunitz/BPTI protease inhibitor domain (Pfam PF00014)**.

The model was constructed using experimentally determined protein structures from the Protein Data Bank and evaluated against reviewed UniProtKB/Swiss-Prot protein sequences.

The analysis integrates structural bioinformatics, sequence analysis, statistical evaluation and biological interpretation.

### Biological Significance

Kunitz/BPTI domains are compact protein domains typically stabilized by three disulfide bonds. Many members of the family function as serine protease inhibitors and participate in coagulation regulation, fibrinolysis, inflammation and host defense.

Their structural stability and functional diversity make them relevant to protein engineering, pharmaceutical research and computational protein annotation.

---

## Workflow

```mermaid
flowchart TD
    A["PDB Structure Acquisition<br/>233 validated chains"] --> B["MMseqs2 Clustering<br/>90% identity · 90% coverage"]
    B --> C["14 Representative Structures"]
    C --> D["mTM-align<br/>Multiple structural alignment"]
    D --> E["TM-align Structural QC<br/>91 pairwise comparisons"]
    E --> F["Alignment Trimming<br/>93 → 56 columns"]
    F --> G["HMMER Profile Construction<br/>56 match states"]
    G --> H["Training Consistency Test<br/>14 / 14 detected"]
    H --> I["Swiss-Prot Benchmark"]
    I --> J["Preliminary Evaluation"]
    J --> K["Fragment Exclusion"]
    K --> L["Final Threshold Optimization"]
    L --> M["Repeated Cross-validation"]
    M --> N["Biological Interpretation"]
    N --> O["Error Analysis"]
    N --> P["Residue Conservation"]
    N --> Q["Taxonomic Distribution"]

    classDef structure fill:#E8F0FE,stroke:#3766A3,color:#17365D;
    classDef model fill:#DDF2EE,stroke:#16836D,color:#12594C;
    classDef evaluation fill:#EEE9FA,stroke:#7356B5,color:#49347A;
    classDef biology fill:#FFF0D9,stroke:#C68A32,color:#754F17;

    class A,B,C,D,E,F structure;
    class G,H model;
    class I,J,K,L,M evaluation;
    class N,O,P,Q biology;
```

The complete computational implementation is available in the [Jupyter notebook](./NOTEBOOK/Kunitz_BPTI_HMM_workflow.ipynb).

For methodological details and parameter settings, see [WORKFLOW.md](./WORKFLOW.md).

---

## Structural Model Development

| Parameter                       |            Result |
| ------------------------------- | ----------------: |
| Initial PDB entries             |               135 |
| Validated PDB-derived sequences |               233 |
| MMseqs2 identity / coverage     |         90% / 90% |
| Representative structures       |                14 |
| Experimental method             | X-ray diffraction |
| Resolution range                |       1.30–2.60 Å |
| Pairwise structural comparisons |                91 |
| Excluded structural outliers    |                 0 |
| Original alignment columns      |                93 |
| Final alignment columns         |                56 |
| HMM match states                |                56 |
| Effective sequence number       |              1.71 |
| Relative entropy per position   |             0.994 |

All 14 representative structures were retained following structural quality control.

Experimentally modified variants with noncanonical cysteine patterns were investigated and retained based on their structural similarity to the Kunitz fold.

### Training Consistency

All 14 training sequences were successfully recognized by the constructed HMM.



The observed E-values ranged from `4.0e-31` to `2.8e-22`.

**Main outputs:**

- [Final profile HMM](./RESULTS/HMM/kunitz.hmm)
- [Trimmed structural alignment](./DATA/Alignment/alignment_clean_trimmed.fasta)
- [Consistency test results](./RESULTS/HMM/training_consistency_final.tsv)
- [Structural metadata](./RESULTS/Structural_Validation/structure_metadata_check.tsv)

---

## Results

### Final Fragment-Free Evaluation

The final model was evaluated using reviewed Swiss-Prot sequences after excluding training-like positive proteins and protein fragments.

\<div align="center">



\


\</div>

| Metric                | Full benchmark | Hard-balanced benchmark |
| --------------------- | -------------: | ----------------------: |
| Positive proteins     |            352 |                     352 |
| Negative proteins     |        564,961 |                     352 |
| Operational threshold |           1e-3 |                    1e-3 |
| True positives        |            349 |                     349 |
| True negatives        |        564,959 |                     351 |
| False positives       |              2 |                       1 |
| False negatives       |              3 |                       3 |
| Sensitivity           |       0.991477 |                0.991477 |
| Specificity           |       0.999996 |                0.997159 |
| Precision             |       0.994302 |                0.997143 |
| **F1-score**          |   **0.992888** |            **0.994302** |
| **MCC**               |   **0.992884** |            **0.988652** |

Both benchmarks were evaluated at the same operational threshold selected from the full fragment-free Swiss-Prot dataset.

### Benchmark Performance Visualization

\<div align="center">

\<img src="RESULTS/Final_Evaluation/final_fragment_free_evaluation.png" width="95%" alt="Final benchmark evaluation">

*Threshold optimization, classification metrics, prediction errors and threshold-selection stability.*

\</div>

[View final evaluation results](./RESULTS/Final_Evaluation/)

### Confusion Matrix

| Actual class | Predicted negative | Predicted positive |
| ------------ | -----------------: | -----------------: |
| Negative     |        **564,959** |                  2 |
| Positive     |                  3 |            **349** |

### Effect of Fragment Exclusion

| Metric                    | With fragments | Without fragments |
| ------------------------- | -------------: | ----------------: |
| Positive proteins         |            381 |               352 |
| Negative proteins         |        574,229 |           564,961 |
| Optimized threshold       |           1e-5 |              1e-3 |
| MCC                       |       0.992093 |          0.992884 |
| F1-score                  |       0.992084 |          0.992888 |
| Held-out mean MCC         |       0.989031 |          0.989441 |
| Held-out MCC SD           |       0.004773 |          0.003634 |
| Modal threshold frequency |         57/100 |            29/100 |

Fragment exclusion was associated with a small increase in MCC and a **23.9% reduction in the observed standard deviation of held-out MCC**.

However, numerical threshold selection became less concentrated.

These differences are descriptive, because the two evaluations were not conducted under identical threshold-selection and cross-validation conditions.

### Cross-validation

Threshold-selection stability was assessed using:

- 50 repetitions of stratified two-fold cross-validation.
- 100 held-out evaluations.
- MCC-based threshold optimization.

The procedure evaluates threshold selection for the fixed HMM, rather than independently retraining the HMM in each fold.

---

## Biological Interpretation

### Classification Error Analysis

The biological investigation included UniProt annotations, domain characteristics, cysteine conservation and HMM alignment coverage.

| Analysis                              | Investigated proteins      |
| ------------------------------------- | -------------------------- |
| Preliminary false positive            | P84555                     |
| Final apparent false positives        | Q09JW3, Q09JW4             |
| Final false negatives                 | A0A1Q1NL17, O62247, D3GGZ8 |
| Recovered preliminary false negatives | Q8MVC4, Q8WPG5             |

The two final apparent false positives possess InterPro annotations supporting Kunitz superfamily membership despite the absence of PF00014 annotation.

Seven annotated domains from the two recovered preliminary false negatives were additionally investigated.

These observations illustrate the importance of sequence divergence, annotation coverage and domain-specific conservation in computational protein identification.

[Explore biological error analysis](./RESULTS/Biological_Error_Analysis/)

---

## Sequence Logo and Residue Conservation

The custom 56-position HMM logo was compared with the curated Pfam PF00014 logo to investigate conserved cysteine positions and other potentially important residues.

\<div align="center">

\<img src="RESULTS/Sequence_Logo/kunitz_logo_comparison.png" width="95%" alt="Custom HMM and Pfam sequence logo comparison">

*Comparison of the structure-based Kunitz HMM and curated Pfam PF00014 profile.*

\</div>

The positions in the two logos are not assumed to correspond directly because the underlying models have different lengths and alignments.

[Explore sequence conservation results](./RESULTS/Sequence_Logo/)

---

## Taxonomic Distribution

A separate descriptive analysis was performed using the complete annotated dataset, including protein fragments and the 17 previously excluded training-like sequences.

\<div align="center">

| Annotated proteins | Annotated proteins detected | Total HMM predictions |
| :----------------: | :-------------------------: | :-------------------: |
|       **398**      |           **395**           |        **402**        |

\<img src="RESULTS/Taxonomic_Analysis/kunitz_taxonomy_final_comparison.png" width="90%" alt="Taxonomic distribution of Kunitz domains">

*Comparison of PF00014 annotations and HMM predictions across taxonomic groups.*

\</div>

\<details> \<summary>\<b>View detailed taxonomic results\</b>\</summary>

| Taxonomic group | Annotated | HMM predicted |
| --------------- | --------: | ------------: |
| Chordata        |       223 |           224 |
| Arthropoda      |        95 |            99 |
| Cnidaria        |        57 |            58 |
| Mollusca        |        16 |            16 |
| Nematoda        |         6 |             4 |
| Annelida        |         1 |             1 |
| **Total**       |   **398** |       **402** |

\</details>

All 17 training-like proteins were successfully detected. They were included only in the descriptive taxonomic analysis, not in benchmark performance calculations.

[Explore taxonomic analysis](./RESULTS/Taxonomic_Analysis/)

---

## Repository Structure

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

### Quick Access

| Resource                           | Link                                                   |
| ---------------------------------- | ------------------------------------------------------ |
| Complete analysis notebook         | [Notebook](./NOTEBOOK/)                                |
| Detailed computational methodology | [Workflow](./WORKFLOW.md)                              |
| Trained HMM                        | [Model](./RESULTS/HMM/)                                |
| Benchmark results                  | [Final evaluation](./RESULTS/Final_Evaluation/)        |
| Biological investigation           | [Error analysis](./RESULTS/Biological_Error_Analysis/) |
| Sequence conservation              | [Sequence logo](./RESULTS/Sequence_Logo/)              |
| Taxonomic distribution             | [Taxonomic analysis](./RESULTS/Taxonomic_Analysis/)    |

---

## Technologies and Data Sources

\<div align="center">




\


\</div>

| Tool / database                                                    | Purpose                                  |
| ------------------------------------------------------------------ | ---------------------------------------- |
| [RCSB PDB](https://www.rcsb.org/)                                  | Experimental structures                  |
| [UniProtKB/Swiss-Prot](https://www.uniprot.org/)                   | Benchmark protein sequences              |
| [Pfam PF00014](https://www.ebi.ac.uk/interpro/entry/pfam/PF00014/) | Domain annotation                        |
| [MMseqs2](https://github.com/soedinglab/MMseqs2)                   | Sequence clustering                      |
| [mTM-align](https://yanglab.qd.sdu.edu.cn/mTM-align)               | Multiple structural alignment            |
| [TM-align](https://zhanggroup.org/TM-align/)                       | Structural quality control               |
| [HMMER](http://hmmer.org/)                                         | Profile construction and sequence search |
| [BLAST+](https://blast.ncbi.nlm.nih.gov/)                          | Training-like sequence identification    |
| [Skylign](https://skylign.org/)                                    | Sequence logo visualization              |

---

## Reproducibility

The project was developed using Google Colab and Python.

### Running the Notebook

1. Open the notebook using Google Colab.
2. Mount Google Drive and prepare the original project directory.
3. Make the required input datasets available.
4. Execute the notebook sequentially.
5. Provide the external sequence logo images when required.

The expected working directory is:

```bash
/content/Kunitz-BPTI-HMM/
```

The corresponding Google Drive directory is:

```bash
/content/drive/MyDrive/Kunitz-BPTI-HMM/
```

The exact original Swiss-Prot download date and database release were not recorded. Equivalent retrieval queries are documented in the notebook.

Exact reproduction of the benchmark counts requires access to the original input datasets.

The notebook has been rerun with the existing project environment and saved outputs. A fully independent fresh-runtime reproduction has not been verified.

---

## Limitations

\<details>
\<summary>\<b>View methodological and biological limitations\</b>\</summary>

- The training set contains only 14 representative structures.
- Engineered structural variants may influence conservation patterns.
- Negative class labels depend on the absence of PF00014 annotation.
- Training-like sequence removal does not guarantee complete evolutionary independence.
- The operational threshold was optimized on the evaluation benchmark.
- Cross-validation evaluates threshold selection rather than HMM retraining.
- E-values depend on the specified HMMER search-space convention (`-Z 1000`).
- Taxonomic distributions reflect Swiss-Prot representation and annotation coverage.

External validation would be needed to establish generalization beyond the evaluated benchmarks.

\</details>

---

## Conclusion

The structure-based Kunitz/BPTI profile HMM successfully recognized all 14 training sequences and achieved an MCC of **0.992884** on the final fragment-free Swiss-Prot benchmark.

The structural, statistical and biological analyses provide complementary insights into domain recognition, threshold robustness, sequence conservation and taxonomic distribution.

---

\<div align="center">

**Kunitz-BPTI-HMM**

*Structural Bioinformatics · Computational Biology · Protein Domain Prediction*

\</div>
