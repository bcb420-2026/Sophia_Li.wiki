# Overview

Complete assignment 1 as defined in the handout.

# Duration

**Estimate:** 5.0 h; **Actual:** ...; **Date Start:** 2026-01-28; **Date End:** ...

# Development Log
- [3:00 PM - 5:30 PM, 2026-01-28]: initialized journal entry structure and filled out until section 2.2
- [7:30 PM -- 9:30 PM, 2026-01-29]: changed datasets, downloaded the data
- [2:30 PM -- 5:00 PM, 2026-02-01]: table parsing, removing lowly expressed
- [12:00 PM -- 3:30 PM, 2026-02-03]: quality assessment, outlier removal
- [7:00 PM -- 10:30 PM, 2026-02-05]: revised removing lowly expressed, normalization
- [1:00 PM -- 7:00 PM, 2026-02-06]: replicate analysis, differential analysis
- [2:00 PM -- 5:00 PM, 2026-02-08]: differential analysis, visualizations
- [10:30 AM -- 9:00 PM, 2026-02-09]: partially finished final draft
- [1:00 PM -- ..., 2026-02-10]: finished final draft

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
- parsed the table: set Ensembl IDs as rownames

```r
# Read the data as a data.frame
data <- read.table(file_path, header = TRUE, check.names = TRUE)
rownames(data) <- data$GeneName
head(data)
```

### 3.4 Metadata Extraction
- extracted sample metadata and initialized as a dataframe

```{r}
# Extract group membership
metadata <- gse_data@gsms
sample_group <- do.call(rbind, lapply(metadata, FUN = function(x) {
  c(x@header$title, x@header$characteristics_ch1)
}))

# Convert group metadata into a data.frame, overwrite the metadata object
metadata <- as.data.frame(sample_group, stringsAsFactors = FALSE)
colnames(metadata) <- c("sample", "sex", "disease_state", "surface_markers", "tissue", "age")

# Set sample name as rownames to align with the counts data
rownames(metadata) <- metadata$sample

head(metadata)
```
- style is inconsistent upon inspection, so I normalized it and turned the disease state into a factor
- remove column name prefixes from each entry, set column names to rownames

```r
# Remove column prefixes from each column values
metadata[, 'sex']             <- gsub(metadata[, 'sex'], 
                                      pattern = "Sex: ", 
                                      replacement = "")
metadata[, 'disease_state']   <- gsub(metadata[, 'disease_state'], 
                                      pattern = "disease state: ", 
                                      replacement = "")
metadata[, 'surface_markers'] <- gsub(metadata[, 'surface_markers'], 
                                      pattern = "surface markers: ", 
                                      replacement = "")
metadata[, 'tissue']          <- gsub(metadata[, 'tissue'], 
                                      pattern = "tissue: ", 
                                      replacement = "")
metadata[, 'age']             <- gsub(metadata[, 'age'], 
                                      pattern = "age: ", 
                                      replacement = "")

#Convert disease state into a factor
metadata$disease_state <- factor(metadata$disease_state, 
                                 levels = unique(metadata$disease_state))
levels(metadata$disease_state) <- gsub("[^A-Za-z0-9_.]", "_", 
                                       levels(metadata$disease_state))

head(metadata)
```

## 4. Data Cleaning

### 4.1 Data Parsing
- previously saw that the column naming conventions are not standardized, I prefer pot-hole style, so I set that
- left sample names alone as it aligns with the metadata entries

```{r}
# Rename the data columns into pothole style
data <- dplyr::rename(data, ensembl_gene_id = GeneName, hgnc_symbol = GeneSymbol)
head(data)
```

### 4.2 Quality Assessment
-   we must start with assessing the data quality before performing any filtering of the raw data
-   here, we aim to detect quality failures rather than biological anomalies

#### 4.2.1 Value Integrity

-   first, let's perform a basic check for any non-numeric or null values

```{r}
# Assert that no non-numeric values exist in the data
is_numeric <- !all(sapply(aabm_data, is.numeric))

# Evaluate if any NAs exist in the data
is_missing <- any(is.na(aabm_data))

data.frame(test = c("Contains non-numeric values", "Contains missing values"),
           result = c(is_numeric, is_missing))
```

-   next, lets prepare a counts matrix without the metadata

```{r}
raw_counts <- as.matrix(aabm_data[, 3:11])
head(raw_counts)
```
-   we verify that there are no outlier values, let's move on

#### 4.2.2 Library Sizes

-   next, we start by inspecting library sizes of each sample
```{r}
# Compute library sizes as the sum of all counts per sample
library_sizes <- colSums(raw_counts)

# Visualize with a barplot
barplot(library_sizes, las = 2, main = "Library sizes per sample", ylab = "Total counts")
```
-   here, we detect some extreme differences in orders-of-magnitude
-   `Ctrl2` has almost double the average library size, `Ctrl7` has a very low library size, and `Ctrl8` is near average; almost a tenfold magnitude difference between `Ctrl2` and `Ctrl7`
-   disease group samples are relatively consistent in comparison; `P21` and `P22` are 2x the median
-   this suggests that they are severe outliers
-   `Ctrl2` is likely over-sequenced, which is technically acceptable; downstream analysis includes size-factor normalization
-   however, `Ctrl7` seems to have low coverage; we flag samples \< 1/3 the median as potential outliers
-   we will further evaluate this outlier in the outlier removal section

#### 4.2.3 Gene Detection

-   next, we'll evaluate the gene detection rate per sample

```{r}
# Count the number of genes per sample that had reads detected
detected_genes <- colSums(raw_counts > 0)

barplot(
    detected_genes,
    las = 2,
    col = "steelblue",
    main = "Detected genes per sample",
    ylab = "Number of detected genes"
)
```
-   here, we see that gene detection is strong and consistent across all samples
-   while we detected `Ctrl7` as an outlier relative to library size, it still has a comparable number of detected genes, even compared to `Ctrl2`; this suggests that it won't have to be removed

#### 4.2.4 Counts Distribution

-   next, let's visualize the counts distribution

```{r}
# Compute the Log of the counts, adding one to avoid zero
log_counts <- log2(raw_counts + 1)
boxplot(log_counts, las = 2, outline = FALSE, main = "Log2(count + 1) distributions")
```
-   again, we confirm that `Ctrl7` seems to be a persistent outlier, whereas `Ctrl2` here seems more normal
-   this confirms not needing to remove `Ctrl7`; library size is small because each gene has fewer reads on average, but the detection rate is comparable
-   coverage is lower and this may make it more noisy; reduced power / higher variance
-   but, as the sample size is so small, its better to preserve it as it is still technically viable

#### 4.2.5 PCA Analysis

-   let's confirm this by visualizing sample-to-sample distance and see if it behaves as an outlier

```{r}
dds <- DESeq2::DESeqDataSetFromMatrix(countData = raw_counts,
                              colData = metadata,
                              design = ~ disease_state)

# Perform a variance-stabilizing transformation
vsd <- DESeq2::vst(dds, blind = TRUE)

# Compute PCA
pca <- stats::prcomp(t(SummarizedExperiment::assay(vsd)))
percent_var <- (pca$sdev ^ 2) / sum(pca$sdev ^ 2) * 100
                     
pca <- data.frame(PC1 = pca$x[, 1], PC2 = pca$x[, 2],
                  sample = colnames(vsd),
                  disease_state = colData(vsd)$disease_state)

# Plot the PCA
ggplot2::ggplot(pca, ggplot2::aes(x = PC1, y = PC2, color = disease_state, label = sample)) +
  ggplot2::geom_point(size = 3) +
  ggrepel::geom_text_repel() +
  ggplot2::xlab(paste0("PC1: ", round(percent_var[1], 1), "% variance")) +
  ggplot2::ylab(paste0("PC2: ", round(percent_var[2], 1), "% variance")) +
  ggplot2::theme_minimal() +
  ggplot2::ggtitle("PCA of variance-stabilized counts")
```
-   we observe that the previously identified outlier is separating strongly along PC1
-   clear signal it behaves differently; 39.5% of total variance
-   technical differences dominate as the largest source of variance, likely driven by low total counts per gene
-   thus, we flag this sample as a technical outlier










```{r}
raw_counts <- as.matrix(data[, 3:11])
head(raw_counts)
```
- first, we start by inspecting library sizes of each sample

```{r}
# Compute library sizes as the sum of all counts per sample
library_sizes <- colSums(raw_counts)

# Visualize with a barplot
barplot(library_sizes, las = 2, main = "Library sizes per sample", ylab = "Total counts"
)
```

- detected some extreme differences in orders-of-magnitude
- `Ctrl2` has almost double the average library size, `Ctrl7` has a very low library size, and `Ctrl8` is near average; almost a tenfold magnitude difference between `Ctrl2` and `Ctrl7`
- disease group samples are relatively consistent in comparison; `P21` and `P22` are 2x the median
- this suggests that they are severe outliers
- `Ctrl2` is likely over-sequenced, which is technically acceptable; downstream analysis includes size-factor normalization
- however, `Ctrl7` seems to have low coverage; we flag samples < 1/3 the median as potential outliers
- will further evaluate this outlier in the outlier removal section
- next, evaluate the gene detection rate per sample

```{r}
# Count the number of genes per sample that had reads detected
detected_genes <- colSums(raw_counts > 0)

barplot(
    detected_genes,
    las = 2,
    col = "steelblue",
    main = "Detected genes per sample",
    ylab = "Number of detected genes"
)
```

- gene detection is strong and consistent across all samples
- while we detected `Ctrl7` as an outlier relative to library size, it still has a comparable number of detected genes, even compared to `Ctrl2`; this suggests that it won't have to be removed
- next visualize it across groups

```{r}
boxplot(
    detected_genes ~ metadata$disease_state,
    ylab = "Detected genes",
    xlab = "Condition",
    main = "Gene detection per condition"
)
```

- control groups have higher gene detection, but order of magnitude is similar, so I didn't flag it as a major concern
- visualized counts distribution next

```{r}
# Compute the Log of the counts, adding one to avoid zero
log_counts <- log2(raw_counts + 1)
boxplot(log_counts, las = 2, outline = FALSE, main = "Log2(count + 1) distributions")
```
- again, confirmed that `Ctrl7` seems to be a persistent outlier, whereas `Ctrl2` here seems more normal
- this confirms not needing to remove `Ctrl7`; library size is small because each gene has fewer reads on average, but the detection rate is comparable
- coverage is lower and this may make it more noisy; reduced power / higher variance
- but, as the sample size is so small, its better to preserve it as it is still technically viable
- confirmed this by visualizing sample-to-sample distance and see if it behaves as an outlier

```{r}
dds <- DESeq2::DESeqDataSetFromMatrix(countData = raw_counts,
                              colData = metadata,
                              design = ~ disease_state)

# Perform a variance-stabilizing transformation
vsd <- DESeq2::vst(dds, blind = TRUE)

# Compute PCA
pca <- stats::prcomp(t(SummarizedExperiment::assay(vsd)))
percent_var <- (pca$sdev ^ 2) / sum(pca$sdev ^ 2) * 100
                     
pca <- data.frame(PC1 = pca$x[, 1], PC2 = pca$x[, 2],
                  sample = colnames(vsd),
                  disease_state = colData(vsd)$disease_state)

# Plot the PCA
ggplot2::ggplot(pca, ggplot2::aes(x = PC1, y = PC2, color = disease_state, label = sample)) +
  ggplot2::geom_point(size = 3) +
  ggrepel::geom_text_repel() +
  ggplot2::xlab(paste0("PC1: ", round(percent_var[1], 1), "% variance")) +
  ggplot2::ylab(paste0("PC2: ", round(percent_var[2], 1), "% variance")) +
  ggplot2::theme_minimal() +
  ggplot2::ggtitle("PCA of variance-stabilized counts")
```
- clearly observed that the previously identified outlier is separating strongly along PC1
- clear signal it behaves differently; 39.5% of total variance
- technical differences dominate as the largest source of variance, likely driven by low total counts per gene
- thus, we flagged this sample as a technical outlier

### 4.3 Outlier Removal

## Outlier Removal

-   we previously identified and validated `Ctrl7` as a technical outlier
-   separates strongly in the PCA and is a major source of variance, extremely low sequencing depth, significantly lower median log2(count), but average coverage for genes detected
-   while the sample size is small, and removing it would leave only two controls, the evidence that its problematic is too strong
-   the original paper did not discuss outliers or any explicit processing and analysis of the bulk RNA-seq data provided on GEO; however, the quality assessment is too strong

```{r}
# Remove the technical outlier from the counts data and metadata
aabm_data$Ctrl7 <- NULL
metadata <- metadata[!(metadata$sample == "Ctrl7"), ]

head(aabm_data)
```

-   let's again visualize using a PCA to confirm the results of the removal

```{r}
# Fetch the raw counts from the subsetted data
raw_counts <- aabm_data[3:10]

# Reconstruct the DESeq2 object with the subsetted data
dds <- DESeq2::DESeqDataSetFromMatrix(countData = raw_counts,
                              colData = metadata,
                              design = ~ disease_state)

# Perform a variance-stabilizing transformation
vsd <- DESeq2::vst(dds, blind = TRUE)

# Compute PCA
pca <- stats::prcomp(t(SummarizedExperiment::assay(vsd)))
percent_var <- (pca$sdev ^ 2) / sum(pca$sdev ^ 2) * 100
                     
pca <- data.frame(PC1 = pca$x[, 1], PC2 = pca$x[, 2],
                  sample = colnames(vsd),
                  disease_state = colData(vsd)$disease_state)

# Plot the PCA
ggplot2::ggplot(pca, ggplot2::aes(x = PC1, y = PC2, color = disease_state, label = sample)) +
  ggplot2::geom_point(size = 3) +
  ggrepel::geom_text_repel() +
  ggplot2::xlab(paste0("PC1: ", round(percent_var[1], 1), "% variance")) +
  ggplot2::ylab(paste0("PC2: ", round(percent_var[2], 1), "% variance")) +
  ggplot2::theme_minimal() +
  ggplot2::ggtitle("PCA of variance-stabilized counts")
```
- we now see that the variance has stabilized and we do not see any more outlier behaviour

### 4.4 Removing Lowly Expressed Genes
- study did not indicate that they removed genes with low read 
- however, it is an important pre-filtering step; genes with very low counts across all libraries provide little evidence for differential expression
- first started with preliminary analysis to assess if filtering is needed; compute summary statistics to evaluate the min, mean, max and IQR

```{r}
raw_counts <- data[3:10]
data.frame(do.call(cbind, lapply(raw_counts, summary)))
```

- the first quantile is zero for all the samples; suggests that there exists many genes that are lowly expressed
- next, analyzed count distributions per gene

```{r}
counts_matrix <- as.matrix(raw_counts)

# Histogram of all counts per gene, combining samples
all_counts <- as.vector(counts_matrix)
ggplot2::ggplot(data.frame(count = all_counts + 1), ggplot2::aes(x = count)) +
    ggplot2::geom_histogram(binwidth = 0.2) +
    ggplot2::scale_x_log10() +
    ggplot2::xlab("Raw counts per gene (log scale)") +
    ggplot2::ylab("Number of genes") +
    ggplot2::theme_minimal() +
    ggplot2::ggtitle("Distribution of raw counts per gene")
```
- here, we see that the distribution is vastly dominated by genes with little to no expression
- the secondary peak is at around 100 counts per gene, implying there is meaningful expression
- however, we see a secondary peak at zero, representing the genes that are essentially unexpressed in most samples; these will contribute little information and can introduce noise to downstream analysis

- next, lets inspect the distribution of gene detections across samples to validate these concerns

```{r}
gene_detect <- base::rowSums(counts_matrix >= 1)
ggplot2::ggplot(data.frame(n_samples = gene_detect), ggplot2::aes(x = n_samples)) +
    ggplot2::geom_histogram(binwidth = 1) +
    ggplot2::xlab("Number of samples gene is detected") +
    ggplot2::ylab("Number of genes") +
    ggplot2::theme_minimal() +
    ggplot2::ggtitle("Gene detection across samples")
```
- here, we see that the majority of genes are detected in all samples, where nearly all genes have at least one read in all samples
- there is a tail towards two, implying lowly expressed genes are minimal compared to all detected genes
- this motivates removal as filtering will remove a small fraction of genes but will improve variance estimation and reduce noise in downstream analysis
- thus, we will move forward with removing lowly expressed genes 
- we have biological replicates for the control (2) and treatment group (6), so we'll favour filtering on a minimum counts per million threshold present in at least two samples (smallest sample size for the groups)
- a rule of thumb is to select a CPM threshold corresponding to a count of 10-15 for the library sizes of the dataset, lets verify this

```{r}
# Plot CPM versus Counts, adding a vertical line at 0.5 CPM
cpm <- edgeR::cpm(data[3:10])
plot(cpm[, 1], raw_counts[, 1], ylim = c(0, 25), xlim = c(0, 25))

# To properly plot these lines, please run the full code chunk at once
abline(h = 10, col = "blue", lty = 2)
abline(v = 17.7, col = "red", lty = 2)
```

- we see that a count of 10 corresponds to a CPM of 17.7, thus we will use this as the threshold for removal

```{r}
# Obtain CPM and compute a summary of how many genes pass the threshold

mask <- data[3:10] > 0
table(rowSums(mask))
```
- hold up...this is flagging a ton of genes, a lot more than normal, switch to different approach?

#### 4.4.1 Second Approach

- thus, we will move forward with removing lowly expressed genes 
- we have biological replicates for the control (2) and treatment group (6), so we'll favour filtering on a minimum counts per million threshold present in at least two samples (smallest sample size for the groups)
- a rule of thumb is to select a CPM threshold corresponding to a count of 10-15 for the library sizes of the dataset, lets verify this

```{r}
# Plot CPM versus Counts, adding a vertical line at 0.5 CPM
cpm <- edgeR::cpm(raw_counts)
plot(cpm[, 1], raw_counts[, 1], ylim = c(0, 20), xlim = c(0, 4))

# To properly plot these lines, please run the full code chunk at once
abline(h = 10, col = "blue", lty = 2)
abline(v = 1.7, col = "red", lty = 2)
```

- we see that a count of 10 corresponds to a CPM of 1.7, thus we will use this as the threshold for removal

```{r}
# Obtain CPM and compute a summary of how many genes pass the threshold
mask <- cpm > 1.7
table(rowSums(mask))
```

- the dataset shows that there are 7651 genes with all samples having greater than 1.7 CPM, whereas 6004 + 1634 = 3062 do not meet the minimum threshold in more than two samples
- next, we filter for genes with at least two TRUEs in each row

```{r}
# Identify passing genes and subset to keep only highly expressed genes
keep <- rowSums(mask) > 2
aabm_data <- aabm_data[keep, ]

# Compute the percentage of genes kept
sum(keep) / length(keep)
```

- after filtering, 11720 genes remain out of 20234, meaning we kept 57.9% of all genes
- this aligns with our expectations, suggesting our CPM threshold of 1.7, corresponding to 10 counts is reasonable
- we also confirm that the coverage is sufficient, as we have 12596 genes post-processing

- now, let's perform a final inspection of the data summary post removal

```{r}
data.frame(do.call(cbind, lapply(aabm_data[3:10], summary)))
```

- now, we see that the first quantile is non-zero and the mean has increased substantially
- while the minimim value is still zero, that is because we enforced a sample constraint

- let's perform a final inspection of the counts distribution after filtering

```{r}
counts_matrix <- as.matrix(aabm_data[3:10])

# Histogram of all counts per gene, combining samples
all_counts <- as.vector(counts_matrix)
ggplot2::ggplot(data.frame(count = all_counts + 1), ggplot2::aes(x = count)) +
    ggplot2::geom_histogram(binwidth = 0.2) +
    ggplot2::scale_x_log10() +
    ggplot2::xlab("Raw counts per gene (log scale)") +
    ggplot2::ylab("Number of genes") +
    ggplot2::theme_minimal() +
    ggplot2::ggtitle("Distribution of raw counts per gene")
```
- now, we see that genes with zero expression still persist, but this is because we enforced a minimum samples
- we see that the zero-count peak, in log-scale, is half the magnitude of the main expression peak
- the goal is to remove extreme low-count, uninformative genes, not to eliminate all zeroes
- thus, the distribution of counts per gene is acceptable; furthermore we do not want to overfilter as we have a small sample size
- the genes with zero expression may simply reflect genes that are not expressed in the small control group, but expressed in the larger disease group; thus, we decided to keep them to preserve informative genes while removing extreme low-count genes

#### 4.4.2 Third Approach
- study did not indicate that they removed genes with low read
- however, it is an important pre-filtering step
- genes with very low counts across all libraries provide little evidence for differential expression
-   lets do some preliminary analysis to assess if filtering is needed
-   we compute summary statistics to evaluate the min, mean, max and IQR

```{r}
data.frame(do.call(cbind, lapply(raw_counts, summary)))
```


-   here, we see that the first quantile is zero for all the samples
-   this suggests that there exists many genes that are lowly expressed
-   next, let's analyze count distributions per gene

```{r}
counts_matrix <- as.matrix(raw_counts)

# Histogram of all counts per gene, combining samples
all_counts <- as.vector(counts_matrix)
ggplot2::ggplot(data.frame(count = all_counts + 1), ggplot2::aes(x = count)) +
    ggplot2::geom_histogram(binwidth = 0.2) +
    ggplot2::scale_x_log10() +
    ggplot2::xlab("Raw counts per gene (log scale)") +
    ggplot2::ylab("Number of genes") +
    ggplot2::theme_minimal() +
    ggplot2::ggtitle("Distribution of raw counts per gene")
```

-   here, we see that the distribution is vastly dominated by genes with little to no expression
-   the secondary peak is at around 100 counts per gene, implying there is meaningful expression
-   we expect to see such a large magnitude of counts at or near zero as we are plotting in the log scale
-   many genes are expressed in only a subset of samples, or not expressed in this tissue at all
-   next, lets inspect the distribution of gene detections across samples to validate these concerns

```{r}
gene_detect <- base::rowSums(counts_matrix >= 1)
ggplot2::ggplot(data.frame(n_samples = gene_detect), ggplot2::aes(x = n_samples)) +
    ggplot2::geom_histogram(binwidth = 1) +
    ggplot2::xlab("Number of samples gene is detected") +
    ggplot2::ylab("Number of genes") +
    ggplot2::theme_minimal() +
    ggplot2::ggtitle("Gene detection across samples")
```

-   here, we see that the majority of genes are detected in all samples, where we see a tail towards zero that slightly increases; here, we can hypothesize the decomposition of each of these peaks
-   the main peak at all samples may represent the core expressed transcriptome which will drive normalization and dispersion estimation
-   the intermediate tail is likely conditionally or weakly expressed genes; this may be disease specific or low-abundance
-   the zero-detected genes with a slight hump may simply correspond to genes not expressed in this tissue or condition
-   comparing the magnitudes implies lowly expressed genes are minimal compared to all detected genes
-   this motivates removal as filtering will remove a small fraction of genes but will improve variance estimation and reduce noise in downstream analysis

-   we use the edgeR package to remove genes with insufficient counts

```{r}
# Initialize a DGEList and the model design
dge <- edgeR::DGEList(counts = raw_counts, group = metadata$disease_state)
design <- stats::model.matrix(~ disease_state, data = metadata)

# Filter by expression using a minimum of three samples
keep <- edgeR::filterByExpr(dge, design)
filtered_dge <- dge[keep, , keep.lib.sizes = FALSE]

# Filter our data object
filtered_aabm <- aabm_data[aabm_data$ensembl_gene_id %in% rownames(filtered_dge$counts), ]

# Compare the retention
nrow(filtered_dge) / nrow(dge)
```

-   after filtering, 11516 genes remain out of 20234, meaning we kept 56.9% of all genes

-   we also confirm that the coverage is sufficient, as we have 12596 genes post-processing

-   now, let's perform a final inspection of the data summary post removal

```{r}
data.frame(do.call(cbind, lapply(filtered_aabm[3:10], summary)))
```

-   now, we see that the first quantile is non-zero and the mean has increased substantially

-   while the minimim value is still zero, that is because we enforced a sample constraint

-   let's perform a final inspection of the counts distribution after filtering

```{r}
counts_matrix <- as.matrix(filtered_aabm[3:10])

# Histogram of all counts per gene, combining samples
all_counts <- as.vector(counts_matrix)
ggplot2::ggplot(data.frame(count = all_counts + 1), ggplot2::aes(x = count)) +
    ggplot2::geom_histogram(binwidth = 0.2) +
    ggplot2::scale_x_log10() +
    ggplot2::xlab("Raw counts per gene (log scale)") +
    ggplot2::ylab("Number of genes") +
    ggplot2::theme_minimal() +
    ggplot2::ggtitle("Distribution of raw counts per gene")
```

-   now, we see that genes with zero expression still persist, but this is because we enforced a minimum samples
-   we see that the zero-count peak, in log-scale, is half the magnitude of the main expression peak
-   the goal is to remove extreme low-count, uninformative genes, not to eliminate all zeroes
-   thus, the distribution of counts per gene is acceptable; furthermore we do not want to overfilter as we have a small sample size
-   the genes with zero expression may simply reflect genes that are not expressed in the small control group, but expressed in the larger disease group; thus, we decided to keep them to preserve informative genes while removing extreme low-count genes

### 4.2 Identifier Mapping

-   dataset already provides HUGO gene symbols, thus we will not manually map them again
-   expression values not unique to specific genes typically mean multiple rows map to the same gene symbol, or single rows map to multiple genes; this would require us to collapse them or discard if rare enough
-   let's first identify if any gene IDs were unable to be mapped to a symbol (e.g. they're missing)
-   while each gene ID uniquely maps to a gene symbol, it is possible (albeit rare) that multiple gene symbols may be mapped, let's inspect for this

```{r}
# Identify the number of gene IDs that don't have a gene symbol
missing_symbol <- sum(is.na(filtered_aabm$hgnc_symbol))

# Compute the unique gene symbol coverage
total_genes <- nrow(filtered_aabm)
unique_genes <- length(unique(filtered_aabm$hgnc_symbol))
symbol_coverage <- (unique_genes / total_genes) * 100

# Identify if any rows are mapped to multiple genes
multi_mapped <- sum(grepl(";", filtered_aabm$hgnc_symbol, fixed = TRUE), na.rm = FALSE)

data.frame(test = c("Number of Missing Symbols", 
                    "Symbol Coverage", 
                    "Number of Multi-Mapped Symbols"),
           result = c(missing_symbol, symbol_coverage, multi_mapped))
```

-   here, we see that we have no missing symbols, full coverage, and no rows mapped to multiple gene symbols
-   now that we've confirmed that all HUGO symbols are properly mapped, let's drop the ensembl gene IDs and use the symbols moving forward

```{r}
# Set the rownames as the HUGO symbols and drop the gene columns
aabm_data <- filtered_aabm
rownames(aabm_data) <- aabm_data$hgnc_symbol
aabm_data$ensembl_gene_id <- NULL
aabm_data$hgnc_symbol <- NULL
head(aabm_data)
```
-   our data is clean and ready for quality control and downstream analysis

## 5. Normalization

-   let's first visualize the distribution of the data using boxplots

```{r}
# Compute the log2 of the raw counts
long_data <- aabm_data %>%
  mutate(gene = rownames(aabm_data)) %>%
  pivot_longer(-gene, names_to = 'sample', values_to = 'value') %>%
  mutate(value = log2(value + 1))

ggplot(long_data, aes(x = sample, y = value)) +
  geom_boxplot(outlier.size = 0.2) +
  theme_bw() +
  theme(axis.text.x = element_text(angle = 90, vjust = 0.5, hjust = 1)) +
  labs(title = "Boxplot of RNA-Seq Data per Sample", x = "Sample", y = ylab)
```
-   let's next visualize the distribution of the data using a density plot

```{r}
ggplot(long_data, aes(x = value, colour = sample)) +
  geom_density() +
  theme_bw() +
  labs(title = "Density Plot of Clean RNA-Seq Data per Sample") +
  guides(colour = "none")
```

### 5.1 TMM Transformation

-   let's perform sample-based normalization using TMM
-   naive normalization assumes that most genes are equally expressed across samples, but this often fails
-   this causes fold-change estimates for most genes to become biased
-   TMM normalizes by computing a weighted trimmed mean of log-fold changes (M-values)
-   this adjusts for library composition differences, not just total counts; thus, producing scaling factors that allow for more accurate comparison for most genes, especially in heterogeneous datasets
-   normalizes by selecting a reference sample and computing fold changes relative to it

```{r}
# Recreate the DGEList object using the cleaned data
dge <- edgeR::DGEList(counts = aabm_data, group = metadata$disease_state)
dge <- edgeR::calcNormFactors(dge, method = "TMM")
normalized_counts <- data.frame(cpm(dge))

head(normalized_counts)
```
-   lets re-analyze the distribution again after normalization
```{r}
normalized_long <- normalized_counts %>%
  mutate(gene = rownames(normalized_counts)) %>%
  pivot_longer(-gene, names_to = 'sample', values_to = 'value') %>%
  mutate(value = log2(value + 1))

ggplot(normalized_long, aes(x = value, colour = sample)) +
  geom_density() +
  theme_bw() +
  labs(title = "Density Plot of Clean RNA-Seq Data per Sample") +
  guides(colour = "none")
```
-   here, we see that the relative distribution of counts within each sample stays the same, as TMM rescales the counts across samples to account for differences in library size; magnitude and shape stay the same
-   we see that variability across samples is reduced, especially in the tails of the distribution, where the distributions align more closely together asthe impact of library size differences is scaled
-   we further see the that the peak shifted back in log-space as each distribution, after normalization, shifts towards the global average; this change is small as the library sizes in the dataset are not dramatically different


### 5.2 Replicate Analysis
-   now that our data has been cleaned and normalized, we need to identify if technical replicates exist in the data
-   biological replicates are kept separate for variance estimates in differential expression analysis
-   if they exist, we need to resolve technical replicates; typically by summing per biological sample
-   we were not provided replicate data in the metadata, thus we must analyze whether any samples are unusually similar or duplicated to verify consistency across samples
-   we do this post cleaning and normalization to reflect true biological similarity, rather than simple sequencing depth differences
-   let's generate a pairwise correlation heatmap on the normalzied data to check that no samples are duplicates or unusually similar
-   we'll focus on the top 500 most variable genes to reduce noise from uninformative low-expression genes

```{r}
# Subset for the top variable genes for a clearer correlation structure
top_var_genes <- head(order(matrixStats::rowVars(as.matrix(normalized_counts)), decreasing = TRUE), 500)

# Compute pairwise Pearson correlations between samples
correlation <- stats::cor(normalized_counts[top_var_genes, ], method = "pearson")

# Visualize as a heatmap
pheatmap::pheatmap(
  correlation,
  clustering_distance_rows = "euclidean",
  clustering_distance_cols = "euclidean",
  clustering_method = "complete",
  main = "Sample-Sample Correlation Heatmap",
  display_numbers = TRUE
)
```
-   we see here that samples `P18` and `P20` show a correlaton of 0.89, `Ctrl8` and `P19` a correlation of 0.90, and `Ctrl2` and `P21` a correlation of 0.88, as the highest correlation we found
-   we typically flag technical replicates when they have a sample-sample correlation in the range greater than 0.95-0.99, thus we don't flag any; no pairs have near-perfect correlation
-   high correlation between some disease and control samples is not unusual in homogeneous cell populations (e.g. Lin-CD34+ bone marrow)
-   no hidden duplicates exist
-   now that the data has been assessed, quality controlled, cleaned, and normalized, we can move ahead with differential gene expression

```{r}
# Clean up intermediate values
rm(correlation, normalized_long, top_var_genes)
```

## 6. Differential Gene Expression

### 6.1 Data Separation
- to visualize the relationship between samples, we'll visualize an MDS plot
- assess similiarities between samples based on their expression profiles
- evaluate how well samples group based on biological characteristics; we'll visualize by disease state
- we expect that samples will cluster based on how similar their gene expression is

```{r}
limma::plotMDS(dge, labels = NULL, pch = 1, 
               col = c("red", "blue")[factor(metadata$disease_state)])
legend("bottomright", legend = levels(factor(metadata$disease_state)),
       pch = c(1), col = c("red", "blue"), title = "Disease State",
       bty = 'n', cex = 0.75)
mtext("MDS Plot of AABM RNA-Seq Data coloured by Disease State", 
      side = 1, line = 4, cex = 0.75)
```
- while we see tight clustering of the control samples and some structure within the disease group, namely two subclusters and two outliers, the small sample size prevents us from concluding a clear separation between disease state

### 6.2 Data Variance
- next, let's visualize the dispersion of the dataset
- we expect RNA-seq data to follow a negative binomial distribution
-large dispersion suggests large variability in gene expression; this could be biologically meaningful or technical variation

```{r}
dge <- edgeR::estimateDisp(dge, design)
edgeR::plotBCV(dispersion, col.tagwise = "red", col.common = "black")
mtext("Dispersion Plot of AABM RNA-Seq Data", side = 1, line = 4, cex = 0.75)
```
- we see a downwards slope in BCV as log-CPM increases, we expect this as lowly expressed genes are more variable, whereas highly expressed genes tend to have lower relative variation
- this further justifies removing lowly expressed genes as they may contribute more noise
- while the common dispersion estimate across all genes, at ~0.8, is high, it is reasonable given the small sample size; we saw biological heterogeneity in the disease group in the MDS plot
- we don't see any evidence of technical failure or abnormal library effects
- next, let's examine the overal distribution of variance across all genes

```{r}
edgeR::plotMeanVar(dge, show.raw.vars = TRUE, NBline = TRUE)
mtext("Mean-Variance Plot of AABM RNA-Seq Data with the Negative Binomial Line",
      side = 1, line = 4, cex = 0.75)
```
- here, we see that our dataset closely follows a negative binomial distribution
- thus, we'll perform differential analysis using `edgeR`

### 6.3 Differential Analysis
- lets use the `edgeR` package to run the differential expression test

```{r}
# Create a contrast to test disease versus control
contrast <- makeContrasts(
  non_SAA_vs_Ctrl = disease_statenon_SAA - disease_stateCtrl,
  levels = design
)

# Fit the data dispersion to the model and test for DE on the disease state
fit <- edgeR::glmQLFit(dge, design)
qlf <- edgeR::glmQLFTest(fit, contrast = contrast)

# Retrieve the top hits by p-value
top_hits <- edgeR::topTags(qlf, sort.by = "PValue", n = nrow(normalized_counts))
top_hits <- as.data.frame(top_hits$table)

head(top_hits)
```

- we further restrict our differentially expressed genes by a p-value < 0.05 to assess for statistical significance
- we used this threshold because it is the standard used test for significance

```{r}
significant_hits <- top_hits[top_hits$PValue < 0.05, ]
dim(significant_hits)
```
- we get 910 significantly differentially expressed genes in this dataset

### 6.4 Multiple Hypothesis Testing
- we must apply BH correction to control for the false discovery rate; this uses FDR values
- need to control for how many genes we actually expect to be statistically significant by chance
- we'll use a cutoff of 0.1; this is the acceptable case for exploratory studies

```{r}
significant_hits <- top_hits[top_hits$FDR <= 0.1 & top_hits$PValue < 0.05, ]
head(significant_hits)
```
- after filtering, we're left with 22 genes that are significantly differentially expressed that survived both BH correction and p-value threshold

### 6.5 Analysis Results

#### 6.5.1 Volcano Plot

- first, we'll visualize our significantly differentially expressed genes using a volcano plot
- we use this plot to visualize the upregulated and downtregulated genes in our dataset and evaluate them against p-value, BH correction, and log-fold-change thresholds
- we'll highlight genes of interest that pass these thresholds

```{r}
# Categorize whether a gene is differentially expressed or not by p-value
top_hits$direction <- "Not Significant"
top_hits$direction[top_hits$logFC > 1.0 & top_hits$PValue < 0.05] <- "Up"
top_hits$direction[top_hits$logFC < -1.0 & top_hits$PValue < 0.05] <- "Down"

# Label genes that pass BH correction
top_hits$label <- NA
top_hits$label[top_hits$FDR < 0.05] <- top_hits$gene_symbol[top_hits$FDR < 0.05]

# Plot a volcano plot with all annotations
ggplot2::ggplot(top_hits, ggplot2::aes(x = logFC, 
                                       y = -log10(PValue), 
                                       col = direction)) +
  ggplot2::geom_point(alpha = 0.6) +
  ggplot2::geom_point(data = subset(top_hits, !is.na(label)), shape = 8, size = 3) +
  ggplot2::theme_minimal() +
  ggrepel::geom_text_repel(ggplot2::aes(label = label), max.overlaps = 20) +
  scale_color_manual(values = c("Up" = "red", "Down" = "blue", "Not Significant" = "grey")) +
  geom_vline(xintercept = c(-1.0, 1.0), col = "red") +
  geom_hline(yintercept = -log10(0.05), col = "red") +
  ggplot2::labs(
    title = "Differential Expression: Disease versus Control",
    x = "log2 fold-change",
    y = "-log10(p-value)"
  )
```
- here, we see that in our FDR-corrected genes, all eight are downregulated
- this may imply consistent repression in the disease state compared to the controls as reference
- however, this is interpretted with caution; the small sample size limits statistical power

#### 6.5.2 Heatmap

- next, we'll visualize our top hits using a heatmap; how the significantly expressed genes separate according to disease state
- we'll visualize all genes with P-value < 0.05, rather than FDR < 0.05, which has very limited results

```{r}
# Extract results that pass the p-value threshold
pval_hits <- rownames(top_hits[top_hits$PValue < 0.05, ])

# Fetch the normalized counts of all p-value significant hits
pval_counts <- normalized_counts[which(rownames(normalized_counts) %in% pval_hits), ]

# Row-normalize the data
heatmap_top_hits <- t(scale(t(pval_counts)))

# Create a colour mapping for disease state
heatmap_col = colorRamp2(c(min(heatmap_top_hits), 0, max(heatmap_top_hits)),
                         c("blue", "white", "red"))
state_colours <- c("green", "purple")
names(state_colours) <- unique(metadata$disease_state)

# Annotate by disease state
annotation <- ComplexHeatmap::HeatmapAnnotation(df = data.frame(aabm = metadata$disease_state),
                                                col = list(aabm = state_colours), show_legend = TRUE)

# Plot the heatmap
ComplexHeatmap::Heatmap(
  as.matrix(heatmap_top_hits),
  top_annotation = annotation,
  column_split = metadata$disease_state,
  cluster_rows = TRUE, cluster_columns = TRUE,
  show_row_dend = TRUE, show_column_dend = TRUE,
  col = heatmap_col,
  show_column_names = FALSE, show_row_names = FALSE,
  show_heatmap_legend = TRUE,
  column_title = ("Top Differentially Expressed Genes in AABM vs. Healthy Samples")
)
```
- here, we see that the conditions do cluster together; particularly, controls cluster together strongly
- controls show high internal consistency; both controls share the same direction of deviation
- approximately half of the genes show higher relative expression in the controls and uniform mild repression in the disease with consistent direction but modest effect sizes
- disease samples are more heterogeneousm but also cluster together with its own sub-groups
- other half of the disease samples show mixed directions, likely reflects biological heterogeneity
- controls cluster tightly together in both the PCA, heatmap, and MDS analyses
- disease samples do not form a tight cluster, often forming subclusters; this reflects what we saw in the PCA analysis; likely again, reflects biological heterogeneity
- small sample size accentuates the variability in the disease size

# Conclusion

# References