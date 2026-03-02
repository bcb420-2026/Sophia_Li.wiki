# Objective
Complete the Annotation sources journal entry assignment.

# Duration

**Estimate:** 0.5 h; **Actual:** 0.5 h; **Date Start:** 2026-02-23; **Date End:** 2026-02-23

# Procedure

**1. What sort of data is it? What sort of information does it offer us?**

The [Human Phenotype Ontology (HPO)](https://hpo.jax.org/) is a standardized, curated ontology that annotates human genes with phenotypic abnormalities. It organizes human phenotypes in a hierarchical structure, allowing genes to be linked to specific traits or clinical features. This includes disease-related phenotypes or clinical features. These annotations help researchers and clinicians perform genotype-phenotype analyses, prioritize candidate genes in rare disease studies, and integrate clinical and genomic data. Currently, the HPO contains over 18000 terms arranged in a directed acyclic graph.

**2. When and where was it published? Was it published?**

The HPO was initially developed and published in _The American Journal of Human Genetics_ by Peter N Robinson and Sebastian Köhler at the Charité University Hospital in Berlin, Germany in 2008 [(Köhler et al, 2008)](https://www.cell.com/ajhg/fulltext/S0002-9297(08)00535-1?_returnURL=https%3A%2F%2Flinkinghub.elsevier.com%2Fretrieve%2Fpii%2FS0002929708005351%3Fshowall%3Dtrue). It is continuously updated and described in multiple database-focused publications, including _Nucleic Acids Research_ database issues. The ontology and gene-phenotype annotations are regularly documented online at the [HPO website](https://hpo.jax.org/).

**3. Is this annotation set updated regularly or is it a static source?**

Yes, the HPO is actively maintained. Updates include new phenotype terms, revised definitions, and additional gene-phenotype annotations. Releases occur frequently, and both the ontology and annotation files are versioned and downloadable.

**4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)**

The data can be accessed directly from the [HPO website](https://hpo.jax.org/). The project also maintains a [GitHub Repository](https://github.com/obophenotype/human-phenotype-ontology) for the ontology and annotations. The most recent release is from [2024](https://doi.org/10.1093/nar/gkad1005).

**5. How is the data formatted and released? Does it exist in some sort of standard file format?**

Ontology files, annotation files, and version history are available for direct download. The ontology itself is provided in OBO, OWL, and JSON formats. Annotations linking genes to phenotypes are provided in tab-delimited text files that include gene IDs, HPO term IDs, and evidence codes. The files are designed to be machine-readable and compatible with standard bioinformatics pipelines.

**6. What identifiers are associated with these annotations?**

HPO annotations link genes to phenotypes using multiple standardized identifiers:
- **HPO Term IDs:** Each phenotype is assigned a unique identifier in the format `HP:######` (e.g. HP:0001250 for seizures). These are stable across releases and reference specific phenotypic traits. 
- **Gene Identifiers:** Gene-level annotations are associated with standard gene identifiers, such as HGNC symbols and IDs, Entrez Gene IDs, and Ensembl Gene IDs. The identifier used depends on the source and is mapped accordingly.

# Results
- successfully completed the journal entry on HPO

# Resources
- https://hpo.jax.org/
- https://www.cell.com/ajhg/fulltext/S0002-9297(08)00535-1?_returnURL=https%3A%2F%2Flinkinghub.elsevier.com%2Fretrieve%2Fpii%2FS0002929708005351%3Fshowall%3Dtrue
- https://doi.org/10.1093/nar/gkad1005
- https://github.com/obophenotype/human-phenotype-ontology
