# Objective

Prepare for the BCB420H1 Quiz 1 by working through the third module of the provide preparatory material: [Bioinformatics Basics](https://bcb420-2026.github.io/Bioinfo_Basics/).

# Duration

**Estimate:** 2.0h; **Actual:** 2.0h; **Date Start:** 2026-01-13; **Date End:** 2026-01-15

# Notes

The following sections are organized to follow the existing subsections in the course wiki. The notes taken are not comprehensive and reflects what the author deems is most important and relevant for their existing working knowledge of each section topic.

## 1. Abstractions
- abstracting biology means to create concepts which map to biological entities that can be represented in a computer
- define fundamental and essential components upon which formulas and algorithms can be assigned to their representations
- minimally, we must define the ontology: a set of terms from a controlled vocabulary and a set of relationships between them
    - numerically controlled vocabulary uses numbers, synonym constrained vocabulary uses string representations
- in other words, define a representation of the biological entity upon which we can define a theoretical domain
- for example: a directed graph as an abstraction for protein-protein interactions

## 2. Storing Data
- spreadsheets/excel should never be used for statistics: complex queries need programming, poor scaling
- natively save data objects in R using `save()` and `load()` or connect to an SQL database

## 3. Databases
- database systems encompass components to store, update, and retrieve information

## 4. NCBI Data Services
- the National Center for Biotechnology Information (NCBI) database is the largest provider for genomics and molecular biology
- **Entrez system:** search interface composed of `BioProject`, `BioSample`, `Gene`, `Geo Datasets`, `Protein`, etc.
    - use boolean operators (AND, OR, NOT) to generate precise queries
    - use wild cards (*) to represent any character and allow the search to match it to anything
    - use filters to restrict to specific fields
- protein identifiers: RefSeq ID and UniProt ID

# Conclusions
- a lot of the material covered in this section is more practically referenced during research work
- NCBI will likely be our main data source

# References
- https://bcb420-2026.github.io/Bioinfo_Basics/