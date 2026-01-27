# Objective

Select, clean, and score an RNA-seq dataset from the Gene Expression Omnibus (GEO) database for assignment 1.

# Duration

**Estimate:** 1.5 h; **Actual:** 2.0 h; **Date Start:** 2026-01-27; **Date End:** 2026-01-28

# Notes

## 1. Dataset Selection

### 1.1 Ideal Criteria
- required to choose a dataset from the GEO database using human cells/tissue within the last ten years
- expression response to experimental conditions must reflect a biological property (e.g. physiological response)
- ensure high gene coverage, presence of biological replicates, and performed on mature experimental platforms

### 1.2 Initial Search
- navigated to the GEO database web-based application through browser; accessed `Search for Studies` at GEO DataSets`
- performed initial search and used side-bar for filtering; encountered mandatory registration, registered under school email
- performed advanced search using the following query; didn't know how to restrict to minimum number of samples or number of conditions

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

### 1.3 Refined Search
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
    - more replicates than the last, bulk RNA-seq, recent, good coverage

- moving forward with the final choice (GSE126964) for clarity and sufficient replicates

### 1.2 Downloading
- must download computationally using the `GEOquery` Bioconductor package, not manually downloaded over browser

## 2. Dataset Cleaning
- how to handle non-unique expression values for specific genes, where there any?
- genes that couldn't be mapped to current HUGO symbols
- outliers? how were they handled in original paper? how many removed?
- how to handle replicates?
- final coverage?

### 2.1 Overview Statistics
- compute statistical overview to assess data quality for control and test conditions of the dataset

### 2.1 xxx

## 3. Dataset Scoring

# Results

# Conclusions

# Outlook

# References
- https://www.ncbi.nlm.nih.gov/geo/