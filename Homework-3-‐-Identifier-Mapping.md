# Overview

Work through the in-class exercise identifier mapping bookdown.

# Duration

**Estimate:** 0.5 h; **Actual:** 0.5 h; **Date Start:** 2026-01-27; **Date End:** 2026-01-27

# Notes

## 1. Setup
- added the identifier mapping exercise as an external connection and squashed it as a subtree
- needed to first remove the previous in-class exercise's external connection
- could have set different names, but I want to keep it cleaned

```
git remote remove external
git remote add external https://github.com/bcb420-2026/Exercise_identifier_mapping.git
git subtree add --prefix=in_class_exercises/id_mapping external main --squash
```

- started a docker session using the BCB420 course image as distributed; locally called `bcb420-env` for virtual environment

```
docker run bcb420-env
```

- opened up the locally hosted session and rendered the bookdown

```
setwd("/home/rstudio/projects/in_class_exercises/id_mapping")
bookdown::render_book(".")
```

# Conclusions

# Resources