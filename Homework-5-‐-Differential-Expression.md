# Overview

Work through the in-class exercise differential expression bookdown.

# Duration

**Estimate: ** 0.5h; **Actual:** 0.5h; **Date Start:** 2026-03-02; **Date End:** 2026-03-02

# Notes

## 1. Setup

- removed the previous in-class exercise's external connection
- added the differential expression exercise as an external connection and squashed it as a subtree

```
git remote remove external
git remote add external https://github.com/bcb420-2026/Exercise_identifier_mapping.git
git subtree add --prefix=in_class_exercises/id_mapping external main --squash
```

- rendered the bookdown on the locally hosted session and worked through it

```
setwd("/home/rstudio/projects/in_class_exercises/id_mapping")
bookdown::render_book(".")
```

## 2. Bookdown Content

## 2.1 Setup

### 2.1.1 Data Download

- downloaded RNA-seq data `GSE233947` using the `GeoQuery` package; already downloaded, loaded cache

```
GSE_ID <- "GSE233947"
dir.create("data", showWarnings = FALSE)
supp <- GEOquery::getGEOSuppFiles(
  GSE_ID,
  makeDirectory = TRUE,
  baseDir = "data"
)
```

- read the raw counts into a feature matrix using the `readr` package

```
counts_file <- file.path("data", GSE_ID, "GSE233947_FeatureCounts_V31genes_RawCounts_ENSG.tsv.gz")
stopifnot(file.exists(counts_file))
fc <- readr::read_tsv(counts_file, show_col_types = FALSE)
```

- used the feature counts matrix to build a genes x samples matrix for downstream use
- first set the metadata as null as we parse that next

```
sample_cols <- colnames(fc)
counts <- fc %>%
  dplyr::select( all_of(sample_cols)) %>%
  as.data.frame()
rownames(counts) <- counts$Gene
counts$Gene <- NULL
counts <- as.matrix(counts)
storage.mode(counts) <- "integer"
```

- parse the metadata into cell-line and treatment fields

```
samples <- colnames(counts)[1:ncol(counts)]
cellline  <- unlist(lapply(samples,FUN =
                             function(x){unlist(strsplit(x,split = "_"))[2]}))       
treatment <- unlist(lapply(samples,FUN = 
                             function(x){unlist(strsplit(x,split = "_"))[3]}))     
meta <- data.frame(samples, cellline, treatment)
```

### 2.1.2 Identifier Mapping

- used the `biomaRt` package to map the gene identifiers to their canonical symbols
- same process as the identifier mapping in-class exercise
- error raised: `Failed to perform HTTP request`, likely using `biomaRt` failed; tried again
- second attempt succeeded

```
strip_ensembl_version <- function(x) sub("\\..*$", "", x)

kable_head <- function(x, n = 5, caption = NULL) {
  knitr::kable(utils::head(x, n), caption = caption)
}

mapped_counts <- data.frame(ensembl_gene_id = rownames(counts),counts)
ids<- mapped_counts$ensembl_gene_id

if (any(grepl("^ENSG", strip_ensembl_version(ids)))) {
  library(biomaRt)
  ensembl_ids <- unique(strip_ensembl_version(ids))
  ensembl <- useMart("ensembl", dataset = "hsapiens_gene_ensembl")

  map <- getBM(
    attributes = c("ensembl_gene_id", "hgnc_symbol"),
    filters = "ensembl_gene_id",
    values = ensembl_ids,
    mart = ensembl
  )

  kable_head(map, 10, paste(": mapping preview"))

counts_mapped <- mapped_counts %>%
    left_join(map, by = "ensembl_gene_id") %>%
  dplyr::select( ensembl_gene_id,hgnc_symbol, everything())

  kable_head(counts_mapped[, 1:min(8, ncol(counts_mapped))], 5, paste(": mapped table preview"))
}
```

- saved the intermediate objects, but I deleted it later to free up some storage space

## 2.2 Quality Control

- first, created a `DGEList` object from the `edgeR` package for downstream preprocessing
- we are working with a matrix of nine samples

```
dge <- edgeR::DGEList(counts = counts)
dge$samples <- cbind(dge$samples, meta)
```

- filtered lowly expressed genes using the `edgeR` package, same as the normalization in-class exercise
- confirmed my previous confusion; yes, we perform filtering before normalization

```
design <- model.matrix(~ 0 +  treatment+ cellline, data = meta)

keep <- edgeR::filterByExpr(dge, design)
dge_f <- dge[keep, , keep.lib.sizes = FALSE]
counts_mapped_filtered <- counts_mapped[counts_mapped$ensembl_gene_id %in% rownames(dge_f$counts),] 
```

- normalized the filtered data using the TMM method and the `edgeR` package

```
dge_f <- edgeR::calcNormFactors(dge_f, method = "TMM")
```

- plotted the normalized data using an MDS plot
- we don't observe any clear clustering in the MDS plot by treatment

```
current_colors <- RColorBrewer::brewer.pal(n = length(unique(meta$treatment)), "Set2")
names(current_colors) <- levels(factor(meta$treatment))

plotMDS(dge_f,
  labels = meta$treatment,
  col = current_colors[meta$treatment],
  main = "MDS plot (colored by treatment)"
)
legend("topright",
  legend = names(current_colors),
  col = current_colors,
  pch = 16,
  bty = "n"
)
```

- colouring the MDS plot by cell-line shows much clearer clustering

## 2.3 Limma-Voom

- the `voom` approach from the `limma` package uses an additive model
- fits a linear model + empirical Bayes moderation
- used the `voom` function to estimate treatment effects

```
design <- obj$design

v <- limma::voom(dge_f, design, plot = TRUE)
fit <- limma::lmFit(v, design)
fit <- limma::eBayes(fit, trend = TRUE)

# Contrasts
contr <- limma::makeContrasts(
  `3CTG_vs_NT` = treatment3CTG - treatmentNT,
  `20CTG_vs_NT` = treatment20CTG - treatmentNT,
  `20CTG_vs_3CTG` = treatment20CTG - treatment3CTG,
  levels = design
)

fit2 <- limma::contrasts.fit(fit, contr)
fit2 <- limma::eBayes(fit2, trend = TRUE)
```

- visualized the results using a volcano plot
- we see that there is more positive log-fold change in the `20CTG` treatment group

```
volcano_df <- res_20_vs_nt %>%
  rownames_to_column("ensembl") %>%
  mutate(sig = adj.P.Val < 0.05)

ggplot(volcano_df, aes(x = logFC, y = -log10(P.Value), color = sig)) +
  geom_point(alpha = 0.6) +
  theme_minimal() +
  labs(
    title = "limma-voom: 20CTG vs NT",
    x = "log2 fold-change",
    y = "-log10(p-value)"
  )
``` 

- saved the `limma` results, but will later delete them to save storage

## 2.4 edgeR
- the `edgeR` package uses the quasi-likelihood pipeline with the same additive design
- fits a QL GLM after estimating dispersions; must create contrasts for the design matrix

```
# Contrasts
contr <- makeContrasts(
  `3CTG_vs_NT` = treatment3CTG - treatmentNT,
  `20CTG_vs_NT` = treatment20CTG - treatmentNT,
  `20CTG_vs_3CTG` = treatment20CTG - treatment3CTG,
  levels = design
)

# Estimate dispersion and fit QL model
edge <- edgeR::estimateDisp(dge_f, design)
fit <- edgeR::glmQLFit(edge, design)
```

- volcano plot shows similar results to the `limma` approach, slight preference towards higher expression in 20CTG

```
tab <- topTags(qlf_20_vs_nt, n = Inf)$table %>%
  rownames_to_column("gene") %>%
  mutate(
    neglog10P = -log10(PValue),
    direction = case_when(
      FDR < 0.05 & logFC > 0 ~ "Up",
      FDR < 0.05 & logFC < 0 ~ "Down",
      TRUE ~ "Not sig"
    )
  )

ggplot(tab, aes(x = logFC, y = neglog10P)) +
  geom_point(aes(color = direction), alpha = 0.7, size = 1.2) +
  scale_color_manual(values = c(
    "Up" = "red",
    "Down" = "blue",
    "Not sig" = "grey70"
  )) +
  geom_vline(xintercept = c(-1, 1), linetype = "dashed", color = "steelblue") +
  geom_hline(yintercept = -log10(0.05), linetype = "dashed", color = "steelblue") +
  theme_minimal() +
  labs(
    title = "edgeR volcano: 20CTG vs NT",
    x = "log2 fold change (logFC)",
    y = "-log10(p-value)",
    color = NULL
  )
```

- visualized the top hits as a heatmap; successfully mapped 98% of our datapoints

```
# Keep only the columns we need and ensure they are character
map_df <- mappings %>%
  transmute(
    ensembl = as.character(ensembl_gene_id),
    hgnc_symbol = as.character(hgnc_symbol)
  ) %>%
  distinct(ensembl, .keep_all = TRUE)

# Join mapping onto the edgeR results table (tab_20_vs_nt)
tab_20_vs_nt_annot <- tab_20_vs_nt %>%
  mutate(ensembl = as.character(ensembl)) %>%
  left_join(map_df, by = "ensembl") %>%
  mutate(
    # Use HGNC when available, otherwise fall back to Ensembl
    display_name = ifelse(!is.na(hgnc_symbol) & hgnc_symbol != "",
                          hgnc_symbol,
                          ensembl)
  )
```

- selected the top 50 hits for differential expression by FDR: RSAD2, POU2F2, and BST2 are top three

```
top_n <- 50  # change to 25/100 as desired

top_hits_tbl <- tab_20_vs_nt_annot %>%
  arrange(FDR, PValue) %>%
  slice_head(n = top_n)

# Ensembl IDs for subsetting the matrix
top_hits_ensembl <- top_hits_tbl$ensembl

# Row labels we want to show on the heatmap
top_hits_labels <- top_hits_tbl$display_name
```

- visualized the top hits using a heatmap; reflects similar results to past analysis
- control treatment line shows low expression compared to both treatment lines
- no distinct difference between the 20CTG and 3CTG treatment lines
- slight clustering per cell line in the treatment lines, however

```
col_fun <- circlize::colorRamp2(c(-2, 0, 2), c("blue", "white", "red"))

Heatmap(
  hm_z,
  col = col_fun,
  top_annotation = ha,
  show_row_names = FALSE,
  show_column_names = FALSE,
  cluster_rows = TRUE,
  cluster_columns = TRUE,
  row_title = paste0("Top ", nrow(hm_z), " genes (edgeR: 20CTG vs NT)"),
  column_title = "Samples"
)
```

- subset of approximately four genes that are lowly expressed in the treatment
- further subsetted to two: MK167 and SLC7A14

## 2.5 DESeq2

- the `DESeq2` package directly uses the RNA-seq counts data
- we create a `DESeq` data object to perform the downstream analysis
- computed size factors, dispersions, gene-wise dispersions, mean-dispersion relationship, and fitted the model

```
count_mat <- dge_f$counts
storage.mode(count_mat) <- "integer"
stopifnot(all(colnames(count_mat) == meta$sample))

dds <- DESeqDataSetFromMatrix(
  countData = count_mat,
  colData = as.data.frame(meta),
  design = ~ cellline + treatment
)

dds <- DESeq(dds)
```

- visualized using a volcano plot; again, very similar results
- this approach shows more significant p-value hits for the extreme results
- log-fold-change is also more extreme for these 'outliers'

```
vol <- as.data.frame(res_20_vs_nt) %>%
  rownames_to_column("gene") %>%
  mutate(
    neglog10p = -log10(pvalue),
    direction = case_when(
      !is.na(padj) & padj < 0.05 & log2FoldChange > 0 ~ "Up",
      !is.na(padj) & padj < 0.05 & log2FoldChange < 0 ~ "Down",
      TRUE ~ "Not sig"
    )
  )

ggplot(vol, aes(log2FoldChange, neglog10p)) +
  geom_point(aes(color = direction), alpha = 0.7, size = 1.2) +
  scale_color_manual(values = c(Up = "red", Down = "blue", `Not sig` = "grey70")) +
  theme_minimal() +
  labs(title = "DESeq2: 20CTG vs NT", x = "log2 FC", y = "-log10(p)", color = NULL)
```

# Conclusions
- successfully completed the worked examples
- repeat example with the second dataset was very similar to the first, so I skipped it
- exercises were not provided