# topic03_team01


# Genome-Wide DNA Methylation Analysis of Lung Squamous Cell Carcinoma (LUSC)

## Project Overview

Lung squamous cell carcinoma (LUSC) is one of the major subtypes of non-small cell lung cancer and is characterized by widespread epigenetic alterations in addition to genetic mutations. DNA methylation, the addition of methyl groups to cytosine residues at CpG dinucleotides, is an important epigenetic mechanism involved in the regulation of gene expression. Aberrant methylation patterns have been implicated in tumour development and may serve as potential biomarkers for diagnosis and prognosis.

This project investigates genome-wide DNA methylation patterns in LUSC using methylation array data from The Cancer Genome Atlas (TCGA). Differential methylation analysis was performed to identify CpG sites that distinguish tumour from normal lung tissue and to characterize the biological features of the most strongly altered loci.

---

## Aim

The objectives of this project were to:

- perform quality control and preprocessing of TCGA DNA methylation data;
- identify differentially methylated CpG sites between tumour and normal tissue;
- investigate previously reported (possible) LUSC methylation biomarkers, including **TBX4** and **TRIM15**;
- explore global methylation patterns;
- identify informative CpG sites using statistical and machine learning approaches;
- visualise and interpret genome-wide methylation patterns.
---

## Dataset

**Source:** The Cancer Genome Atlas (TCGA)

**Samples**
- 28 Primary Solid Tumour
- 32 Solid Tissue Normal

**Platform**
- Illumina HumanMethylation450 BeadChip

Input files used throughout the analysis:

- `LUSC_methylation_data.csv`
- `CpG_annotation.csv`
- `LUSC_sample_sheet.csv`
- `gencode.v19.annotation.gtf`

---

## Analysis Workflow

The analysis pipeline consists of the following steps:

1. Data import
2. Probe filtering
   - removal of cross-reactive probes
   - removal of SNP-overlapping probes
   - removal of sex chromosome probes
3. Missing value imputation
4. Beta-value normalisation
5. Quality assessment
   - beta-value distributions
   - principal component analysis (PCA)
   - sample correlation analysis
6. Differential methylation analysis
   - CpG-wise t-tests on M-values
   - Benjamini–Hochberg FDR correction
   - Δβ effect size calculation
7. Annotation of the top differentially methylated CpGs using GENCODE gene annotations
8. LASSO regression 
9. Data visualisation
   - volcano plot
   - heatmaps
   - violin plots
   - PCA
   - CpG island distribution
   - sample correlation heatmap

---

## Summary of Findings

Genome-wide differential methylation analysis identified **33,036 significantly differentially methylated CpG sites** between LUSC tumour and normal lung tissue (FDR < 0.05, |Δβ| > 0.20). Most of the CpGs with the largest methylation differences were hypermethylated in tumour samples.

Mapping the top differentially methylated CpGs to overlapping genes identified loci including **PAX6**, **HOXD-AS2/HOXD9**, and several genes involved in developmental regulation. The strongest methylation changes were enriched within CpG islands, while the complete set of significant CpGs was distributed across multiple genomic regions.

To evaluate previously reported LUSC biomarkers, methylation levels of **TBX4** and **TRIM15** were examined within the TCGA cohort. These candidate genes were assessed alongside the genome-wide analysis to investigate whether previously described methylation patterns could be reproduced.

Exploratory analyses, including PCA, sample correlation analysis, hierarchical clustering, and heatmaps, demonstrated clear separation between tumour and normal samples and revealed distinct methylation patterns across the dataset.

Finally, a **LASSO regression model** was used for feature selection to identify CpG sites with the greatest predictive value for distinguishing tumour from normal tissue. One CpG site explained approximately **87% of the variance**, highlighting its potential as a highly informative epigenetic marker.
---

## Repository Structure

| File | Description |
|------|-------------|
| `LUSC_Methylation_Analysis.Rmd` | Complete analysis workflow |
| `LUSC_methylation_data.csv` | DNA methylation beta values |
| `CpG_annotation.csv` | Illumina probe annotation |
| `LUSC_sample_sheet.csv` | Sample metadata |
| `gencode.v19.annotation.gtf` | Gene annotation used for CpG mapping |

---

## Running the Analysis

The analysis was developed in **R/RStudio**.

Before running the workflow, update the file paths in the data loading sections to match your local directory.

Execute the R Markdown document sequentially from beginning to end.

---

## Authors

- Ali Samet Binici
- Narine Rani Salem
- Sarah Catherina Völmecke Segovia
- Ventsislava Valkova Kaneva

---

## AI Acknowledgement

OpenAI ChatGPT and Anthropic Claude were used as programming assistants during selected stages of this project, including code implementation, debugging, optimisation, and visualisation. AI-generated suggestions were critically reviewed, adapted where necessary, and validated by the authors. All methodological decisions, statistical analyses, biological interpretation, and conclusions were made by the authors, who assume full responsibility for the final work.

---

## Data Availability

The methylation data analysed in this project originate from **The Cancer Genome Atlas (TCGA)** and are publicly available through the National Cancer Institute Genomic Data Commons (GDC).