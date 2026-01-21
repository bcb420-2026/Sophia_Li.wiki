# Overview

This page defines a quick-start resource for initializing the working environment for the course. 

# Environment Initialization

## 1. Create Container

**Username:** rstudio <br>
**Password Hint:** _Star Wars_

```
docker run --name bcb420-env \
   -e PASSWORD=pswd \
   -v /Users/sophiali/Desktop/BCB420/Sophia_Li:/home/rstudio/projects \
   -p 8787:8787 \
   risserlin/bcb420-base-image:winter2026-arm64
```

## 2. Run Container

```
docker start bcb420-env
```

## 3. Local Host

```
http://localhost:8787/
```
 