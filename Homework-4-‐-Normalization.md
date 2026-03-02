# Overview

Work through the in-class exercise identifier mapping bookdown.

# Duration

**Estimated:** 0.5h; **Actual:** 0.5h; **Date Start:** 2026-03-02; **Date End:** 2026-03-02

# Notes

## 1. Setup

- removed the previous in-class exercise's external connection
- added the normalization mapping exercise as an external connection and squashed it as a subtree

```
git remote remove external
git remote add external https://github.com/bcb420-2026/Exercise_data_normalization.git
git subtree add --prefix=in_class_exercises/normalization external main --squash
```

- started a docker session using the BCB420 course image

```
docker run bcb420-env
```

- rendered the bookdown in the locally hosted session and worked through it

```
setwd("/home/rstudio/projects/in_class_exercises/id_mapping")
bookdown::render_book(".")
```

## 2. Bookdown Content

### 2.1 What is Normalization
- adjusts raw measurements so samples are comparable
- removes technical effects to preserve biological signal
    - technical variation: library size, batch effects, gene length, GC content biases
    - biological variation: condition, tissue, genotype, treatment, disease type

### 2.2 Normalization Methods
- Library-Size Scaling: divide each sample by its total counts, accounts for sequencing depth
    - Counts-per-million (CPM): normalize for library size
    - TPM: normalize for library size and gene length
    - FPKM/RPKM: normalize for library size and gene length, account for fragments
- Distribution-Based Normalization: force sample distributions to match
    - TMM: computes scaling factors to adjust library sizes, ignores the weird genes
    - RLE / Size Factors: median-of-ratios approach, what 'most' genes are doing

### 2.3 Normalization Walkthrough
- could not directly run the code in the section; error `unused argument (GSE = gse)`
- changed `GSE = gse` to just `gse` which successfully downloaded the data
- loaded the raw table of RNA-seq counts using the `GEOQuery` package

```
gse <- "GSE119732"
source("./supp_functions.R")
fetch_geo_supp(gse = gse)
path <- file.path("data", gse)
files <- list.files(path, pattern = "\\.txt.gz$|\\.tsv.gz$|\\.csv.gz$", 
                    full.names = TRUE, recursive = TRUE)
```

- visualized the data distribution first with a boxplot

```
plot_box <- function(mat, main = "", ylab = "log2(counts+1)") {
  df <- as.data.frame(mat)
  df_long <- df |>
    mutate(gene = rownames(df)) |>
    pivot_longer(-gene, names_to = "sample", values_to = "value") |>
    mutate(value = log2(value + 1))

  ggplot(df_long, aes(x = sample, y = value)) +
    geom_boxplot(outlier.size = 0.2) +
    theme_bw() +
    theme(axis.text.x = element_text(angle = 90, vjust = 0.5, hjust = 1)) +
    labs(title = main, x = "Sample", y = ylab)
}
```

- next visualized using a density plot

```
plot_density <- function(mat, main = "") {
  df <- as.data.frame(mat)
  df_long <- df |>
    mutate(gene = rownames(df)) |>
    pivot_longer(-gene, names_to = "sample", values_to = "value") |>
    mutate(value = log2(value + 1))

  ggplot(df_long, aes(x = value, colour = sample)) +
    geom_density() +
    theme_bw() +
    labs(title = main, x = "log2(counts+1)", y = "Density") +
    guides(colour = "none")
}
```

### 2.4 Worked Examples

#### 2.4.1 Setup

- downloaded the dataset using the `GEOquery` package with identifier `GSE119732` (locally cached)

```
gse <- "GSE119732"
source("./supp_functions.R")
fetch_geo_supp(gse = gse)
path <- file.path("data", gse)
files <- list.files(path, pattern = "\\.txt.gz$|\\.tsv.gz$|\\.csv.gz$", 
                    full.names = TRUE, recursive = TRUE)
```

#### 2.4.2 CPM

- used the `edgeR` package to convert the raw data into CPM

```
x_cpm <- cpm(y = x[,2:ncol(x)])
```

- filtered out lowly expressed using the `edgeR` package again
- slightly confused, because from my knowledge we should remove lowly expressed genes prior to normalization to avoid skewing the scaling factors?

```
to_remove <- edgeR::filterByExpr(x_cpm,min.count = 3)
x_cpm_filtered <- x_cpm[to_remove,]
```

- alternatively, filter for lowly expressed based on disease state

```
to_remove_withdesign <- edgeR::filterByExpr(x_cpm,min.count = 3,
                                            design = design)
x_cpm_filtered_withdesign <- x_cpm[to_remove_withdesign,]
```

#### 2.4.3 TMM

- used the `edgeR` package to alternatively use the `TMM` normalization method

```
dge <- DGEList(counts = x[,2:ncol(x)])
dge_filtered <- dge[filterByExpr(dge),]
dge_filtered  <- calcNormFactors(dge_filtered , method = "TMM")
norm_cpm <- cpm(dge_filtered , log = FALSE, prior.count = 1)
```

- tried again with the disease state incorporated (using the design matrix)

```
dge <- DGEList(counts = x[,2:ncol(x)],group = sample_data$celltype)
dge_filtered <- dge[filterByExpr(dge),]
dge_filtered  <- calcNormFactors(dge_filtered , method = "TMM")
norm_cpm <- cpm(dge_filtered , log = FALSE, prior.count = 1)
```

- inspecting the MDS plot, we now see that the disease states cluster together (sort of)

#### 2.4.4 RLE
- this time, we used the `DESeq2` package with the design matrix

```
counts <- x[,2:ncol(x)]

keep <- rowSums(counts >= 10) >= 2
counts_filtered <- counts[keep, ]
dds <- DESeqDataSetFromMatrix(countData = counts_filtered, 
                              colData = sample_data,
                              design = design)
dds <- estimateSizeFactors(dds)
norm_counts <- counts(dds, normalized = TRUE)
```

### 2.5 Exercises
- seems like the exercises included in this bookdown are not the right ones?
- exercises are the same as the `Identifier Mapping` in-class exercise?

# Conclusions
- successfully worked through the Normalization worked examples
- normalization exercises are missing