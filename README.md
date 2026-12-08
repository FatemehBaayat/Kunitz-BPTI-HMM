<table>
<tr>
<td width="70%">
<p><sub>STRUCTURAL BIOINFORMATICS · COMPUTATIONAL BIOLOGY</sub></p>
<h1>Kunitz-BPTI-HMM</h1>
<h3>Structure-guided protein domain recognition</h3>
<p>A profile Hidden Markov Model for the Kunitz/BPTI domain (Pfam PF00014), constructed from experimental protein structures and evaluated on reviewed Swiss-Prot sequences.</p>
<a href="https://colab.research.google.com/github/FatemehBaayat/Kunitz-BPTI-HMM/blob/main/NOTEBOOK/Kunitz_BPTI_HMM_workflow.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a>
<img src="https://img.shields.io/badge/Pfam-PF00014-284E70?style=flat-square" alt="Pfam PF00014">
</td>
<td width="30%" align="center">
<a href="https://www.rcsb.org/structure/1AAP"><img src="https://cdn.rcsb.org/images/structures/1aap_chain-A.jpeg" width="230" alt="Representative Kunitz structure, PDB 1AAP chain A"></a>
<p><sub>Representative structure<br><a href="https://www.rcsb.org/structure/1AAP">PDB 1AAP</a> · RCSB PDB</sub></p>
</td>
</tr>
</table>

[Abstract](#abstract) · [Methodology](#methodology) · [Results](#results) · [Biological interpretation](#biological-interpretation) · [Reproducibility](#reproducibility) · [Resources](#project-resources)

| Structural representatives | HMM match states | Final benchmark MCC | Training consistency |
| :---: | :---: | :---: | :---: |
| **14** | **56** | **0.992884** | **14/14** |

## Abstract

Kunitz/BPTI domains are compact protein domains whose characteristic fold is commonly stabilized by three disulfide bonds. Their roles in protease inhibition, host defense and coagulation make them relevant to functional annotation and protein engineering.

This project integrates structural alignment, profile HMM construction and sequence-based classification to identify Kunitz/BPTI domains. Fourteen nonredundant representative structures were selected from 233 validated PDB chains and used to construct a 56-match-state profile. On the final fragment-free Swiss-Prot benchmark, the model achieved an MCC of 0.992884 and an F1-score of 0.992888 at an operational E-value threshold of 1e-3. Complementary analyses examined threshold stability, classification errors, residue conservation and taxonomic distribution.

## Methodology

```mermaid
flowchart TD
    A["Structure acquisition · 233 chains"] --> B["MMseqs2 · 90% identity / coverage"]
    B --> C["mTM-align and TM-align QC · 14 structures"]
    C --> D["Trimmed alignment · 56 columns"]
    D --> E["HMMER · profile construction"]
    E --> F["Training consistency · 14/14"]
    E --> G["Swiss-Prot benchmark · training-like exclusion"]
    G --> H["Preliminary evaluation and fragment exclusion"]
    H --> I["Final evaluation and threshold cross-validation"]
    I --> J["Error analysis"]
    I --> K["Taxonomic analysis"]
    E --> L["Residue conservation"]
    classDef structural fill:#EAF1F7,stroke:#547897,color:#193953;
    classDef model fill:#E4F0EE,stroke:#51837D,color:#214C48;
    classDef evaluation fill:#F0EFF6,stroke:#81769B,color:#3F3856;
    class A,B,C,D structural;
    class E,F,L model;
    class G,H,I,J,K evaluation;
```

*Figure 1. Overview of the structure-guided computational workflow.*

### Structural model development

| Parameter | Result |
|---|---:|
| Initial PDB entries | 135 |
| Validated PDB chains | 233 |
| MMseqs2 identity / coverage | 90% / 90% |
| Representative structures | 14 |
| Experimental method | X-ray diffraction |
| Resolution range | 1.30–2.60 Å |
| Pairwise structural comparisons | 91 |
| Structures excluded after QC | 0 |
| Alignment columns before / after trimming | 93 / 56 |
| HMM match states | 56 |
| Effective sequence number | 1.71 |
| Relative entropy per position | 0.994 |

All 14 representatives were retained after structural quality control. Variants with noncanonical cysteine patterns were investigated rather than automatically excluded. All 14 training sequences were recognized by the resulting HMM, with E-values ranging from 4.0e-31 to 2.8e-22. This demonstrates internal consistency, not independent generalization.

Detailed selection criteria, tool parameters and implementation are documented in [WORKFLOW.md](./WORKFLOW.md) and the [analysis notebook](./NOTEBOOK/Kunitz_BPTI_HMM_workflow.ipynb).

## Results

### Benchmark performance

PF00014 annotation served as the operational reference standard. Seventeen training-like positives were excluded from performance evaluation, and protein fragments were subsequently removed. Threshold optimization used Matthews correlation coefficient (MCC).

| Metric | Full fragment-free | Hard-balanced fragment-free |
|---|---:|---:|
| Positive proteins | 352 | 352 |
| Negative proteins | 564,961 | 352 |
| Operational E-value threshold | 1e-3 | 1e-3 |
| True positives | 349 | 349 |
| True negatives | 564,959 | 351 |
| False positives | 2 | 1 |
| False negatives | 3 | 3 |
| Precision | 0.994302 | 0.997143 |
| Sensitivity | 0.991477 | 0.991477 |
| Specificity | 0.999996 | 0.997159 |
| F1-score | **0.992888** | 0.994302 |
| MCC | **0.992884** | 0.988652 |

The operational threshold was optimized on the full fragment-free benchmark and applied to both datasets. It is conditional on the HMMER search settings, including `-Z 1000` and best-domain E-value scoring.

<p align="center"><img src="RESULTS/Final_Evaluation/final_fragment_free_evaluation.png" width="95%" alt="Final fragment-free benchmark evaluation"></p>

*Figure 2. Final benchmark evaluation and threshold-selection analysis.* [PDF](./RESULTS/Final_Evaluation/final_fragment_free_evaluation.pdf) · [Result tables](./RESULTS/Final_Evaluation/)

### Fragment exclusion and threshold stability

| Measure | Preliminary | Fragment-free |
|---|---:|---:|
| Positive proteins | 381 | 352 |
| Negative proteins | 574,229 | 564,961 |
| Optimized threshold | 1e-5 | 1e-3 |
| Benchmark-optimized MCC | 0.992093 | 0.992884 |
| Mean held-out MCC | 0.989031 | 0.989441 |
| Held-out MCC standard deviation | 0.004773 | 0.003634 |
| Modal threshold frequency | 57/100 | 29/100 |

Fifty repetitions of stratified two-fold cross-validation produced 100 held-out evaluations of threshold selection for the fixed HMM. Fragment exclusion was associated with a 23.9% reduction in observed held-out MCC standard deviation, but less concentrated threshold selection. Differences in evaluation conditions prevent a causal interpretation of this comparison.

## Biological Interpretation

### Classification errors

| Investigation | Protein accessions |
|---|---|
| Preliminary false positive | P84555 |
| Final apparent false positives | Q09JW3, Q09JW4 |
| Final false negatives | A0A1Q1NL17, O62247, D3GGZ8 |
| Recovered preliminary false negatives | Q8MVC4, Q8WPG5 |

The two final apparent false positives have InterPro evidence of Kunitz superfamily membership despite lacking PF00014 annotation. Seven annotated domains from the two recovered preliminary false negatives were investigated individually, revealing variation in profile coverage and recognition. These observations support further investigation of sequence divergence and annotation coverage; they do not establish experimentally confirmed domain membership. Benchmark labels were retained unchanged.

[Biological error analysis](./RESULTS/Biological_Error_Analysis/) · [Recovered-domain comparison](./RESULTS/Biological_Error_Analysis/recovered_fn_domain_comparison.tsv)

### Sequence conservation

<p align="center"><img src="RESULTS/Sequence_Logo/kunitz_logo_comparison.png" width="95%" alt="Comparison of custom HMM and curated Pfam PF00014 sequence logos"></p>

*Figure 3. Comparison of the structure-based profile and the curated Pfam PF00014 logo.*

Six characteristic cysteine positions and additional conserved residues were investigated. F33, Y35, G36, G37 and N43 were fully conserved across the 14 trimmed training sequences. Positions refer to the trimmed alignment and are not directly interchangeable with Pfam model coordinates.

[Residue conservation table](./RESULTS/Sequence_Logo/kunitz_residue_conservation.tsv)

### Taxonomic distribution

| Annotated proteins | Annotated proteins detected | Total HMM predictions |
|:---:|:---:|:---:|
| 398 | 395 | 402 |

<p align="center"><img src="RESULTS/Taxonomic_Analysis/kunitz_taxonomy_final_comparison.png" width="95%" alt="Annotated and HMM-predicted taxonomic distributions"></p>

*Figure 4. Distribution of PF00014 annotations and HMM predictions across taxonomic groups.* [PDF](./RESULTS/Taxonomic_Analysis/kunitz_taxonomy_final_comparison.pdf)

The descriptive taxonomic analysis included fragments and the 17 training-like proteins, all of which were detected. These training-like proteins were not included in benchmark performance calculations. Seven additional HMM hits lacked PF00014 annotation.

[Detailed taxonomic results](./RESULTS/Taxonomic_Analysis/)

## Reproducibility

The analysis was developed in Google Colab using Python, Biopython, pandas, NumPy and Matplotlib, together with MMseqs2, mTM-align, TM-align, BLAST+ and HMMER.

1. Open the [notebook](./NOTEBOOK/Kunitz_BPTI_HMM_workflow.ipynb) in Colab.
2. Mount Google Drive and prepare the original project folder at `/content/drive/MyDrive/Kunitz-BPTI-HMM/`.
3. Make the PDB report, original positive and negative FASTA datasets, and external sequence-logo images available. Adapt paths to the active working directory `/content/Kunitz-BPTI-HMM/` as needed.
4. Execute the notebook sequentially with internet access for software installation and database retrieval.

The original Swiss-Prot download date and release were not recorded. Equivalent retrieval queries are documented in the notebook; exact benchmark reproduction requires the original datasets. An independent fresh-runtime reproduction has not been verified.

<details>
<summary><b>Scientific limitations</b></summary>

- The structural training set contains 14 representatives, including modified variants.
- Absence of PF00014 annotation is an operational negative label, not experimental proof of domain absence.
- Training-like sequence exclusion does not establish complete evolutionary independence.
- Benchmark-optimized metrics are not independent external-test estimates.
- Cross-validation evaluates threshold selection, not HMM retraining.
- Taxonomic distributions reflect Swiss-Prot sampling and annotation coverage.

</details>

## Project Resources

| Resource | Location |
|---|---|
| Computational notebook | [NOTEBOOK](./NOTEBOOK/) |
| Detailed methodology | [WORKFLOW.md](./WORKFLOW.md) |
| PDB sequences and representatives | [DATA/PDB](./DATA/PDB/) |
| Final alignment | [alignment_clean_trimmed.fasta](./DATA/Alignment/alignment_clean_trimmed.fasta) |
| Benchmark data | [DATA/Benchmark](./DATA/Benchmark/) |
| Trained profile | [kunitz.hmm](./RESULTS/HMM/kunitz.hmm) |
| Structural validation | [Structural_Validation](./RESULTS/Structural_Validation/) |
| Preliminary and final evaluation | [Preliminary](./RESULTS/Preliminary_Evaluation/) · [Final](./RESULTS/Final_Evaluation/) |
| Biological interpretation | [Error analysis](./RESULTS/Biological_Error_Analysis/) · [Conservation](./RESULTS/Sequence_Logo/) · [Taxonomy](./RESULTS/Taxonomic_Analysis/) |

**Data sources:** [RCSB PDB](https://www.rcsb.org/) · [UniProtKB](https://www.uniprot.org/) · [Pfam PF00014 / InterPro](https://www.ebi.ac.uk/interpro/entry/pfam/PF00014/)

**Computational tools:** [MMseqs2](https://github.com/soedinglab/MMseqs2) · [mTM-align](https://yanglab.qd.sdu.edu.cn/mTM-align) · [TM-align](https://zhanggroup.org/TM-align/) · [HMMER](http://hmmer.org/) · [BLAST+](https://blast.ncbi.nlm.nih.gov/) · [Skylign](https://skylign.org/)

---

*Structure-guided domain modeling · Statistical evaluation · Biological interpretation*
