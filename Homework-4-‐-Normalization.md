# Overview

Work through the in-class exercise identifier mapping bookdown.

# Duration

**Estimated: 0.5h; **Actual:** 0.5h; **Date Start:** 2026-03-02; **Date End: 2026-03-02

# Notes

## 1. Setup

- removed the previous in-class exercise's external connection
- added the normalization mapping exercise as an external connection and squashed it as a subtree

```
git remote remove external
git remote add external https://github.com/bcb420-2026/Exercise_data_normalization.git
git subtree add --prefix=in_class_exercises/normalization external main --squash
```

- started a docker session using the BCB420 course image

```
docker run bcb420-env
```

- rendered the bookdown in the locally hosted session and worked through it

```
setwd("/home/rstudio/projects/in_class_exercises/id_mapping")
bookdown::render_book(".")
```

## 2. Bookdown Content

### 2.1 ...

### 2.X Exercises

# Conclusions
- successfully worked through the Normalization in-class exercises