# Overview

# Duration

**Estimate:** 5.0 h; **Actual:** ...; **Date Start:** 2026-01-28; **Date End:** ...

# Development Log
- [3:00 PM - 5:30 PM, 2026-01-28]: initialized journal entry structure and filled out until section 2.2
- [7:30 PM -- 9:30 PM, 2026-01-29]: changed datasets, downloaded the data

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

```r
data <- read.table(file_path, header = TRUE, check.names = TRUE)
```

### 3.4 Table Parsing

## 4. Data Cleaning

### 4.1 Quality Assessment

### 4.2 Removing Low Read Counts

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