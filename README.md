# Alzheimer's Disease Gene Expression Analysis in the Entorhinal Cortex

**Course:** CBIO310 – Data Analysis & Visualization  
**University:** Nile University  
**Author:** Sarah Yaser

## Overview

This project investigates gene expression differences between Alzheimer's disease (AD) and normal samples in the entorhinal cortex using the publicly available **GSE5281 microarray dataset**.

The analysis focuses on identifying differentially expressed probes, exploring overall expression patterns, and examining the biological process annotations associated with significant probes.

## Research Objectives

- Compare gene expression profiles between Alzheimer's disease and normal samples.
- Identify probes showing statistically significant expression differences.
- Explore sample relationships and global expression patterns.
- Examine the most frequently represented Gene Ontology (GO) Biological Process annotations.

## Dataset

| Feature | Description |
|---|---|
| GEO Accession | GSE5281 |
| Platform | GPL570 – Affymetrix Human Genome U133 Plus 2.0 Array |
| Brain Region | Entorhinal Cortex |
| AD Samples | 10 |
| Normal Samples | 13 |
| Total Samples | 23 |

**Data sources:**
- [GSE5281 – NCBI GEO](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE5281)
- [GPL570 Platform – NCBI GEO](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GPL570)

## Analysis Workflow

1. Dataset selection and sample filtering.
2. Data quality assessment.
3. Log2 transformation of expression values.
4. Descriptive statistical analysis.
5. Differential expression analysis using Welch's independent t-test.
6. Multiple testing correction using the Benjamini–Hochberg method.
7. Effect size and confidence interval calculation.
8. Sample correlation analysis.
9. Principal Component Analysis (PCA).
10. Gene Ontology annotation frequency analysis.

## Key Findings

- **54,675 probes** were tested for differential expression.
- **6,750 probes** were statistically significant at FDR < 0.05.
- The first two principal components explained **32.20%** of the total variance.
- Frequently represented GO Biological Process annotations included transcription regulation, signal transduction, protein phosphorylation, and apoptosis.

*Note: The GO analysis describes annotation frequency and does not represent formal pathway enrichment.*

## Repository Contents

- `README.md` – Project documentation.
- `.ipynb` – Jupyter Notebook containing the analysis workflow.
- `GSE5281_sample_metadata.csv` – Selected sample metadata.
- `Alzheimers_Entorhinal_Cortex_DE_annotated.csv` – Annotated differential expression results.
- `figures.pdf` – Visualizations generated during the analysis.
- `Project Proposal.pdf` – Initial project proposal.
- `Scientific Report.pdf` – Final scientific report.
- `requirements.txt` – Required Python packages.
- `.gitignore` – Git ignore configuration.

## Reproducibility

The original dataset and platform annotation can be downloaded from the NCBI GEO links above. They are not included in this repository because of file-size limitations.

To run the analysis:

1. Clone or download this repository.
2. Download the required GEO dataset and platform annotation.
3. Install the required Python packages:

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook in Google Colab or a local Jupyter environment.
5. Make sure the input files are available at the paths expected by the notebook.
6. Run the notebook cells in order.

## Limitations

- The analysis included a relatively small number of samples (23).
- Age and sex distributions differed between the two groups.
- The analysis was performed at the probe level; multiple probes may correspond to the same gene.
- PCA did not show complete separation between the two groups.
- GO results represent annotation frequencies rather than formal enrichment testing.
- The study is observational and cannot establish causal relationships.

## Tools & Technologies

Python, Pandas, NumPy, SciPy, Statsmodels, Matplotlib, Seaborn, and Scikit-learn.

## Acknowledgments

The dataset used in this project was obtained from the National Center for Biotechnology Information (NCBI) Gene Expression Omnibus (GEO), accession **GSE5281**..
