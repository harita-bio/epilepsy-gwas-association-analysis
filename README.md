# Epilepsy GWAS Association Analysis

**Question:** Where are the strongest common-variant associations for epilepsy across the genome, and which nearby genes do they point to?

This project analyzes GWAS summary statistics from the ILAE3 epilepsy meta-analysis. After quality control, it produces Manhattan and QQ plots, identifies lead SNPs, and annotates them with nearby genes using Ensembl VEP.

📖 **Read more about the project on:** [My portfolio](https://harita-bio.github.io/#/projects/epilepsy-gwas-association-analysis)

---

## Data

- Full summary stats available from [GWAS meta-analysis of over 29,000 people with epilepsy identifies 26 risk loci and subtype-specific genetic architecture] (https://rdcu.be/eH17X)
- This repo uses a small subset for demonstration (not committed due to size).

---

## How to Run

Open the notebook in Colab:  
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/harita-bio/epilepsy-gwas-association-analysis/blob/main/Epilepsy_GWAS_Association_Analysis.ipynb)

---

## Outputs

- **figures/manhattan.png** – Manhattan plot of associations
- **figures/qq.png** – QQ plot and genomic inflation factor
- **outputs/lead_snps_with_genes.csv** – lead SNPs with mapped genes

---

## Tools & Skills

- Python, pandas, matplotlib, scipy, requests
- GWAS QC, visualization, variant-to-gene annotation

---

## Limitations & Next Steps

- Window-based SNP clumping (future: LD clumping with reference panels)
- Only nearest-gene mapping (future: integrate GTEx v8 for tissue-specific expression)

---

⚠️ _For research/educational use only — not for clinical interpretation._
