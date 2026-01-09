# Objective

Demonstrate proficiency with Docker by adding to the course base image.

# Duration

**Estimate:** 1.5 h; **Actual:** 2.0 h; **Date Start:** 2026-01-08; **Date End:** 2026-01-08

# Procedure

The following procedure was performed after installing and initializing the Docker Desktop application as detailed in `Journal - Docker Set-up`.

## 1. Initializing GitHub Repository

- Opened command-line interface session in Terminal and navigated to the designated location on the local device
- Cloned the GitHub repository to the local device to facilitate directly pushing subsequent files using command-line prompts

```
cd /Users/sophiali/Desktop/BCB420
git clone https://github.com/bcb420-2026/Sophia_Li.git
```

## 2. Creating a Docker Image

### 1.1 Creating an Image Directory

- Created a Docker image directory called `hw-image` and navigated inside from the command-line
- Keeping a directory dedicated to image definition keeps the implementation clean

```
cd Sophia_Li
mkdir hw-image
cd hw-image
```

### 1.2 Building the Image

- Created and opened a Dockerfile from the command-line

```
nano Dockerfile
```

- Populated the Dockerfile with the following code; downloads `BiocManager` if needed and the packages `DESeq2`, `enrichplot`, and `pheatmap`
- Installs `BiocManager` if not found in the Namespace before downloading the rest of the packages

```
FROM risserlin/bcb420-base-image:winter2026-arm64

RUN R -e "if (!requireNamespace('BiocManager', quietly = TRUE)) \
            install.packages('BiocManager', repos = 'https://cloud.r-project.org'); \
          BiocManager::install(c('DESeq2', 'enrichplot'), ask = FALSE, update = FALSE); \
          install.packages('pheatmap', repos = 'https://cloud.r-project.org')"    
```

- Built the Docker image from the command-line with the name `hw-image`; took ~30 seconds and outputted progress on command-line
- Using `.` will automatically detect the Dockerfile in the current directory

```
docker build -t bcb420-hw-image .
```

### 1.3 Creating a Container

- Created a container of the newly made image from the command-line
- Defines the current working directory as the host for the standard RStudio path in the container

```
docker run --name bcb420-hw \
  -e PASSWORD=bubbles \
  -v /Users/sophiali/Desktop/BCB420/Sophia_Li/homework:/home/rstudio/homework \
  -p 8787:8787 \
  bcb420-hw-image
``` 

- Used a web-browser to access the locally-hosted RStudio session within the container using the following link:
- Listens to the port specified in the command-line prompt above

```
http://localhost:8787
```

- Logged into the RStudio session with username `rstudio` and password `bubbles`

## 2. R Coding Exercise

### 2.1 Simple Differential Expression Analysis

- Navigated to the `Home/homework/hw-image` directory
- Created an R Notebook called `notebook.Rmd` containing the following contents (reformatted for wiki)

```
set.seed(42)

# Generate a 5 x 10 matrix of random integers between 1-100
m <- matrix(sample(1:100, 50, replace = TRUE), nrow = 5, ncol = 10)

# Set column and row names
colnames(m) <- c("cond1", "cond2", "cond3", "cond4", "cond5", 
                 "ctr1", "ctr2", "ctr3", "ctr4", "ctr5")
rownames(m) <- c("gene1", "gene2", "gene3", "gene4", "gene5")

# Compute fold-change for each gene
cond_mean <- rowMeans(m[, 1:5])
ctrl_mean <- rowMeans(m[, 6:10])

fold_change <- cond_mean / ctrl_mean
```

### 2.2 Pushing to GitHub

- Pushed the Dockerfile and R Markdown file to GitHub using the command-line

```
cd /Users/sophiali/Desktop/BCB420/Sophia_Li/homework/hw-image
git add Dockerfile notebook.Rmd
git commit -m "Added Docker homework files"
git push
```

### 2.3 Terminating Container Session

- Stopped the container session using the command-line

```
docker stop bcb420-hw
```

# Results

- Computed the following fold-change using the code above in the RStudio session:

```
    gene1     gene2     gene3     gene4     gene5 
1.1422414 0.8469388 1.0405904 0.6026936 1.8465909 
```

# Conclusions

- Successfully created a new Docker image and demonstrated a minimal use-case

# Outlook

- I genuinely really dislike Docker but I shall persist

# References
- https://docs.docker.com/get-started/introduction/build-and-push-first-image/