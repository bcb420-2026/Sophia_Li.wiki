# Objective

Work through the lecture material provided in lecture slides from [Week 3 (January 20) - Expression Data](q.utoronto.ca/courses/415975/modules/items/7538310).

# Duration

**Estimate:** 0.5 h; **Actual:** 0.5 h; **Date Start:** 2026-01-20; **Date End:** 2026-01-20

# Notes

- course progression: extract gene list from omics experiment -> pathway enrichment analysis -> visualize -> interpret
- recommended to use bulk RNA-seq data for assignments: decent coverage, reasonable size for analysis on local devices

## 1. Types of Expression Data

### 1.1 Microarray expression data
- group of technologies that quantify relative concentrations of nucleic acid sequences in solution
- uses a DNA array to probe a solution of labelled nucleic acids, measure hybridization
- technologies are rapidly advancing towards high-throughput sequencing methods

### 1.2 Bulk RNA-seq Expression Data
- multiple platforms of high-throughput sequencing technologies supporting multiple types of reads
- vast majority of published RNA-seq datasets come from short-read Illumina technology
- must control for number of samples and their preparation, read depth, read length, single versus paired-end reads

#### 1.2.1 Bulk RNA-seq Analysis
1. Alignment & Assembly: takes `FASTQ` files outputted by sequencer and maps them to the transcriptome
2. Quantification: aggregate reads to their associated genes and convert to standardized measure (counts)
    - CPM, RPKM / FPKM, TPM, etc. are measures that account for different considerations of variability
3. Normalization & Filtering: account for technical biases and sample issues
    - remove genes with low/no read counts, account for read depth and library size, etc.
4. Model: distribution modelling and analysis for differential expression 

### 1.3 Single-cell RNA-seq Expression Data
- specialized version of bulk RNA-seq on a significantly larger scale
- isolate cells and perform sequencing individually

### 1.4 Protein Expression Data via Mass Spectrometry
- digest proteins into peptides and separate via ionization, mass spectrometry to identify/analyze

# Conclusions
- This course will focus on bulk RNA-seq as the most widely available and supported type of expression data
- This is vastly dominated by the Illumina platform

# Outlook
- I have significant experience working with expression data and differential analysis with Illumina data

# References
- q.utoronto.ca/courses/415975/modules/items/7538310