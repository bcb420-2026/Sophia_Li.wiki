# Objective

Document high-level ideas, observations, experiences, and insights with the course throughout the semester.

# Insights

## 1. Course Organization
- the transition from MediaWiki to GitHub was not comprehensive; significant portions of the material still reference the older platform, which has caused significant confusion among students
- expectations regarding the journal and assignments are unclear: yes, there is a lot of instructional material available, but they lose efficacy when the same instructions are repeated three times but in slightly different ways
- for example: there seems to be an issue with versioning on the course GitHub; the `Insights` section only exists in [this](https://bcb420-2026.github.io/General_course_prep/insights.html) version of the course wiki, but it lacks the rest of the sections; however, [this](https://bcb420-2026.github.io/General_course_prep/) version is missing the `Insights` section but has the rest of the sections
- the wiki material references old marking schemes, syllabus versions, and assignments which makes it hard to determine what should be accurately referenced for this iteration of the course

## 2. Data Backup
- I keep research materials, projects, and data both externally on a USB drive and virtually on GitHub
- I make the personal choice of not backing up my laptop because of this; there are no files that exist on this device that either do not exist on a different device (family has an AirPort Time Capsule)
- otherwise, Time Machine is enabled and configured on this device as a backup

## 3. RNA-Seq Preprocessing
- filtering for lowly expressed genes should be performed strictly before normalization
- filtering should also be before technical outlier removal; may cover signal

## 4. Enrichment Analysis
- applying an `FDR` threshold for non-thresholded gene set analysis (GSEA) is different from thresholding the genes themselves
- applied to the gene sets identified (output), not the differentially expressed genes (input)
- explained this during my presentation; probably should have clarified it was applied to the gene sets
- for presentations, make it clear what the input and output is, and when the threshold is applied

# References