# Overview

# Duration

**Estimate:** 5.0 h; **Actual:** ...; **Date Start:** 2026-01-28; **Date End:** ...

# Development Log
- [3:00 PM - 5:30 PM, 2026-01-28]: initialized journal entry structure and filled out until section 2.2
- [7:30 PM -- ..., 2026-01-29]: ...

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
- bulk RNA-sequencing dataset profiling clear cell renal cell carcinoma (ccRCC) in a Chinese patient cohort
- samples primary ccRCC tumour tissues with a smaller set of matched adjacent normal kidney tissues
    - 66 samples; 55 tumour tissues and 11 matched normal tissues
- used HiSeq x Ten for expression profiling by high-throughput sequencing
- study aimed to characterize transcriptomic alterations in ccRCC and enable tumour-normal differential expression and downstream analysis
- large-scale initiatives like TCGA are predominately in Caucasians, thus dataset intends to provide resource for Chinese patients
- dataset published February 22 2019 by Crown Bioscience Inc., associated with two publications:
    - Zhao Q et al., 2020; original study that generated the dataset
    - Zhao Q et al., 2024; preliminary study using the dataset together with TCGA-KIRC

### 2.2 Why I am interested
- racial disparities exist between protected groups that may be lost in studies
- dominance of Caucasians in large-scale initiatives can bias datasets and the studies that use them
- my research centralizes on translational biomedicine and machine learning applications; I'm interested in exploring datasets that explicitly address these racial disparities and how our findings may differ so that I can apply heuristics to my own work


## 3. Dataset Retrieval

### 3.1 Downloading

### 3.2 Table Parsing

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