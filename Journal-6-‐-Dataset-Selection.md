# Objective

Select, clean, and score an RNA-seq dataset from the Gene Expression Omnibus (GEO) database for assignment 1.

# Duration

**Estimate:** 1.5 h; **Actual:** 2.0 h; **Date Start:** 2026-01-27; **Date End:** 2026-01-27

# Notes

## 1. Ideal Criteria
- required to choose a dataset from the GEO database using human cells/tissue within the last ten years
- expression response to experimental conditions must reflect a biological property (e.g. physiological response)
- ensure high gene coverage, presence of biological replicates, and performed on mature experimental platforms

## 2. Initial Search
- navigated to the GEO database web-based application through browser; accessed `Search for Studies` at GEO DataSets`
- performed initial search and used side-bar for filtering; encountered mandatory registration, used school email
- performed advanced search using the following query to restrict for platform, date, and organism

```
(("human"[Organism]) AND "expression profiling by high throughput sequencing"[DataSet Type]) AND ("2016/01/01"[Publication Date] : "3000"[Publication Date])
```
- advanced search returned 50647 results; further refined search for pancreatic ductal adenocarcinoma (PDAC) published by the Lunenfeld-Tanenbaum Research Institute (LTRI) to see if my research project's data was published to GEO yet
- search did not yield results, restricted only for PDAC in the description; yielded 335 results

```
((("human"[Organism]) AND "expression profiling by high throughput sequencing"[DataSet Type]) AND ("2016/01/01"[Publication Date] : "3000"[Publication Date])) AND pancreatic ductal adenocarcinoma[Description] 
```
- chose PDAC because my current research involves investigating tumour microenvironment heterogeneity in imaging mass cytometry data
- manuscript under review; I contributed computational workflow for validating four ROIs in TMA-IMC against WS-IMC ground truth, didn't get into the expression analysis performed in the paper, thus I want to explore this
- wasn't able to find the exact dataset, but found similar; narrowed search to these datasets

- results of refined search were unfruitful, pivoted to breast cancer with the following advanced query; 2670 results

```
((("human"[Organism]) AND "expression profiling by high throughput sequencing"[DataSet Type]) AND ("2016/01/01"[Publication Date] : "3000"[Publication Date])) AND breast cancer[Description] 
```

- results of refined search were unfruitful, pivoted to finding a cancer atlas with the following advanced query; 680 results

```
((("human"[Organism]) AND "expression profiling by high throughput sequencing"[DataSet Type]) AND ("2016/01/01"[Publication Date] : "3000"[Publication Date])) AND atlas[Description] AND healthy[Description]
```

## 3. Refined Search
- considered "In-situ multi-modal characterization of pancreatic cancer reveals tumor cell identity as a defining factor of the surrounding microenvironment. [RNA-Seq]" (GSE310388)
    - mentions 340K spatial low-bulk, 530K spatial single-cell transcriptomes, and human & mouse data
    - overall design is RNA-seq characterization of five cell lines in normoxia versus hypoxia over 14 days
    - SubSeries in a SuperSeries: provides spatial transcriptomics, Nanostring CosMx, and RNA-seq
    - three replicates per cell line, per type, for each day from 1 to 14
    - perhaps consider a more simple dataset that isn't time-series
- considered "Differential Gene Expression Profiles of Pancreatic Ductal Adenocarcinomas among African Americans and Caucasian American Patients" (GSE293744)
    - study aimed to characterize distinct profiles in AA versus WA in PDAC; whole transcriptomic analysis 
    - has both racial groups and disease/control in each
    - well-characterized, has associated paper and full annotations
    - good coverage (Illumina NextSeq 500), sufficient replicates
    - disease versus control replicates may be insufficient
- considered "Genomic characterization of Chinese clear cell renal cell carcinoma" (GSE126964)
    - study has matched tumour versus normal
    - more replicates than the last, bulk RNA-seq, recent (ish)
    - platform is a bit dated, enough coverage?
    - recent enough? maybe aim for within five years?

- moving forward with the final choice (GSE126964) for clarity and sufficient replicates

## 4. First Attempt
- below includes notes I took for `Journal 6 - Dataset Preprocessing`, where I found out that raw RNA-seq counts were not provided

### 4.1 Basic Information
- bulk RNA-sequencing dataset profiling clear cell renal cell carcinoma (ccRCC) in a Chinese patient cohort
- samples primary ccRCC tumour tissues with a smaller set of matched adjacent normal kidney tissues
    - 66 samples; 55 tumour tissues and 11 matched normal tissues
- used HiSeq x Ten for expression profiling by high-throughput sequencing
- study aimed to characterize transcriptomic alterations in ccRCC and enable tumour-normal differential expression and downstream analysis
- large-scale initiatives like TCGA are predominately in Caucasians, thus dataset intends to provide resource for Chinese patients
- dataset published February 22 2019 by Crown Bioscience Inc., associated with two publications:
    - Zhao Q et al., 2020; original study that generated the dataset
    - Zhao Q et al., 2024; preliminary study using the dataset together with TCGA-KIRC

### 4.2 Why I am interested
- racial disparities exist between protected groups that may be lost in studies
- dominance of Caucasians in large-scale initiatives can bias datasets and the studies that use them
- my research centralizes on translational biomedicine and machine learning applications; I'm interested in exploring datasets that explicitly address these racial disparities and how our findings may differ so that I can apply heuristics to my own work

### 4.3 Environment Initialization
- started a Docker instance using the course's image using the following command

```
docker start bcb420-env
```

- created an RMarkdown notebook and `.bib` file for assignment 1, titled `A1_SophiaLi.Rmd` and `A1_SophiaLi_references.bib`
- included the Markdown preamble for the table of contents as described in the previous section
- set up the initial default heads I believe I will use; referred to the headers provided in the assignment handout

### 4.4 Metadata Inspection
- first queried for the experiment metadata using the `GEOquery` package as shown in class
- after manually inspecting the object's attribute, I first tried to access the summary directly, which resulted in an error

```r
library(GEOquery)

gse <- "GSE126964"
metadata <- getGEO(gse, GSEMatrix = FALSE)
metadata$summary
```

- I tried to to access the summary through the object's header, which succeeded

```r
metadata@header$summary
```

- next, I inspected the supplementary files available; I want to look for raw RNA-seq counts
- only one file is available, `GSE126964_Expr_RSEM.txt.gz`; cross-referencing against the GEO database through a web-browser, I confirm that only one supplementary file is provided by the experiment

```r
supplementary_files <- getGEOSuppFiles(gse, fetch_files = FALSE)
```

- looking through the online metadata, I can't confirm if this data is the raw or normalized counts

#### 4.4.1 Original Study
- I referenced the original paper that published the dataset, referring to the data availability section
- this also did not specify if the data deposited is raw or preprocessed
- the section linked a GitHub repository providing the R scripts used to perform the transcriptomic data analysis done in the study
- inspecting this repository, the `expression.R` script loads in a file called `RNAseq_expr_RSEM.csv`, consolidates it with metadata from `Sample_info-2017012014.txt`, then saves it as a table called `RNASeq_expr_RSEM_CccRCC.txt`
- I assume this is the data deposited in GEO, as they both have the `.txt` extension
- further inspection of the R script shows batch correction being performed after merging the dataset with TCGA-KIRC
- I didn't find any mention of preprocessing or normalization, this may suggest that it was already done
- I returned back to the main paper and inspected the Methods section; mentions raw RNA-seq reads passing the FastQC tool
- gene expression data preprocessing section mentions that the MMSEQ software was used to estimate expression, and raw gene counts were normalized by the RSEM software
- I concluded that determining the state of the data was inconclusive as the code is incomplete

#### 4.4.2 Derivative Study
- next, I referenced the second study that used this dataset to see if any information is provided
- the Materials and Methods section refers to "quality-controlled raw RNA-seq reads", but largely discusses filtering steps for gene mutation analysis
- no mention of RNA-seq count preprocessing is mentioned in detail

#### 4.4.3 Sample Inspection
- next, I referred to an arbitrary sample in the dataset on the GEO browser application
- the data processing field states that raw gene counts were normalized by the RSEM software; the supplementary file is the RSEM normalized FPKM values...crap

## Attempt 2
- I need to find a new project that provides raw counts; went back to the GEO browser application
- queried again, but this time I restricted the publication date to within five years as a stronger heuristic; yielded 36573 results

```
(("human"[Organism]) AND "expression profiling by high throughput sequencing"[DataSet Type]) AND ("2021/01/01"[Publication Date] : "3000"[Publication Date])
```

- first inspected SuperSeries "Transcriptome analysis of HSPCs and T cells from aplastic anemia (AA) and healthy donors" (GSE145669)
- includes three SubSeries: full-length RNA-seq, 3' RNA-seq, and bulk RNA-seq
- inspecting the bulk RNA-seq SubSeries "Bulk RNA-seq of aplastic anemia (AA) and healthy donors" (GSE165870)
    - includes nine total samples; three healthy donors and six patients with untreated aplastic anemia
    - lower than I'd like, but for time-sake, I will continue to investigate this project
- inspecting a sample from this dataset, the data processing field details that the supplementary file includes count values
- explicitly says "Gene quantification was using HTSeq (version 0.9.1)"; confidently conclude that these are raw read counts
- associated with one publication, data availability states that the RNA-seq data is deposited in GEO; doesn't mention preprocessing
- referred to methods: low quality reads were trimmed and clean data was aligned against the human genome using STAR

# Conclusions
- decided on a ccRCC dataset for the coming three assignments [X]
- realized the ccRCC dataset does not provide raw read counts
- decided on an aplastic anemia dataset


# References
- https://www.ncbi.nlm.nih.gov/geo/