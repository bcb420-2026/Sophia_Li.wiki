# Overview

# Duration

**Estimate:** 5.0 h; **Actual:** ...; **Date Start:** 2026-01-28; **Date End:** ...

# Development Log
- [3:00 PM - 5:30 PM, 2026-01-28]: initialized journal entry structure and filled out until section 2.2
- [7:30 PM -- 9:30 PM, 2026-01-29]: changed datasets, downloaded the data
- [2:30 PM -- 

# Notes
- structured the following sections to align as closely as possible to the headers and subheaders of the assignment

## 1. RMarkdown Formatting
- assignment criteria is very strict on RMarkdown formatting and how the assignment should be laid out
- must include table of contents, headers/subheaders (ones from assignment page), 
- figures should be manuscript-level with full comprehensive captions of methods; including tables
- collapse all code chunks for visual coherence
- add section at end that directly points each assignment question to its corresponding answer/section
    - add section anchors using `{#anchor-name}` next to the section header and link with `[Header Name]{#anchor-name}`
- full citations (add `references.bib`)
- we were shown an example in class, thus I will refer to this example for general formatting criteria
- aligning by tips detailed in the lecture 3 material "RMarkdown Tips"

### 1.1 Table of Contents
- include a table of contents by including it in the RMarkdown preamble at the top
- specify additional attributes like bibliography, figure captions, etc.
- dynamically add the date, rather than hard-coding it

```r
---
title: "BCB420H1 Winter 2026 - Assignment 1"
subtitle: "Dataset Selection, Preprocessing, and Differential Expression Analysis" 
author: "Sophia Li"
date: "r Sys.Date()"
output:
  html_document:
    toc: true
    toc_depth: 2
    toc_float: true
    number_sections: true
    theme: flatly
    highlight: tango
    fig_caption: true
    df_print: paged 
    code_folding: hide
bibliography: A1_SophiaLi_references.bib
csl: biomed-central.csl
nocite: '@*'
link-citations: true
---
```

### 1.2 References
- use `bibtex` for dynamic references; include `A1_SophiaLi_references.bib` in repository and markdown preamble
- specified the reference style in the markdown preamble as `biomed-central.csl`
- define articles in the `.bib` file and refer to them in the assignment markdown using `@{article_tag}`
- directly fetch article citations by selecting the `bibtext` option

```
@article{article_tag},
    title={...},
    author={firstname, lastname and firstname, lastname and ...},
    journal={...},
    volume={},
    number={},
    pages={...--...},
    year={},
    publisher={}
```

- include a full citation as `[text](text_link)[@article_tag]` to add both the article link and the in-text citation

### 1.3 Code Chunks
- include `message = FALSE, warning = FALSE, error = FALSE, results = 'hide'` into each code chunk preamble for final copy
- during development, leave `message = TRUE` and `warning = TRUE` to make sure output is correct

## 2. Dataset Introduction

### 2.1 Basic Information
- bulk RNA-seq dataset of Lin-CD34+ hematopoietic stem and progenitor cells derived from bone marrow of healthy donors and untreated aplastic anemia (AA) patients
- samples bone marrow aspirates from patients with untreated AA versus mononuclear cells from healthy patients
    - 9 samples; 6 disease and 3 control
- used Illumina NovaSeq 6000 for expression profiling by high-throughput sequencing
- clean reads were aligned against the human GRCh38 genome using STAR (version 2.7), HTSeq used for gene quantification
- dataset published by Zhu et al. 2021 in the journal _Blood_

### 2.2 Why I am interested
- idk

## 3. Dataset Retrieval

### 3.1 Environment Initialization
- started a Docker instance using the course's image using the following command

```
docker start bcb420-env
```

- created an RMarkdown notebook and `.bib` file for assignment 1, titled `A1_SophiaLi.Rmd` and `A1_SophiaLi_references.bib`
- included the Markdown preamble for the table of contents as described in the previous section
- set up the initial default heads I believe I will use; referred to the headers provided in the assignment handout

### 3.2 Metadata Inspection
- first queried for the experiment metadata using the `GEOquery` package as shown in class
- after manually inspecting the object's attribute, I first tried to access the summary directly, which resulted in an error

```r
library(GEOquery)

gse <- "GSE165870"
metadata <- getGEO(gse, GSEMatrix = FALSE)
metadata$summary
```

- I tried to to access the summary through the object's header, which succeeded

```r
metadata@header$summary
```

- next, I inspected the supplementary files available; I want to look for raw RNA-seq counts
- only one file is available, `GSE165870_Full_length_bulk_counts.txt.gz`; cross-referencing against the GEO database through a web-browser, I confirm that only one supplementary file is provided by the experiment

```r
supplementary_files <- getGEOSuppFiles(gse, fetch_files = FALSE)
```

- referring to the metadata available on GEO through my browser and the original paper, I confirm that these are raw read counts

### 3.3 Downloading
- moved forward with downloading the supplementary file; default downloaded to the current working directory

```r
file_path = file.path(download_dir, gse, filename)
if (! file.exists(file_path)) {
  file <- getGEOSuppFiles(gse, 
                          filter_regex = filename, 
                          baseDir = download_dir, 
                          fetch_files = TRUE)
}
```

- loaded the counts data as a table and inspected, data was loaded successfully
- confirmed the three controls and six disease; genes seem to already be mapped to gene symbols
- sample type is indicated by `P` or `Ctrl`; 20234 genes, no metadata provided in the table itself
- parsed the table: set Ensembl IDs as rownames, dropped gene symbols cause I'll do it manually later

```r
# Read the data as a data.frame
data <- read.table(file_path, header = TRUE, check.names = TRUE)

# Extract the counts and set the Ensembl gene IDs as the rownames
counts <- data[, -(1:2)]
rownames(counts) <- data[, 1]
```

## 4. Data Cleaning

### 4.1 Quality Assessment

- investigate low-expression genes by computing statistics for each gene
- all samples had their first quantile be 0 but mean values are high

```r
data.frame(do.call(cbind, lapply(data[, 3:11], summary)))
```

### 4.2 Removing Lowly Expressed Genes
- study did not indicate that they removed genes with low read counts; focused largely on single-cell and included bulk RNA as supplementary, but provided little description of analysis; provided code in a repository, but none were for bulk RNA
- however, in our quality control analysis, we identified genes that were lowly or not expressed, thus we will proceed with removing them
- genes with very low counts across all libraries provide little evidence for differential expression
- we have biological replicates for the control (3) and treatment group (6), so we'll favour filtering on a minimum counts per million threshold present in at least three samples (smallest sample size for the groups)

- a rule of thumb is to select a CPM threshold corresponding to a count of 10-15 for the library sizes of the dataset, lets verify this

```r
# Plot CPM versus Counts, adding a vertical line at 0.5 CPM
plot(cpm[, 1], counts[, 1], ylim = c(0, 50), xlim = c(0, 3))
abline(h = 10, col = "blue", lty = 2)
abline(v = 1.695, col = "red", lty = 2)
```
- we see that a count of 10 corresponds to a CPM of ~1.7, thus we will use this as the threshold for removal

```{r}
# Obtain CPM and compute a summary of how many genes pass the threshold
cpm <- edgeR::cpm(counts)
mask <- cpm > 1.7
table(rowSums(mask))
```

- the dataset shows that there are 7386 genes with all samples having greater than 1.7 CPM, whereas 3911 + 2779 + 1273 miss the threshold of at least 3 samples
- next, we filter for genes with at least three TRUEs in each row

```{r}
# Identify passing genes and subset to keep only highly expressed genes
keep <- rowSums(mask) >= 3
counts.keep <- counts[keep, ]

# Inspect the resulting data
dim(counts.keep)
```
- after filtering, 12271 genes remain out of 20234

### 4.2 Identifier Mapping

### 4.3 Outlier Removal

## 5. Normalization

### 5.1 TMM Transformation

### 5.2 Outlier Analysis

## 6. Differential Gene Expression

### 6.1 Data Separation
- MDS plot

### 6.2 Differential Analysis

### 6.3 Multiple Hypothesis Testing
- how many genes passed p-value correction

### 6.4 Analysis Results
- visualize amount of differentially expressed genes using MA plot or volcano plot; highlight genes of interest
- visualize top hits using heatmap; do conditions cluster together? why or why not

# Conclusion

# References