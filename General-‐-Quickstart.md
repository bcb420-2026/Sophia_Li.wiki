# Overview

This page defines a quick-start resource for initializing the working environment for the course. 

# Environment Initialization

## 1. Run Container

```
docker start bcb420-env
```

## 2. Create Container

**Username:** rstudio <br>
**Password Hint:** _Star Wars_

```
docker run --name bcb420-env \
   -e PASSWORD=pswd \
   -v /Users/sophiali/Desktop/BCB420/Sophia_Li:/home/rstudio/projects \
   -p 8787:8787 \
   risserlin/bcb420-base-image:winter2026-arm64
```

## 3. Local Host

```
http://localhost:8787/
```

## 4. Pulling Class Exercise

```
git remote remove external
git remote add external <https::link>
git subtree add --prefix=in_class_exercises/<exercise_name> external main --squash

```
 