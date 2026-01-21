# Objective

Work through the GEO Exploration homework assignment bookdown.

# Duration

# Procedure
- navigated to my local working directory working directory before referencing the exercise branch
- added the exercise repository as a subdirectory in the current working directory
- initialized a BCB420 docker container session and opened the locally hosted RStudio session at `http://localhost:8787/`

```
cd /Users/sophiali/Desktop/BCB420/Sophia_Li
git remote add external https://github.com/bcb420-2026/Exercise_Finding_Expression_data.git
git subtree add --prefix=in_class_exercises/using_geometadb external main --squash
docker start bcb420-env
```

- set the working directory to `using_geometadb` and rendered the bookdown

```
setwd("~/projects/in_class_exercises/using_geometadb")
bookdown::render_book(".") 
```

- refer to the following link for the worked example as a bookdown: 

# Results

# Conclusions

# Outlook

# References