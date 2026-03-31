# Objective

Complete assignment 3 as defined in teh handout.

# Duration

**Estimate:** 3.0 h; **Actual:** 5.5 h; **Date Start:** 2026-03-28; **Date End:** 2026-03-31

# Development Log
- [6:45 PM -- 7:30 PM, 2026-03-29]: began presentation
- [4:00 PM -- 10:00 PM, 2026-03-30]: rough draft, everything but insights and interpretation
- [12:00 PM -- 4:00 PM, 2026-03-31]: finished presentation

# Notes

## 1. Presentation Criteria
- presentation must be 5-7 minutes max, aim for 6-8 slides; summarize results of non-thresholded pathway analysis using the ranked data
- must include workflow, key findings, and interpretation of results to a scientific audience
- hand in the presentation file as a `PDF`

## 2. Presentation Content
- in general, should include publication-ready figures with legends; same criteria as assignments, so will use the same
- add a link to the presentation on my course GitHub repository and the student wiki

### 2.1 Title Slide
- include my name, assignment, and title

### 2.2 Introduction
- include a brief summary of the dataset and normalization/scoring from the previous assignments
- included a background and motivation slide, and a pipeline overview slide

#### 2.2.1 Disease Background
- rare and severe hematologic disorder
- bone marrow failure and pancytopenia cause deficiency of all blood types
- symptoms include extreme fatigue, frequent infection, bleeding
- treatment include transfusions or bone marrow transplants

#### 2.2.2 Dataset Background
- data taken from Zhu et al. study using single-cell transcriptomics to investigate hematopoietic stem cells in patients with aplastic anemia
- SuperSet contains three datasets, we focused on the bulk RNA-seq subset
- GSE165870: bulk RNA-seq of AA and healthy donors; three control, six disease

#### 2.2.3 Motivations
- treatment limited to management, nothing is curative
- severe cases can be life-threatening
- existing studies are observational; limited comprehensive expression studies (except original)

### 2.3 Methods

#### 2.3.1 Data Cleaning & Quality Control
- filter lowly expressed genes using `edgeR::filterByExpr()`
- minimum three samples for the smallest group aka control group
- 54.3% retention: 20234 -> 10983
- sufficient (?) coverage for downstream
- remove technical outlier aka `Ctrl7` cause it accounted for more than 50% variance

#### 2.3.2 Normalization
- TMM normalization using `edgeR::calcNormFactors()` to account for library composition
- better for noisier datasets (?)

#### 2.3.3 Differential Expression Analysis
- analysis using `edgeR::glmQLFTest()` using `p-value < 0.05` and `|logFC| > 1`; standard thresholds
- also tried p-value and FDR thresholds, ended up choosing `FDR < 0.25` for exploratory
- eight significant hits with `FDR < 0.05`

#### 2.3.4 Thresholded Over-Representation Analysis
- eight gene sets enriched for upregulated and downregulated each; immune, signaling
- used `FDR < 0.25` threshold with `gProfiler2::gost()`; geneset must be 5 to 200
- GOBP, Reactome, KEGG for broader coverage

#### 2.3.5 Non-Thresholded Geneset Enrichment Analysis
- used `GSEA CLI` using `FDR < 0.25` and genesets between 15 to 200; 1000 permutations, weighted scoring scheme
- Bader Lab geneset release September 1, 2025
- Ranking score using magnitude of p-value and direction of logFC
- total gene sets 18971 (double check this...)
- non-SAA (225) and healthy (107) after `logFC` division and `FDR < 0.25`

### 2.4 Results

#### 2.4.1 Enrichment Results
- 104 nodes, 1305 edges, 99.7% coefficients
- include the AutoAnnotate parameters? like FDR cutoff?
- add the enrichment map and summarize into a table...in presentation just talk about top three maybe?

#### 2.4.2 Major Themes
- integrative upregulation of B- and T-cell activation
- systemic suppression of EGFR signaling and endocytosis pathways
- activated: adaptive immune response (T-cell activation, antigen presentation, receptor signaling)
- suppressed: metabolic slowdown (inhibited protein translation, reduced proliferation)

### 2.5 Comparison
- pro: largely consistent and complementary w/overarching theme of adaptive immune activation
- cons: direct comparison not straightforward (nor) meaningful? diff statistical frameworks
- ORA is more driven by the strongest genes, GSEA more coordinated shifts
- GSEA detects more subtle shifts aka the protein translation not in the original paper

### 2.6 Key Insights
- largely agrees: immune-driven model, chronic inflammatory environment in non-SAA anemia
- summarized by immune activation and stress response
- novel finding of translational repression

### 2.7 Deep Dive (Post-analysis)
- ran out of time (presentation running too long)

## 3. Peer Evaluation
- hand in per-week evaluations on quercus
- grade each category from 1 to 5:
    - content accuracy: methods and results are correctly described
    - clarity: presentation is easy to follow
    - visuals: figures are clear and informative
    - interpretation: conclusions are supported by the data
    - overall impact: presentation effective communicates the analysis