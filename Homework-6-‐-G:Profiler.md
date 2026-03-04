# Overview

Work through the in-class exercise G:Profiler.

# Duration

**Estimated:** 0.5h; **Actual:** 0.5h; **Date Start:** 2026-03-03; **Date End:** 2026-03-3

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

3. **How many genes from our query are found in the above gene sets?**

4. **Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**

5. **Which of the 4 ovarian cancer expression subtypes do you think this list represents?**

6. **Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?**

# Resources
- https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt
- https://baderlab.github.io/CBW_Pathways_2024/gprofiler-lab.html#gprofiler-lab