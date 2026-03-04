# Overview

Work through the in-class exercise GSEA.

# Duration

**Estimate:** 0.5 h; **Actual:** 0.5 h; **Date Start:** 2026-03-04; **Date End:** 2026-03-04

# Notes

## 1. Setup
- decided to run `GSEA` from R and docker, as that is what I will use for assignment 2
- created a new docker session using the `risserlin/workshop_base_image` image to avoid downloading the `gsea_jar`
- surprisingly, pulling the docker image took ~5 minutes
- a new file called `GSEA_exercise.R` was created to work in

```
docker pull risserlin/workshop_base_image
docker run -e PASSWORD=changeit \
       -v "$(pwd)":/home/rstudio/projects \
       -p 8787:8787 \ 
       risserlin/workshop_base_image
``` 

- however, ran into an error; the image is incompatible with my M1 MacBook, tried again

```
docker run --name gsea-env \
   --platform linux/amd64 \
   -e PASSWORD=pswd \
   -v /Users/sophiali/Desktop/BCB420/Sophia_Li:/home/rstudio/projects \
   -p 8787:8787 \
   risserlin/workshop_base_image
```

- this started an emulation, inspected the manifest to see of an ARM64 version is available 
- no ARM64 variant is provided, 

```
docker manifest inspect risserlin/workshop_base_image
```

- oops, I just pulled the wrong image; restarted with the correct image
- deleted the previous `gsea-env` container to create the new one

```
docker pull risserlin/workshop_base_image:bioc3_19_R4_4_ARM
docker run --name gsea-env \
   -e PASSWORD=pswd \
   -v /Users/sophiali/Desktop/BCB420/Sophia_Li:/home/rstudio/projects \
   -p 8787:8787 \
   risserlin/workshop_base_image:bioc3_19_R4_4_ARM
```

## 2. Using GSEA

- loaded the required libraries as defined by the provided lecture tutorial

```
#install required R and bioconductor packages
tryCatch(expr = { library("RCurl")}, 
         error = function(e) {  
           install.packages("RCurl")}, 
         finally = library("RCurl"))
```

- downloaded the `gmt` file, modifying the provided tutorial code to simplify

```
setwd("/home/rstudio/projects/in_class_exercises/gsea")

```

- used the following parameters as specified in the tutorial

```
gsea_jar <- "/home/rstudio/GSEA_4.3.3/gsea-cli.sh"
working_dir <- "./data/"
output_dir <- "./generated_data/"
analysis_name <- "mesenchymal_vs_immunoreactive"

rnk_file <- "MesenvsImmuno_RNASeq_ranks.rnk"
rnk_path <- file.path(working_dir, rnk_file)

```

- downloaded the latest `gmt` file; navigated to the URL to update the tutorial's reference to the March 2 file

```
gmt_file <- "Human_GOBP_AllPathways_noPFOCR_no_GO_iea_March_02_2026_symbol.gmt"
dest_gmt_file = file.path(output_dir, "Human_GOBP_AllPathways_noPFOCR_no_GO_iea_March_02_2026_symbol.gmt")
gmt_url <- "https://download.baderlab.org/EM_Genesets/current_release/Human/symbol/"
download.file(
  paste(gmt_url,gmt_file,sep=""),
  destfile=dest_gmt_file
)
```

- used the ranked gene list consisting of 15195 genes comparing mesenchymal versus immunoreactive ovarian cancer subtypes
- note that mesenchymal genes have positive scores and immunoreactive have negative scores
- downloaded the `.rnk` file and placed it in the working directory
- attempted to run the command in the tutorial, but received an error: duplicates were found

```
command <- paste("",gsea_jar,  
                 "GSEAPreRanked -gmx", dest_gmt_file, 
                 "-rnk" ,file.path(working_dir,rnk_file), 
                 "-collapse false -nperm 1000 -scoring_scheme weighted", 
                 "-rpt_label ",analysis_name,
                 "  -plot_top_x 20 -rnd_seed 12345  -set_max 200",  
                 " -set_min 15 -zip_report false ",
                 " -out" ,output_dir, 
                 " > gsea_output.txt",sep=" ")
system(command)
```

- revised the URL to download and retry with the previous `gmt` file as described in the tutorial

```
gmt_file <- "Human_GOBP_AllPathways_noPFOCR_no_GO_iea_September_01_2025_symbol.gmt"
dest_gmt_file = file.path(working_dir, gmt_file)
gmt_url <- "https://download.baderlab.org/EM_Genesets/September_01_2025/Human/symbol/"
```

- reran the command successfully, took ~5 minutes for results to be outputted
- referred to the outputs at `./generated_data/gsea_results`

## 2. Question Answers

**1. Explain the reasons for using each of the above parameters.**

Refer to the following breakdown:

**A. Maximum Gene Set Size:** a maximum size of 200 was used to increase the specificity of the results, avoiding overly broad gene sets

**B. Minimum Gene Set Size:** a minimum size of 15 was used to avoid very small sets from dominating our results 

**C. Gene Set Permutation:** performs 1000 permutations, controls for significance testing and gene set size

**D. Weighted Scoring:** emphasizes extreme rankings

**2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:**

**2.a. What is its pvalue, ES, NES and FDR associated with it.**

**2.b. How many genes in its leading edge?**

**2.c. What is the top gene associated with this geneset.**

For the Mesenchymal sub-type:

```
Top Gene Set: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
Top Gene: FBN1
Leading Edge Contribution: 72% out of 82 genes

p-val = 0.00
ES = 0.80
NES = 2.55
FDR = 0.00
```

For the Immunoreactive sub-type:

```
Top Gene Set: HALLMARK_INTERFERON_ALPHA_RESPONSE
Top Gene: GBF4
Leading Edge Contribution: 56% out of 152 genes

p-val = 0.00
ES = -0.85
NES = -2.93
FDR = 0.00
```

# Conclusions
- successfully ran `GSEA` using R