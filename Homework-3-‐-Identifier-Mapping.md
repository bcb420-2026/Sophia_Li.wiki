# Overview

Work through the in-class exercise identifier mapping bookdown.

# Duration

**Estimate:** 0.5 h; **Actual:** 0.5 h; **Date Start:** 2026-01-27; **Date End:** 2026-01-27

# Notes

## 1. Setup
- added the identifier mapping exercise as an external connection and squashed it as a subtree
- needed to first remove the previous in-class exercise's external connection
- could have set different names, but I want to keep it cleaned

```
git remote remove external
git remote add external https://github.com/bcb420-2026/Exercise_identifier_mapping.git
git subtree add --prefix=in_class_exercises/id_mapping external main --squash
```

- started a docker session using the BCB420 course image as distributed; locally called `bcb420-env` for virtual environment

```
docker run bcb420-env
```

- opened up the locally hosted session and rendered the bookdown
- opened `docs/index.html` to view the rendered book on browser

```
setwd("/home/rstudio/projects/in_class_exercises/id_mapping")
bookdown::render_book(".")
```

## 2. Bookdown Content

### 2.1 What is ID Mapping
- different technologies and platforms will have their own IDs (e.g. methylation probes, read counts)
- downstream analysis may expect more standardized, higher level IDs such as gene symbols
- ID mapping is core in mapping between lower- and higher-level IDs, versions, and technologies
- mappings will not always be 1:1, stable IDs may map to multiple symbols (aliases or synonyms)
- version suffixes are appended and must be stripped when mapping
- mappings depend on genome build and resource releases, thus annotations may drift


### 2.2 `biomaRt` walk-through

- initialized the `biomaRt` package without pinning a specific version

```
library(biomaRt)
ensembl <- useMart("ensembl")
``` 

- fetch the human dataset from ensembl

```
datasets <- listDatasets(ensembl)
human <- datasets[grep(datasets$dataset, pattern = "hsapiens"), ]
ensembl <- useDataset("hsapiens_gene_ensembl", mart = ensembl)
```

- queried for all gene filters available in Ensembl
- identified the correct filter based on input ID type; chose the `ensembl_gene_id` filter for Ensembl gene IDs

```
all_filters <- listFilters(ensembl)
all_filters[grep(all_filters$name, pattern = "ensembl_gene"), ]
``` 

- queried for all attributes provided by Ensembl; identified common attributes `ensembl_gene_id` and `hgnc_symbol`
- when mapping an input list of gene IDs, such as `ids`, strip version suffixes as below:

```
strip_ensembl_version <- function(x) sub("\\..*$", "", x)
ids_clean <- strip_ensembl_version(ids)
```

- use `getBM()` to extract the mapping; takes the attributes, filters, cleaned IDs, and the mart

```
map <- getBM(
  attributes = c("ensembl_gene_id", "hgnc_symbol"),
  filters = "ensembl_gene_id",
  values = ids_clean,
  mart = ensembl
)
```

- cache the mapping as an R-native object for reproducibility and later use

```
cache_file <- "id_conversion.rds"

if (file.exists(cache_file)) {
  map <- readRDS(cache_file)
} else {
  map <- getBM(
    attributes = c("ensembl_gene_id", "hgnc_symbol"),
    filters = "ensembl_gene_id",
    values = ids_clean,
    mart = ensembl
  )
  saveRDS(map, cache_file)
}
```

- merge the mapping with the original data to add a column with the newly mapped attribute

```
library(dplyr)
df <- tibble(ensembl_gene_id = ids_clean, value = c(1, 2))
df_annot <- left_join(df, map, by = "ensembl_gene_id")
```

### 2.2 Worked Example

- file uses the following parameters:

```
params:
  gse: "GSE233947"
  file_grep: "\\.txt.gz$|\\.tsv.gz$|\\.csv.gz$"
```

- fetched a GEO datasets using the `GEOquery` package
- used locally cached versions of the supplementary files

```
source("./fetch_geo_supp.R")
fetch_geo_supp(gse = params$gse)
```

- read the raw table; I included a shortened version with no safe-guarding

```
path <- file.path("data", params$gse)
files <- list.files(path, pattern = params$file_grep, 
                    full.names = TRUE, recursive = TRUE)
x <- readr::read_tsv(file, show_col_types = FALSE)
```

- fetch the dataset's IDs and map them from Ensembl to HGNC

```
library(biomaRt)

ids <- x[[1]] |> as.character()
ensembl_ids <- unique(strip_ensembl_versions(ids))
ensembl <- useMart("ensembl", dataset = "hsapiens_gene_ensembl")

map <- getBM(
    attributes = c("ensembl_gene_id", "hgnc_symbol"),
    filters = "ensembl_gene_id",
    values = ensembl_ids,
    mart = ensembl
)
```

- merge the mapping back in with the original data to add the mapped symbols as a new column

```
id_col <- names(x)[1]
expr_mapped <- x %>%
    mutate(ensembl_gene_id = strip_ensembl_version(.data[[id_col]])) %>%
    left_join(map, by = "ensembl_gene_id") %>%
  dplyr::select( ensembl_gene_id,hgnc_symbol, everything())
```

### 2.3 Exercises

#### 2.3.1 GSE119732

- query for the dataset and read its raw table

```r
source("./fetch_geo_supp.R")
fetch_geo_supp(gse = "GSE119732")

path <- file.path("data", "GSE119732")
files <- list.files(path, pattern = "\\.txt.gz$|\\.tsv.gz$|\\.csv.gz$",
                    full.names = TRUE, recursive = TRUE)
x <- readr::read_tsv(files[1], show_col_types = FALSE)
```

- extract the first 20 IDs and count how many had versions

```r
ids <- x[[1]][1:20] |> as.character()
sum(grepl("\\.", unlist(ids)))
```

- create a stripped column in the original object

```r
strip_ensembl_version <- function(x) sub("\\..*$", "", x)
x$stripped_gene_id <- strip_ensembl_version(x$gene_id)
```

- map the stripped ensembl identifiers to HGNC symbols
- fuction automatically batches the query

```r
ensembl <- useMart("ensembl")
datasets <- listDatasets(ensembl)
human <- datasets[grep(datasets$dataset, pattern = "hsapiens"), ]
ensembl <- useDataset("hsapiens_gene_ensembl", mart = ensembl)

map <- getBM(
  attributes = c("ensembl_gene_id", "hgnc_symbol"),
  filters = "ensembl_gene_id",
  values = unlist(x$stripped_gene_id),
  mart = ensembl
)
```

- merge the mapping back into the original data to view
- encountered unexpected many-to-many relationship between gene ID and HGNC symbol
- not all IDs were able to be mapped to an HGNC symbol

```r
x <- x %>%
    mutate(ensembl_gene_id = stripped_gene_id) %>%
    left_join(map, by = "ensembl_gene_id") %>%
    dplyr::select(gene_id, hgnc_symbol, everything())
```
#### 2.3.2 GSE122380

- query for the dataset and read its raw table as a table, rather than a `.txt`
- downloaded the dataset, not locally cached

```r
source("./fetch_geo_supp.R")
fetch_geo_supp(gse = "GSE122380")

path <- file.path("data", "GSE122380")
files <- list.files(path, pattern = "\\.txt.gz$|\\.tsv.gz$|\\.csv.gz$",
                    full.names = TRUE, recursive = TRUE)
x <- readr::read_table(files[1], show_col_types = FALSE)
```

- extract the first rows, effectively subsetting the file to 20 rows
- worked with this instead to optimize the example
- added a new column for stripped IDs

```r
x <- x[1:20, ]
strip_ensembl_version <- function(x) sub("\\..*$", "", x)
x$ensembl_gene_id <- strip_ensembl_version(x$Gene_id)
```

- upon manual inspection, the gene IDs do not have ensembl versions; stripped is same
- mapped the identifiers to HGNCs

```r
ensembl <- useMart("ensembl")
datasets <- listDatasets(ensembl)
human <- datasets[grep(datasets$dataset, pattern = "hsapiens"), ]
ensembl <- useDataset("hsapiens_gene_ensembl", mart = ensembl)

map <- getBM(
  attributes = c("ensembl_gene_id", "hgnc_symbol"),
  filters = "ensembl_gene_id",
  values = unlist(x$ensembl_gene_id),
  mart = ensembl
)
```

- merged back with the original data
- already added the stripped gene IDs as the `ensembl_gene_id` column

```r
x <- x %>%
    left_join(map, by = "ensembl_gene_id") %>%
    dplyr::select(Gene_id, hgnc_symbol, everything())
```

#### 2.3.3 Worked Example
- yes, I would be able to use the worked example to process the above two records, but with edits
- they have different column names, formats, and data types; thus would need modification


# Conclusions
- successfully mapped ensembl gene IDs to HGNC gene symbols
- successfully used the primary `biomaRt` and `GEOquery` packages for identifier mapping

# Resources
- http://localhost:8787/files/projects/in_class_exercises/id_mapping/docs/exercises.html#exercise-2-httpswww.ncbi.nlm.nih.govgeoqueryacc.cgiaccgse122380