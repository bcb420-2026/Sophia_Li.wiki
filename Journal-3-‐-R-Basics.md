# Objective

Prepare for the BCB420H1 Quiz 1 by working through the second module of the provided preparatory material: [R Basics](https://bcb420-2026.github.io/General_course_prep/).

# Duration

**Estimate:** 2.0 h; **Actual:** 2.5 h; **Date Start:** 2026-01-12; **Date End:** 2026-01-12

# Notes

The following sections are organized to follow the existing subsections in the course wiki. The notes taken are not comprehensive and reflects what the author deems is most important and relevant for their existing working knowledge of each section topic.

## 1. Installing R

### 1.1 Docker
- use R and RStudio in Docker to create containers: consistent, reproducible, and decoupled environments
- use the BCB420H1 Winter 2026 Docker image for all coursework to ensure submissions run without error
- **Container:** instance of an image, self-contained running system; many-to-one relationship with images
- **Image:** blueprint of a container, built from a Dockerfile
- **Volumes:** maps container drive to a host system drive to facilitate data persistence
- follow instructions in [Journal 1 - Docker Set-up](https://github.com/bcb420-2026/Sophia_Li/wiki/Journal-1-%E2%80%90-Docker-Set%E2%80%90up) for detailed procedure based on this section

### 1.2 Package Installation
- use the `package::function()` idiom wherever reasonable
- install packages only if required by their asserting against their Namespace:
```r
if (!requireNamespace("package_name", quietly = TRUE)) {
    install.packages("package_name")
}
```

## 2. Setting up R

### 2.1 Working Directory
- created a course folder on my local device at `/Users/sophiali/Desktop/BCB420`

## 3. Console, Scripts, and Notebooks

## 4. Help with R

## 5. Basic R Syntax

## 6. Scalars and Vectors

## 7. DataFrames

## 8. Lists

## 9. Subsetting and Filtering

## 10. Control Structures

## 11. Functions

## 12. Plots

## 13. Coding Style

# Conclusions

# References