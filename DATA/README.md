# Data

This directory contains the raw inputs and processed datasets used in the structure-guided Kunitz/BPTI profile HMM workflow. The counts below describe the **final notebook workflow**; the contents of the files currently published in this repository should be checked against those counts.

## Raw data (`DATA/raw/`)

| File | Description |
| --- | --- |
| `pdb_ids.txt` | PDB entry identifiers retrieved in the initial PF00014 structural search (135 entries in the final workflow). |
| `pdb_report.csv` | RCSB PDB metadata used for chain-level validation and sequence extraction. |
| `positive_kunitz.fasta` | Initial reviewed Swiss-Prot PF00014-positive sequences (398 sequences before training-similarity filtering). |

The full Swiss-Prot negative FASTA (`negative_kunitz.fasta`; 574,229 sequences in the final benchmark) is **not committed to GitHub** because of its size and is excluded by `.gitignore`. Reproduction requires the same benchmark data or a documented UniProt retrieval procedure and snapshot.

## Processed data (`DATA/processed/`)

| File | Description |
| --- | --- |
| `pdb_seqs.txt` | Validated PDB:chain FASTA records (233 sequences in the final workflow). |
| `pdb_cluster_rep_seq.fasta` | Representative sequences selected with MMseqs2 at 90% identity and 90% coverage (14 representatives). |
| `pdb_id.rep` | The 14 representative PDB:chain identifiers, **not** the sequences themselves. |
| `chains_list.txt` | Paths to the 14 extracted single-chain PDB structure files used for initial structural alignment. |
| `chains_list_no_outliers.txt` | Final structure list after quality control; **all 14 structures were retained**. |
| `training_representatives_ungapped.fasta` | Ungapped representative sequences used to identify training-like Swiss-Prot positives. |
| `training_like_positive.ids` | Identifiers of 17 highly similar positive sequences excluded from evaluation. |
| `positive_kunitz_independent.fasta` | Filtered positive benchmark (381 sequences). |

## Additional generated benchmark input

The final notebook also constructs `negative_kunitz_hard.fasta` (381 compositionally challenging negative sequences, sampled using seed 42). This file **was not visible in the supplied GitHub `DATA/processed/` listing**. To reproduce the hard balanced benchmark directly from repository files, it must be added or regenerated using the notebook and original negative dataset.

## Notes on reproducibility

- The screenshots of GitHub show these processed files as committed several months before the final notebook revisions. Their **filenames alone do not verify their current contents or counts**.
- `chains_list*.txt` may contain runtime-specific absolute paths from Colab. Adjust those paths when recreating the structural alignment in another environment.
- See [`WORKFLOW.md`](../WORKFLOW.md) for retrieval, filtering, clustering, structural QC, benchmark generation, and evaluation methods.
