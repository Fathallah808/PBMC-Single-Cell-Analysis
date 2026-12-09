# PBMC Single-Cell RNA-Seq Analysis

## 📦 Project Overview
This project contains a **Single-Cell RNA-Seq** analysis pipeline for analyzing **Peripheral Blood Mononuclear Cells (PBMC)** data retrieved from **10X-Genomics Datasets** including analyzing of expression data, detection of doublets cells, identification of cell clusters, automatic annotation of clusters, investigate of DEGs & exploration of their biological functions

> Main Workflow
- 10X-Data Import & Create Seurat Object

- Quality Control (QC) & Filtration of Lower Quality Cells

- Doublet Cells Detection & Removal Using **"scDblFinder"**

- Normalization & Scaling of Data

- Dimensional Reduction (PCA & UMAP) & Clustering

- Automatic Cell-Type Annotation Using **"SingleR"**

- Differential Expression Analysis

- Functional Enrichment Analysis (GO) Using **"clusterProfiler"**

##

## 📁 Project Structure
```
PBMC-Single-Cell-Analysis/
|
├─── Data/
|    ├── barcodes.tsv.gz
|    ├── features.tsv.gz
|    └── matrix.mtx.gz
|
├─── Plots/
|    └── # Analysis Plots
|
├─── Results/
|    ├── 01_Significant_Markers.csv
|    └── 02_GO_Enrichment_Results.csv
|
├─── Analysis.Rmd
├─── index.html
|
└─── README.md
```
##

## ⚙ Requirements
CRAN Packages
```
install.packages(
  c("tidyverse", "ggplot2", "patchwork", "ggpubr")
)
```

Bioconductor Packages
```
install.packages("BiocManager")
BiocManager::install(
  c("Seurat", "SingleCellExperiment", "scDblFinder", "SingleR", "org.Hs.eg.db", "clusterProfiler", "enrichplot")
)
```
##

## 📄 HTML Report
https://fathallah808.github.io/PBMC-Single-Cell-Analysis/
##

## 🌐 Dataset Resource
The data used in the workflow were obtained from **10X-Genomics** datasets:
https://www.10xgenomics.com/datasets/10k_Human_PBMC_5p_v3_Ultima

##