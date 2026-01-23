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

- refer to the following link for the worked example as a bookdown: 

## 2. Bookdown Content

### 2.1 Chapter 2
- main public repository we will use: [Gene Expression Omnibus (GEO)](https://www.ncbi.nlm.nih.gov/geo/)
- GSE -- Series: per study, links related samples
- GSM -- Sample: per-sample description and data, corresponds to one platform (GPL)
- GPL -- Platform: array/sequencer description
- GSD -- Dataset: collection of samples from the same platform (GPL)

### 2.2 Chapter 3 - Setting up `GEOmetadb`

# Results

# Conclusions

# Outlook

# References