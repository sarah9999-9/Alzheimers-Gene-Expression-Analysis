# Alzheimer's Disease Gene Expression Analysis in the Entorhinal Cortex

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sarah9999-9/Alzheimers-Gene-Expression-Analysis/blob/main/AD_EC_gene_expression_analysis.ipynb)

**Course:** CBIO310 – Data Analysis & Visualization  
**University:** Nile University  
**Author:** Sarah Yaser  
**Track:** A – Neurodegenerative disease analytics

## Overview

This project compares gene expression between Alzheimer's disease (AD) and normal aged controls in the **entorhinal cortex**, using the public microarray dataset **GSE5281**. It identifies differentially expressed genes, checks whether the result is robust to age and sex imbalance between the groups, explores global expression structure, and tests which Gene Ontology (GO) biological processes are enriched among the changed genes.

## Research Questions

1. **RQ1:** Are there significant differences in gene expression between AD and normal entorhinal cortex samples?
2. **RQ2:** Do global expression patterns differ between the two groups?
3. **RQ3:** Which GO biological processes are enriched among the differentially expressed genes?

## Dataset

| Feature | Description |
|---|---|
| GEO accession | [GSE5281](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE5281) |
| Platform | [GPL570](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GPL570) – Affymetrix Human Genome U133 Plus 2.0 Array |
| Tissue | Entorhinal cortex, laser-captured layer III neurons |
| Samples used | 23 of 161 (10 AD, 13 normal) |
| Probes | 54,675 |
| Expression values | Processed values from the GEO Series Matrix (raw CEL files were not reprocessed) |

| Group | n | Female / Male | Mean age (years) |
|---|---|---|---|
| Alzheimer's disease | 10 | 6 / 4 | 85.6 |
| Normal | 13 | 3 / 10 | 80.3 |

The two groups differ in sex and age, which is why an adjusted model is included.

## Analysis Workflow

1. **Data retrieval and sample selection:** download the Series Matrix and GPL570 annotation from GEO, keep entorhinal cortex samples.
2. **Quality assessment:** missing values, duplicates, invalid values, log2 transformation, and a per-sample distribution check (normalization check).
3. **Differential expression (probe level):** Welch's t-test, Benjamini–Hochberg FDR, mean difference, Cohen's d and 95% confidence intervals.
4. **Confounder-adjusted model:** ordinary least squares per probe, `log2 expression ~ disease + age + sex`, with BH correction.
5. **Gene-level summary:** probes collapsed to genes (most significant probe per gene), plus a fold-change threshold (|log2 difference| ≥ 1).
6. **Global structure:** sample correlation heatmap and PCA, including the association of PC1/PC2 with disease, age and sex.
7. **Functional enrichment:** one-sided hypergeometric test for GO Biological Process terms (BH-corrected), run for all, up-regulated and down-regulated genes.

## Key Results

| Result | Value |
|---|---|
| Probes tested | 54,675 |
| Significant probes, unadjusted (FDR < 0.05) | 6,750 |
| Significant probes, adjusted for age and sex (FDR < 0.05) | 6,629 |
| Significant in both analyses | 5,017 |
| Lost / gained after adjustment | 1,733 / 1,612 |
| Direction of change identical among probes significant in both | 100% |
| Spearman correlation of unadjusted vs adjusted differences | 0.958 |
| Unique genes represented | 21,755 |
| Genes with FDR < 0.05 (3,036 down, 1,862 up in AD) | 4,898 |
| …of which |log2 difference| ≥ 1 | 3,954 |
| PCA, PC1 + PC2 | 32.2% of variance (19.9% + 12.3%) |

- **Most strongly decreased genes in AD:** SDF4, HUWE1, CACNB3, ALKBH6, FAM127A, MRPL41.
- **Most strongly increased genes in AD:** SEC14L1, CD163, PRKD3, LAMA2, ITPKB.
- **GO enrichment (FDR < 0.05):** 19 terms among down-regulated genes, including neurotransmitter secretion, synapse assembly, synaptic vesicle exocytosis, mitochondrial respiratory chain complex I assembly and proteasome-mediated protein catabolism; 54 terms among up-regulated genes, including regulation of cell proliferation and apoptotic processes.
- **PCA:** PC1 is associated with disease (p = 0.014) but not with age or sex; PC2 is associated with disease (p = 0.0012), sex (p = 0.040) and age (p = 0.041).
- **Unusual sample:** GSM119626 (normal) has lower correlation with the other samples; it was kept because one sample alone does not justify exclusion.

All results are associations in an observational dataset and do not establish causation.

## Repository Contents

| File | Description |
|---|---|
| `AD_EC_gene_expression_analysis.ipynb` | Main analysis notebook (saved with outputs and all 12 figures) |
| `Alzheimers_Entorhinal_Cortex_DE_annotated.csv` | Probe-level differential expression results with gene annotation |
| `Alzheimers_EC_adjusted_DE_age_sex.csv` | Per-probe results of the age- and sex-adjusted model |
| `Alzheimers_EC_gene_level_DE.csv` | Gene-level results (best probe per gene) |
| `GO_enrichment_All_significant.csv`, `GO_enrichment_Up_in_AD.csv`, `GO_enrichment_Down_in_AD.csv` | GO enrichment tables |
| `GSE5281_sample_metadata.csv` | Sample metadata for all 161 GSE5281 samples (the analysis uses the 23 entorhinal cortex samples) |
| `figures.pdf` | All figures from the notebook |
| `Project Proposal.pdf` | Original project proposal (initial plan) |
| `Scientific Report.pdf` | Final scientific report |
| `requirements.txt` | Python dependencies |

## Reproducibility

The notebook downloads the GEO data itself, so no manual download is needed. The raw Series Matrix (about 34 MB) is not stored in this repository.

**Google Colab (recommended):** click the *Open in Colab* badge at the top, then **Runtime → Run all**. Downloaded files are saved to a `CBIO310_Track_A/` folder, and the result tables are written to the working directory.

**Local Jupyter:**

```bash
git clone https://github.com/sarah9999-9/Alzheimers-Gene-Expression-Analysis.git
cd Alzheimers-Gene-Expression-Analysis
pip install -r requirements.txt
jupyter notebook AD_EC_gene_expression_analysis.ipynb
```

An internet connection is needed for the first run (GEO FTP downloads). The analysis needs no GPU and is designed for a standard laptop.

## Limitations

- Small sample (23 samples), limiting power and generalisability.
- Age and sex differ between groups. The adjusted model reduces but cannot remove residual confounding, and with only 19 residual degrees of freedom it is a sensitivity analysis.
- In this subset, all normal samples and all AD samples come from different blocks of GEO accession numbers. If these correspond to different processing batches, disease status could be partly confounded with batch; this could not be checked from the available metadata.
- Analysis uses preprocessed Series Matrix values rather than reprocessed raw CEL files; between-sample normalization was only checked descriptively.
- Probe-level analysis; gene-level results use the most significant probe per gene, which can introduce selection bias. Effect sizes of the top genes are likely inflated because they were selected from more than 54,000 tests.
- GPL570 GO annotations are incomplete, and enrichment terms overlap; enrichment is descriptive and does not show pathway activation or suppression.
- Observational data: associations only, no causal claims. Findings need validation in independent datasets.

## Tools and Acknowledgements

Python, pandas, NumPy, SciPy, statsmodels, scikit-learn, Matplotlib and seaborn.

**AI assistance:** Claude (Anthropic) was used to help write parts of the analysis code (normalization check, age/sex-adjusted model, gene-level summary, GO enrichment and additional figures) and to review the project. The code was run, checked against the outputs, and is understood by the author.

**Data:** GSE5281 and platform GPL570 were obtained from the NCBI Gene Expression Omnibus (GEO).
