# Comparative Analysis of Single-Cell RNA Sequencing Data:
# Illumina vs. Oxford Nanopore

## Overview

This project investigates differences in single-cell gene
expression profiles generated using Illumina short-read and
Oxford Nanopore long-read sequencing technologies.

The primary objective is to assess how sequencing technology
influences gene expression measurements across cell populations.

The analysis was performed in R using Seurat and includes
data preprocessing, isoform-to-gene count aggregation, and
differential expression analysis.

## Research Objectives

- Compare gene expression profiles obtained using short-read
  and long-read sequencing technologies.
- Convert isoform-level count matrices into gene-level
  expression matrices for cross-platform comparison.
- Investigate platform-associated differences in gene
  expression across cell populations.
- Visualize and interpret differences between sequencing
  platforms.

## Dataset

The analysis is based on publicly available single-cell
RNA sequencing data from the NCBI Gene Expression Omnibus
(GEO).

| Parameter | Description |
|---|---|
| GEO accession | [GSE130708](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE130708) |
| Organism | Mus musculus |
| Tissue | Embryonic mouse brain (E18) |
| Single-cell technology | 10x Genomics Chromium |
| Short-read sequencing | Illumina |
| Long-read sequencing | Oxford Nanopore PromethION |

The dataset contains gene-level expression profiles generated
using Illumina sequencing and isoform-level expression
profiles generated using Oxford Nanopore sequencing.

## Analysis Workflow

### 1. Data preparation

- Import and organize raw count data.
- Prepare input files for downstream analysis.

### 2. Isoform-to-gene count aggregation

- Aggregate isoform-level counts into gene-level counts.
- Generate expression matrices suitable for cross-platform
  comparison.

### 3. Data preprocessing

- Create and preprocess Seurat objects.
- Prepare single-cell expression data for comparative
  analysis.

### 4. Differential expression analysis

- Compare gene expression profiles between sequencing
  platforms across cell populations.
- Identify genes exhibiting platform-associated expression
  differences.
- Visualize the results of the comparative analysis.

## Tools and Technologies

- **R** — data processing and statistical analysis
- **Seurat** — single-cell RNA-seq analysis
- **RStudio** — development environment

## Repository Structure

| Directory / File | Description |
|---|---|
| `Packages/` | Package installation and loading |
| `File_modification/` | Input data preparation |
| `Transforming_iso_matrix/` | Isoform-to-gene count aggregation |
| `Preprocessing/` | Single-cell data preprocessing |
| `Making_diff_expr/` | Differential expression analysis |
| `Output/` | Analysis outputs |
| `full_code.R` | Complete analysis workflow |

## Reproducing the Analysis

### 1. Download the dataset

Download `GSE130708_RAW.tar` from the
[GEO repository](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE130708).

### 2. Set up the environment

Open RStudio and set the repository root as the working
directory. Place the downloaded archive in this directory.

### 3. Run the analysis

Execute the complete workflow in R:

```r
source("full_code.R")
