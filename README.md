# Alzheimer's Disease Gene Expression Analysis

## Project Overview
This project investigates gene expression differences between Alzheimer's disease and normal samples in the Entorhinal Cortex using the GSE5281 microarray dataset.

## Research Questions
1. Are there significant gene expression differences between Alzheimer's disease and normal samples?
2. Do global gene expression patterns differ between the two groups?
3. Which biological processes are represented among the significant probes?

## Dataset Information
- Dataset: GSE5281
- Source: NCBI Gene Expression Omnibus (GEO)
- Platform: GPL570 – Affymetrix Human Genome U133 Plus 2.0 Array
- Selected brain region: Entorhinal Cortex
- Total selected samples: 23
- Alzheimer's disease: 10 samples
- Normal: 13 samples

Dataset link:
https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE5281

## Methods
- Data quality assessment
- Log2 transformation
- Descriptive statistics
- Welch's independent t-test
- Benjamini-Hochberg multiple testing correction
- Effect size and confidence interval calculation
- Sample correlation analysis
- Principal Component Analysis (PCA)
- Gene Ontology annotation frequency analysis

## Main Results
- 6,750 probes were significant at FDR < 0.05.
- The first two PCA components explained 32.20% of the total variance.
- Frequently represented GO Biological Process annotations included transcription regulation and signal transduction.

## Project Files
- Analysis notebook (.ipynb)
- Gene expression data
- Sample metadata
- GPL570 platform annotation
- requirements.txt

## Requirements
Python 3 and the packages listed in requirements.txt.

## How to Run
1. Download or clone the project files.
2. Install the required packages:
   pip install -r requirements.txt
3. Open the Jupyter Notebook or upload it to Google Colab.
4. Run the notebook cells in order.

## Notes
The analysis uses processed expression values from the GEO Series Matrix file. The findings represent associations and do not establish causal relationships.

## Acknowledgment
Dataset provided by the NCBI Gene Expression Omnibus (GEO), accession GSE5281.