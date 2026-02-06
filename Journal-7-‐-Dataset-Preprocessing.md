# Overview

# Duration

**Estimate:** 5.0 h; **Actual:** ...; **Date Start:** 2026-01-28; **Date End:** ...

# Development Log
- [3:00 PM - 5:30 PM, 2026-01-28]: initialized journal entry structure and filled out until section 2.2
- [7:30 PM -- 9:30 PM, 2026-01-29]: changed datasets, downloaded the data
- [2:30 PM -- 5:00 PM, 2026-02-01]: table parsing, removing lowly expressed
- [12:00 PM -- 3:30 PM, 2026-02-03]: quality assessment, outlier removal
- [7:00 PM -- 10:30 PM, 2026-02-05]: revised removing lowly expressed, normalization
- [1:00 PM -- ..., 2026-02-06]: 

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
- we need to assess the data quality before performing an filtering of the raw data; I'm confused by the order said on the assignment?
- I'll move forward with doing QA first as that is the most standard workflow
- prepared a counts matrix without the gene metadata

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

- previously identified and validated `Ctrl7` as a technical outlier
- separates strongly in the PCA and is a major source of variance, extremely low sequencing depth, significantly lower median log2(count), but average coverage for genes detected
- while the sample size is small, and removing it would leave only two controls, the evidence that its problematic is too strong 

```{r}
# Remove the technical outlier from the counts data and metadata
data$Ctrl7 <- NULL
head(data)

metadata <- metadata[!(metadata$sample == "Ctrl7"), ]
head(metadata)
```

- confirmed with a PCA post-removal to see the results

```{r}

# Reconstruct the DESeq2 object with the subsetted data
raw_counts <- data[3:10]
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