# Objective

Work through the GEO Exploration homework assignment bookdown: tutorial of how to find expression datasets and metadata using the `GEOmetadb` package in R.

# Duration

**Estimated:** 1.5 h; **Actual:** 2.5 h; **Date Start:** 2026-01-20; **Date End:** 2026-01-23

# Procedure

## 1. Setup Bookdown
- navigated to my local working directory working directory before referencing the exercise branch
- added the exercise repository as a subdirectory in the current working directory
- initialized a BCB420 docker container session and opened the locally hosted RStudio session at `http://localhost:8787/`

```
cd /Users/sophiali/Desktop/BCB420/Sophia_Li
git remote add external https://github.com/bcb420-2026/Exercise_Finding_Expression_data.git
git subtree add --prefix=in_class_exercises/using_geometadb external main --squash
docker start bcb420-env
```

- set the working directory to `using_geometadb` and rendered the bookdown
- rendering took ~30 minutes as it downloaded the `.sqlite` file, which was very large

```
setwd("~/projects/in_class_exercises/using_geometadb")
bookdown::render_book(".") 
```

- refer to the following link for the worked example as a bookdown (locally hosted): http://localhost:8787/files/projects/in_class_exercises/using_geometadb/docs/index.html

## 2. Bookdown Content

### 2.1 GEO Datatypes
- main public repository we will use: [Gene Expression Omnibus (GEO)](https://www.ncbi.nlm.nih.gov/geo/)
- GSE -- Series: per study, links related samples
- GSM -- Sample: per-sample description and data, corresponds to one platform (GPL)
- GPL -- Platform: array/sequencer description
- GSD -- Dataset: collection of samples from the same platform (GPL)

### 2.2 Setting up `GEOmetadb`
- downloaded the `GEOMetadb.sqlite` SQL database file from the `GEOmetadb` package
- connected the GEO database using the `DBI` and `RSQLite` packages to manipulate it as a table 

### 2.3 Exploring platforms (GPL)
- queried the GEO database for the total number of platforms (25880) and the number of distinct technologies (18)
- majority of platforms are in high-throughput sequencing and in-situ oligonucleotide technologies

```
num_platforms <- dbGetQuery(con, 'select count(*) as n from gpl')
uniq_tech <- dbGetQuery(con, 'select distinct technology from gpl')
num_uniq_tech <- dbGetQuery(con, 'select technology, count(*) as Num_Platforms from gpl group by technology')
```

- restricted to platforms applicable to all species versus humans; number of platforms available for main technologies are vastly dominated by other species

### 2.4 Finding Datasets of Interest

- queried for datasets using the high-throughput sequencing technology (RNA-seq) in humans from the last four years (2024)
- further refined to include `ovarian` in the title, require a counts-like supplementary file, and minimum of six samples
- concluded with seven prospective projects

```
sql <- paste(
  "SELECT DISTINCT gse.title, gse.gse, gpl.title, gse.submission_date, gse.supplementary_file",
  "FROM gse JOIN gse_gpl ON gse_gpl.gse = gse.gse",
  "JOIN gpl ON gse_gpl.gpl = gpl.gpl",
  "WHERE gse.submission_date > '2022-01-01' AND",
  "gse.title LIKE '%ovarian%' AND",
  "gpl.organism LIKE '%Homo sapiens%' AND",
  "gpl.technology LIKE '%high-throughput sequencing%'",
  "ORDER BY gse.submission_date DESC"
)
```

### 2.5 Exercises
- completed the exercises directly in the `07-exercises.Rmd` filea
- verified metadata on the browser version of GEO 

#### 2.5.1 Dataset 1 - GSE201427
- **Description:** 
- **Technology:** high-throughput sequencing
- **Platform:** Illumina HiSeq 4000
- **Model:** Homo sapiens
- **Samples:** 8 samples; 5 control; 3 disease

```
sql <- paste("SELECT * FROM gse WHERE gse.gse = 'GSE201427'")
(rs <- dbGetQuery(con, sql))
```

#### 2.5.2 Dataset 2 - GSE166530
- **Description:** 
- **Technology:** high-throughput sequencing
- **Platform:** Illumina NovaSeq 6000
- **Model:** Homo sapiens
- **Samples:** 41 samples; 5 control; 36 disease

#### 2.5.3 Dataset 3 - GSE201427
- **Description:** 
- **Technology:** 
- **Platform:** 
- **Model:** 
- **Samples:**

#### 2.5.4 Dataset 4 - GSE201427
- **Description:** 
- **Technology:** 
- **Platform:** 
- **Model:** 
- **Samples:**

#### 2.5.5 Dataset 5 - GSE201427
- **Technology:** 
- **Platform:** 
- **Model:** 
- **Samples:**

# Results

# Conclusions

# Outlook

# References