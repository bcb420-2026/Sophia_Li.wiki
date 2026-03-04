# Overview

Work through the in-class exercise G:Profiler.

# Duration

**Estimated:** 0.5h; **Actual:** 0.5h; **Date Start:** 2026-03-03; **Date End:** 2026-03-04

# Notes 

## 1. Setup

- downloaded the gene list as a `.txt` from the assignment/journal entry page; contains 485 genes
- copy-pasted the list of genes to the `g:Profiler` web interface with the following parameters:
    - data sources: Reactome, GO biological processes, Wiki pathways
    - multiple hypothesis testing (significance threshold): Benjamini hochberg
- set user threshold to `FDR < 0.05` to only return significant hits (default)
- running the query returned selection for Ensembl ID with the most GO annotations
- selected the identifier with the most annotations for each instance
- for instances with zero annotations, chose the first option
- successfully ran the query

## 2. Question Answers

1. **What is the top term returned in each data source?**

The top terms returned are _immune system process_ by _GO biological processes_, _immune system_ by _Reactome_, and _allograft rejection_ by _Wiki pathways_. 

2. **How many genes are in each of the above gene sets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)**

There are 2871 genes in _immune system process_, 2085 in _immune system_, and 88 in _allograft rejection_.

3. **How many genes from our query are found in the above gene sets?**

From our query, 292 genes were found in the _immune system process_ gene set, 220 in _immune system_, and 32 in _allograft rejection_.

4. **Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**

Yes, the top terms returned are now _antigen processing and presentation_ by _GO biological processes_, _immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell_ by _Reactome_, and _allograft rejection_ by _Wiki pathways_ (the same).

5. **Which of the 4 ovarian cancer expression subtypes do you think this list represents?**

I think this gene set represents the immunoreactive ovarian cancer expression subtypes, as defined by the TCGA (Koshiyama et al., 2017). The top terms returned by each data source aligns with immune systems and their processes.

6. **Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?**

No, this gene is not found annotated in any of the pathways returned by our query. When querying for just TFEC, it associates with _Transcriptional and post-translational regulation of MITF-M expression and activity_ and _MITF-M regulated melanocyte development_ under _Reactome_.

# Resources
- https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt
- https://baderlab.github.io/CBW_Pathways_2024/gprofiler-lab.html#gprofiler-lab
- https://doi.org/10.3390/diagnostics7010012