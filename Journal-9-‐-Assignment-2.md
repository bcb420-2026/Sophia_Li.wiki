# Overview

Complete assignment 2 as defined in the handout. Note that the revision history has changed because I changed the title of this journal from "Journal 9 - Pathway and Network Analysis" to "Journal 9 - Assignment 2" as per the comment on my Assignment 1 Quercus submission (make the journal entry more obvious). If proof of recurrent edits across the development log is needed, please email me at _sophiamjia.li@mail.utoronto.ca_ and I can attempt to recover it by cloning the repository.

# Duration

**Estimate:** 20.0 h; **Actual:** 21.0 h; **Date Start:** 2026-03-05; **Date End:** 2026-03-10

# Development Log

- [10:00 AM -- 5:00 PM, 2026-03-05]: completed thresholded analysis, began non-thresholded

- [5:30 PM -- 6:30 PM, 2026-03-07]: completed non-thresholded, started enrichment map
- [5:00 PM -- 10:00 PM, 2026-03-08]: completed enrichment map, started interpretation
- [10:00 AM -- 6:00 PM, 2026-03-10]: completed interpretation, wrote out all sections

# Notes

## 1. Dataset Preparation

### 1.1 Preprocessing Protocol

-   dataset acquisition, parsing, filtering, quality assessment, and normalization was performed in assignment 1 already
-   lowly expressed genes were removed using the `edgeR` package
-   an outlier from the healthy control group was removed after quality assessment
-   TMM normalization was performed using the the `edgeR` package

```{r, message = FALSE, warning = FALSE}
library(gprofiler2)
library(dplyr)
```

-   we will use the intermediate and final objects produced by assignment 1 for this assignment

### 1.2 Data Importation

-   first, we start by importing all packages needed for this analysis

```{r, message = FALSE, warning = FALSE}
library(gprofiler2)
library(knitr)
library(dplyr)
```

-   we'll load our normalized counts data, metadata, and differential expression results from assignment 1

```{r, message = FALSE, warning = FALSE}
# Load the data from `.csv` format
aa_data   <- read.csv("aa_normalized_data.csv")
metadata  <- read.csv("aa_metadata.csv")
diff_expr <- read.csv("aa_differential_expression.csv")

# Set the gene symbols as the index
rownames(aa_data)   <- aa_data$X
rownames(metadata)  <- metadata$X
rownames(diff_expr) <- diff_expr$gene_symbol

# Remove the gene symbol artifact (not differential expression)
aa_data$X  <- NULL
metadata$X <- NULL
```

## 2. Thresholded Over-Representation Analysis

-   enrichment analysis, also referred to as over-representation analysis, aims to determine if any gene lists are statistically over-represented in our set of differentially expressed genes (prelim ORA lecture)
-   we evaluate this based on the number of overlapping genes between the sets compared to what we would expect when assuming a random distribution
-   to do this, we must define a threshold of statistical significance to identify genes in our list that are enriched versus depleted in our disease states

### 2.1 Gene Set Definition

- to perform our analysis, we must first define our sets of upregulated and downregulated genes from our list of differentially expressed genes
- we will define our thresholds using p-values, which describes statistical significance, and fold-change, which describes how strong the effect is between our disease groups
- while FDR-adjusted p-values are typically used, our results in assignment 1 show very limited hits of eight downregulated and no upregulated genes; this is insufficient to perform over-representation analysis informatively
- this is because our limited sample size causes multiple-testing correction to become very severe
- while over-representation analysis does not require a strictly defined minimum gene set size, this is too small and will produce unstable enrichment results
- thus, rather than using unadjusted p-values, we will use a threshold of FDR < 0.25 to define exploratory hits for pathway discovery; we will use log-FC \> 1.0 and log-FC \< -1.0 for upregulated and downregulated, respectively

```{r, message = FALSE, warning = FALSE}
# Define the upregulated and downregulated sets with the thresholds
upregulated_genes <- diff_expr$gene_symbol[which(diff_expr$FDR < 0.25 & diff_expr$logFC > 1.0)]
downregulated_genes <- diff_expr$gene_symbol[which(diff_expr$FDR < 0.25 & diff_expr$logFC < -1.0)]

# Define a set of all significant hits
ora_geneset <- union(upregulated_genes, downregulated_genes)
```

- after applying our threshold, we have 59 downregulated and 24 upregulated genes
- while the number of upregulated genes is small, the stability of the analsis should be acceptable, but limited, and thus interpreted with caution

- the `gprofiler2` package will be used to perform over-representation analysis as the most commonly used and regularly maintained tool for thresholded analysis
- GO biological processes, Reactome, and KEGG are used as the annotation sources for our analysis; these were chosen as they are commonly used for bulk RNA-seq datasets to cover general pathways and ontology databases
- the original paper did not perform over-representation analysis, so we made our own informed decisions on our choices of method and annotation sources

### 2.2 Analysis of Upregulated Genes

- to begin, we will first perform our analysis on the upregulated gene set

```{r, message = FALSE, warning = FALSE}
# Run the `g:Profiler` package on the upregulated genes as the query set
upreg_gprofiler_results <- gprofiler2::gost(
  query = upregulated_genes,
  significant = TRUE,
  ordered_query = FALSE,
  exclude_iea = TRUE,
  correction_method = "fdr",
  organism = "hsapiens",
  sources = c("GO:BP", "REAC", "KEGG")
)

# Parse the ORA results into a cleaned dataframe
upreg_ora_results <- upreg_gprofiler_results$result %>%
  dplyr::select(-query, -significant, -parents, -source_order, -recall,
         -effective_domain_size)
```

- here, we see that there are eight significantly enriched pathways in our upregulated gene set, generally revolving around the immune system, B cells, and cell and lymphocyte activation
- we see that all top hits are in the GO annotation set, there were no significant hits in Reactome or KEGG

### 2.3 Analysis of Downregulated Genes

- next, we will perform our analysis on the downregulated gene set
- notably, we saw all significantly differentially expressed genes were downregulated with a threshold of FDR < 0.05 in assignmnet 1
- while we are using an exploratory set of downregulated genes with a looser threshold for significance, our results will still be informative regarding the expression profiles between disease groups

```{r, message = FALSE, warning = FALSE}
# Run the `g:Profiler` package on the downregulated genes as the query set
downreg_gprofiler_results <- gprofiler2::gost(
  query = downregulated_genes,
  significant = TRUE,
  ordered_query = FALSE,
  exclude_iea = TRUE,
  correction_method = "fdr",
  organism = "hsapiens",
  sources = c("GO:BP", "REAC", "KEGG")
)

# Parse the ORA results into a cleaned dataframe
downreg_ora_results <- downreg_gprofiler_results$result %>%
  dplyr::select(-query, -significant, -parents, -source_order, -recall,
         -effective_domain_size)
```

- we similarly see eight significantly enriched pathways in our downregulated gene set, with a broader scope than the upregulated genes
- alternatively, we see that all hits are from the Reactome annotation set, with no hits in Reactome or GO

### 2.4 Analysis of All Significant Genes

- finally, let's perform the analysis on all significant genes together

```{r, message = FALSE, warning = FALSE}
# Run the `g:Profiler` package on the downregulated genes as the query set
ora_gprofiler_results <- gprofiler2::gost(
  query = ora_geneset,
  significant = TRUE,
  ordered_query = FALSE,
  exclude_iea = TRUE,
  correction_method = "fdr",
  organism = "hsapiens",
  sources = c("GO:BP", "REAC", "KEGG")
)

# Parse the ORA results into a cleaned dataframe
ora_results <- ora_gprofiler_results$result %>%
  dplyr::select(-query, -significant, -parents, -source_order, -recall,
         -effective_domain_size)
```

- surprisingly, we get five significantly enriched pathways, we would expect there to be none as pathways are typically upregulated or downregulated

### 2.5 Interpretation

#### 2.5.1 Summary of Results
- thresholded ORA using g:profiler on DE genes from assignment 1 showed pathway activation/repression patterns between non-SAA and healthy samples; exploratory thresholds were FDR < 0.25; log₂FC >1 or <-1; upregulated set had 24 genes; downregulated set had 59 genes
- upregulated genes hit 8 significant GO BP terms, all immune-related; included B cell activation, proliferation, receptor signaling, general immune/lymphocyte activation
- downregulated genes hit 8 significant Reactome terms; all EGFR signaling and clathrin-mediated endocytosis
- full exploratory DE set also hit 5 Reactome terms, overlapping with downregulated set

#### 2.5.2 Analysis by Direction
- combined gene set mostly reflected downregulated pathways; down genes dominate DE list so enrichment stats stronger
- analyzing up/down separately shows more relevant pathways: 8 enriched for down genes alone vs 5 when combined
- genes in a pathway tend to co-express; mixing all DE genes dilutes signal and lowers power; separate analysis recovers biologically meaningful pathways

#### 2.5.3 Comparison with Original Paper's Findings
- see Zhu et al on Zotero...
- results broadly match original study; show more mechanistic/upstream regulation feeding into broader outcomes
- upregulated immune terms (B cell activation, proliferation, receptor signaling, lymphocyte activation) match reported immune/cytokine activation
- downregulated EGFR signaling and clathrin-mediated endocytosis fits with reduced cell cycle activity and higher cell death susceptibility; clathrin needed for receptor trafficking including EGFR; links to RNA processing changes and broader reprogramming of proliferation/cell fate

#### 2.5.4 Support of Findings
- supports known AA immune activation patterns, including T/myeloid compartments, antigen presentation, B-cell/lymphocyte activation
- EGFR signaling down and endocytosis down not previously reported in AA literature but mechanistically consistent; EGFR controls proliferation/survival
- reduced signaling can impair hematopoiesis and increase immune-mediated damage; both clathrin and non-clathrin endocytosis affect EGFR downstream signaling and fate decisions

## 3. Non-Thresholded Gene Set Enrichment Analysis

### 3.1 GSEA Analysis

- in contrast to over-representation analysis that uses a threshold to define sets of upregulated and downregulated genes, non-thresholded gene set enrichment analysis uses all genes that are differentially expressed and ranks them by a differential statistic
- we will rank our differentially expressed genes, as outputted by our analysis in assignment 1, by p-value and fold-change to create a signed ranking score

```{r, message = FALSE, warning = FALSE}
# Rank the differentially expressed genes by ranking score (p-value & FC)
ranked_genes <- diff_expr %>%
  dplyr::arrange(PValue) %>%
  dplyr::mutate(rank = -log10(PValue) * sign(logFC)) %>%
  dplyr::select(gene_symbol, rank)

# Rename the gene_symbol column to gene for compatibility with GSEA
colnames(ranked_genes)[1] <- "gene"

# Save the ranked genes as a `.rnk` file for GSEA
write.table(
  ranked_genes,
  file      = "aa_vs_healthy.rnk",
  sep       = "\t",
  row.names = FALSE, 
  col.names = FALSE,
  quote     = FALSE
)
```

- next, we require a geneset to extract pathways from
- we will retrieve the September 1 2025 release from the Bader lab
- note that this version is explicitly used, rather than the latest release, because duplicate gene set names are present in the gene set; the March 02 2026 release, the latest release at the time of this analysis was performed, is not standard GMT format and is thus not exported correctly

```{r, message = FALSE, warning = FALSE}
# Fetch the (09/01/2025) release from when this analysis was performed 
gmt_url = "https://download.baderlab.org/EM_Genesets/September_01_2025/Human/symbol/"
gmt_file = "Human_GOBP_AllPathways_noPFOCR_no_GO_iea_September_01_2025_symbol.gmt"
dest_gmt_file = file.path("/home/rstudio/projects", gmt_file)

# Download the geneset if its not found at the specified destination
if (!file.exists(dest_gmt_file)) {
  download.file(
    paste(gmt_url, gmt_file, sep = ""),
    destfile = dest_gmt_file
  )
}
```

- we use the `GSEA` package to perform the enrichment analysis
- the `run_gsea` flag is set to FALSE to avoid repeatedly querying during compilation, set this flag to TRUE to query `GSEA` again
- the `bcb420-winter-2026` docker image contains the GSEA jar file required to run this function

```{r, message = FALSE, warning = FALSE}
# Set this to TRUE to run a new instance of GSEA
run_gsea <- FALSE

# Set GSEA parameters based on your current directory paths
analysis_name <- "aa_vs_healthy"
working_dir <- "./"
output_dir <- "./gsea_results"
rnk_file <- "./aa_vs_healthy.rnk"
gsea_jar <- "/home/rstudio/GSEA_4.4.0/gsea-cli.sh"

# Run a new instance of GSEA if toggled
if (run_gsea) {
  command <- paste(
    "", gsea_jar,  
    "GSEAPreRanked -gmx", dest_gmt_file, 
    "-rnk", file.path(working_dir, rnk_file), 
    "-collapse false -nperm 1000 -scoring_scheme weighted", 
    "-rpt_label ", analysis_name,
    "  -plot_top_x 20 -rnd_seed 12345  -set_max 200",  
    " -set_min 15 -zip_report false ",
    " -out", output_dir, 
    " > gsea_output.txt", sep = " "
  )
  system(command)
}
```

- the analysis outputs its results in an `HTML` file, which we will parse
- if a new `GSEA` query was performed, update the `gsea_results_dir` with the outputted directory name

```{r, message = FALSE, warning = FALSE}
# Change this path if a new query was performed
gsea_results_dir <- "aa_vs_healthy.GseaPreranked.1772746541462"

# Extract the results and embed it
gsea_results <- file.path(output_dir, gsea_results_dir, "index.html")
htmltools::tags$iframe(
  sr = gsea_results,
  height = "500px",
  width = "100%",
  frameborder = "0"
)
```
- the importation isn't working correctly, trying the following instead:
```{r, message = FALSE, warning = FALSE, results = "asis", echo = FALSE}
# Change this path if a new query was performed
gsea_results_dir <- "aa_vs_healthy.GseaPreranked.1772746541462"

# Extract the results and embed it
gsea_results <- file.path(output_dir, gsea_results_dir, "index.html")
cat(sprintf(
  '<iframe src="%s" height="800px" width="100%%" frameborder="0"></iframe>',
  gsea_results
))
```
- here, we see that 3248 out of 4894 gene sets are upregulated in our disease state
- this is versus 1646 out of 4894 gene sets are upregulated in our control state
- furthermore, we see that our gene set size filters (15-200) filtered out 14077 out of 18971 gene sets, resulting in the remaining 4894 used in our analysis

### 3.2 Enrichment Map

- to better interpret our non-thresholded enrichment results, we will generate an enrichment plot, a specialized type of network plot, using the `Cytoscape` web-tool
- the 3.10.4 version of the `Cytoscape` application was used over the browser tool
- the EnrichmentMap pipeline collection was used in the applicaiton as downlaoded from the Cytoscape app store (version 1.1.0)
- network visualization allows us to effectively represent relationships between the genes and gene sets of our results; it also facilitates network analysis, where we can identify sub-nteworks, paths between nodes, and central nodes in the topology
- the `Cytoscape` tool will translate our `GSEA` results into a network of gene sets as nodes and form connections between sets based on genes in common

#### 3.2.1 Basic Map
- we will use the `GSEA` run performed prior to generate the enrichment map with the following parameters:
- note that the optional classes parameter is omitted

**GSEA Enrichment Map Parameters**
- name: aa_vs_healthy
- analysis type: GSEA
- Enrichments (positive): `~/projects/gsea_results/aa_vs_healthy.GseaPreranked.1772746541462/gsea_report_for_na_neg_1772746541462.tsv`
- Enrichments (negative): `~/projects/gsea_results/aa_vs_healthy.GseaPreranked.1772746541462/gsea_report_for_na_neg_1772746541462.tsv`
- GMT File: `~/projects/Human_GOBP_AllPathways_noPFOCR_no_GO_iea_September_01_2025_symbol.gmt`
- Ranks File: `~/projects/aa_vs_healthy.rnk`
- Expression Data: `~/projects/aa_normalized_data.csv`
- Phenotypes: AA (Up), Healthy (Down)
- FDR q-value cutoff: 0.05

- building this enrichment map will create a rough, unformatted map

```{r, message = FALSE, warning = FALSE}
knitr::include_graphics("figures/rough_map.png")
```
- inspecting our map's metadata prior to manual layout, we see that there are 104 nodes and 1305 edges

#### 3.2.2 Final Map

- to format our final enrichment map, we must annotate and manually format it
- we used the AutoAnnotate, annotation, and style panels to format the final enrichment map with the following parameters

- Clusters
  - Cluster Creation: Use clusterMaker2 App
  - Layout network to minimize cluster overlap: yes
  - Label Creation: Use WordCloud app (most frequent words in cluster and adjacent words)
  - Max words per label: 3
  - Minimum word occurrence: 1
  - Adjacent word bonus: 8

- Styling:
- label fond size: 12
- (node) size: 15
- Label Position: (manually inputted to below the node)
- Label Background Colour: light green
- Label Background Shape: rounded rectangle
- Repressed Pathways box: light blue, border width of 1
- Activated Pathways box: light red, border width of 1

```{r, message = FALSE, warning = FALSE}
knitr::include_graphics("figures/enrichment_map.png")
```

### 3.3 Theme Network
- we further collapse our final enrichment map into a theme network by pulling only the cluster names that are present 

```{r, message = FALSE, warning = FALSE}
knitr::include_graphics("figures/theme_network.png")
```

### 3.4 Interpretation

#### 3.4.1 Summary of Results
- performed GSEA on ranked genes; looked at all gene sets w/o a strict cutoff
- 4894 sets analyzed (filtered out tiny/huge sets): Non-SAA samples: 3248 up, 255 significant, Healthy samples: 1646 up (aka down in non-SAA), 107 significant
- Cytoscape results: 104 nodes, 1305 edges, big cluster for downregulated stuff (protein translation), smaller clusters for immune stuff (antigen presentation, T cell signaling, receptor signaling, etc.)

#### 3.4.2 Major Network Themes
- Collapsed map into 28 clusters: 7 repressed, 21 activated
- Clusters mostly disconnected—functional stuff is separate
- Repressed = protein translation and biosynthesis (less proliferation/metabolism)
- Activated = immune processes (antigen presentation, T cell activation, receptor signaling)
- Some small activated clusters (lipoprotein response, differentiation) might be interesting/new

#### 3.4.3 Comparison with Original Paper's Findings
- Activated immune stuff matches what the original paper found (immune/cytokine signaling up)
- Paper talked about altered splicing/polyA, not ribosome/translation repression we see; Could be related downstream, but not directly the same
- Stress-related transcription programs match: translation down, immune signaling up...? double check this

#### 3.4.4 Support of Findings
- added references to Zotero bibliography
- Non-SAA shows immune activation (cytotoxic T cells, Th1/Th17, IFN-γ/TNF‑α, antigen presentation in HSPCs); Matches our upregulated immune gene sets
- Stress responses can suppress translation and biosynthesis while turning on stress genes; the data fits this pattern, though no study directly links splicing defects to translation repression
- IFN‑γ/TNF‑α-related apoptosis/ferroptosis patterns in AA match our immune signaling clusters

#### 3.4.5 Comparison with Thresholded Analysis
- see Zhang et al. reference in Zotero
- Thresholded (ORA) vs non-thresholded (GSEA) mostly agree: immune activation is the big theme
- ORA spots strong changes in a few genes; GSEA picks up smaller coordinated shifts across many genes
- ORA found down EGFR and clathrin-mediated endocytosis; GSEA found down protein translation
- Both approaches together give a fuller picture: adaptive immune activation, clonal expansion, antigen/TCR/BCR signaling

# 4. Conclusion
- both analysis found immune activation
- thresholded was more adaptive immune processes; non-thresholded more broad, antigen presentation and remodeling
- downregulation was more widespread...didn't really agree tbh