# SARS-CoV-2 Spike Protein Analysis

## Question
How does the spike protein of the original SARS-CoV-2 virus differ from the Delta and Omicron variants?

## Data
- Reference genome: NCBI RefSeq NC_045512.2 (Wuhan-Hu-1)
- Spike proteins from NCBI Virus:
  - Reference: YP_009724390.1
  - Delta (B.1.617.2): YEN82282.1
  - Omicron BA.1: YHC52643.1
  - Omicron BA.5: YDN94505.1

## Methods
- Python, Biopython and matplotlib in Google Colab (`Spike_Analysis.ipynb`)
- Calculated genome length and GC content, listed genes, and extracted and translated the spike gene
- Compared the four spike proteins using a multiple sequence alignment in EMBL-EBI Clustal Omega

## Results
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/552a7985-a59a-4f73-b59b-64f8311e48a6" />

- Spike protein lengths: Reference 1,273, Delta 1,271, BA.1 1,270 and BA.5 1,270 amino acids. The variants are shorter than the reference because of deletions.
- Differences seen in the first blocks of the alignment:
  - Delta: T19R
  - BA.1: A67V and a deletion at positions 69 to 70
  - BA.5: T19I and a deletion at positions 24 to 26
- In the guide tree, BA.1 and BA.5 group together, while Reference and Delta are on separate branches.

## Limitations
- Only four sequences were compared, one per lineage.
- The BA.5 sequence contains unknown amino acids (X).
- The tree is a quick guide tree without statistical support.
- Only the first part of the alignment was examined for specific differences.

## Files
- `Spike_Analysis.ipynb`: analysis code and outputs
- `spike_variants.fasta`: the four spike protein sequences
- the Clustal Omega alignment file
- screenshots of the alignment and the tree
