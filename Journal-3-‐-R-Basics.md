# Objective

Prepare for the BCB420H1 Quiz 1 by working through the second module of the provided preparatory material: [R Basics](https://bcb420-2026.github.io/General_course_prep/).

# Duration

**Estimate:** 2.0 h; **Actual:** 3.5 h; **Date Start:** 2026-01-12; **Date End:** 2026-01-13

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
- created a course folder on my local device at `/Users/sophiali/Desktop/BCB420`
- initialized a local copy of the course GitHub repository to `/Users/sophiali/Desktop/BCB420/Sophia_Li`
- run the container with the volume mapped to the GitHub repository such that it can be later pushed from the local device
- do not save the Workspace to avoid overwriting objects with a corrupt version
- set the working directory, libraries, and constants for preloading in the `.Rprofile` file

## 3. Console, Scripts, and Notebooks
- console directly executes code; useful for quickly running code, bugfixing, and testing
- scripts record code, where lines can be run using `Command + Return` on MacOS
- RNotebooks are the R equivalent to Jupyter Notebooks; merges R Markdown with code snippets

## 4. Help with R
- fetch for help using a function with `help(function_name)` or `?function_name`
- if you don't remember the exact name of the function, try `??approximate_name`
- to find all functions who's name contain the string, use `apropos('name_snippet')`
- add `^` to the start of the string and/or `$` to the end of the string to enforce its location at the beginning or end
    - enforce location at the end with `[0-9]$`
- fetch for help using an operation with `?"operation"`
- negate inclusion with `^` within the string, such as `[^0-9]`, rather than `^[0-9]` which enforces location

## 5. Basic R Syntax

### 5.1 Basic Behaviours
- surrounding an assignment in parentheses both prints and assigns it: `(x <- sample(1:20, 5))` 
- omit indices by negating the sequence, such as `x[-(1:4)]` which omits the first four elements
- filter a vector using a logical statement such as `x[x > y]`
- vectors with named attributes can be directly subset using them, such as `x["Mean"]` which fetches the scalar value
- manually adding a value to a vector or a list will automatically fill intermediary indices with `NA`
- chaining logical evaluations must be nested, such as `(a < b) & (b < c)` to evaluate `a < b < c`
- cast a variable to a character vector using `x$var <- as.character(x$var)`
- evaluate element-wise equality with `==` and equality of the full object with `identical()`

### 5.2 Basic Operations
- perform the modulo operation with `%%`
- perform integer division with `%/%`
- return indices upon which a conditional evaluates true using `which()`
    - return indices of a dataframe as `which(is.na(x$var1) | is.na(x$var2))`
    - if extracting the index of the largest value, use `which.max()`
- aggregate across a variable using `aggregate(variable1 ~ variable2, data = x, FUN = mean)
    - group variable1 by variable2 by its mean
- assert existence with `%in%`

### 5.3 Basic Functions
- generate a sequence using `seq(from = x, to = y, by = z)` or `seq(from = x, to = y, length.out = z)`
- sample _x_ items from a list or range _y_ using `sample(y, x)` (generate random items) 
- fetch the first _n_ elements from a vector or list _y_ using `head(y, x)`
- fetch the last _x_ elements from a vector or list _y_ using `tail(y, x)`
- report basic statistics of a vector using `summary(x)`
- fetch or set the dimensions of an object using `dim(x)`, `nrow(x)`, or `ncol(x)`
- print a string concatenated with a variable using `paste("text", x)`
- perform multiple assignments of the same variable using `x <- y <- 10`
- count the number of characters in a string with `nchar("string")`
- count the length of a vector or list using `length(x)`
- compute quantiles with `quantile(x, probs = desired_quantile)`

## 6. Scalars and Vectors

### 6.1 Type Definitions
- **Scalar:** single values (vectors of length one)
- **Vector:** ordered sequence of scalars, all must be the same data type;  create with `c(x, y, z)` or `c(x:y)`
- **Matrix:** vectors with one or more defined dimensions, all must be the same data type
    - create by defining the dimensions (rows x columns) using `dim(x) <- c(y, z)` 
    - or by binding vectors together using `cbind(x, y)` or `rbind(x, y)`
    - or `matrix(x, nrow = y, ncol = z)`
- **DataFrame:** matrix that allows columns to have different data types
- **List:** collection of items without data type restriction

### 6.2 Data Properties
- type represents the broader identity (numeric) whereas class represents the narrower identity (integer)
    - check data type with `class(x)`
- initializing a vector with different data types will coerce them to the lowest common type (most likely integer or character)

### 6.3 Vectorized Operations
- base operations are vectorized by default and will be performed on every element of the vector
- when in doubt, just call functions directly if its parameterized

## 7. DataFrames

### 7.1 Basic Properties
- rows are samples, columns are variables; both are named, such as `rownames(x)`
- columns can be accessed using their variable name, such as `x$variable`, or indexed by their name, such as `x[, "size"]`
- rows are indexed by their name, such as `x['sample1', ]`
- columns are able to be different data types (unlike vectors and matrices)

### 7.2 Basic Operations
- read tables into a dataframe using `read.table(path = "", sep = "\t", header = TRUE, stringsAsFactors = FALSE)`
- remove and pop rows by negating the index, such as `x[-2, 1]`, and add it back using `rbind(x, y)`
- add a new row by binding a new dataframe instance, such as `rbind(x, data.frame(variable = ""))

## 8. Lists

### 8.1 Basic Properties
- elements are accessed through their index in double square brackets, or by directly referencing the variable name, such as `x[[1]]` or `x$variable`

### 8.2 Basic Operations
- initialize lists with named elements, such as `list(var_a = "", var_b = 0, var_c = TRUE)`
- to fetch all values of a column in nested lists, use `lapply(x, function(y) { return(y$variable) })

## 9. Subsetting and Filtering

### 9.1 Basic Properties
- if indexing by one dimension and multiple exist, to fetch across all other dimensions, indicate a comma placeholder, such as `x[1, ]` or `x[, 1]`

### 9.2 Basic Operations
- single brackets `x[]` extract one or more elements
- double brackets `x[[]]` extracts a single element
- element symbol `x$variable` extracts a single named element
- extract more than one row or column by indexing with a vector, such as `x[c(1, 2), ]`
- including the same index multiple times duplicates it, such as `x[c(1, 2, 1), ]`
- sort an object by a column using `x[order(x$variable), ]`

### 9.3 Filtering
- filter by indexing with a logical statement (boolean vector), such as `x[x$size < 5, ]`
- match substrings and return a vector of indices using `grep("substring", x$variable)`
- subset for rows who's variable matches a substring using `x[grep("substring", x$variable), ]`

## 10. Control Structures

### 10.1 Basic Properties
- **control structures:** conditional structures (if-else, while, etc.)
- assert for any logical statement (all, any, exists, is.___, etc.)
- exit out of a control structure with `break`
- skip an iteration of a control structure with `next`

### 10.2 Basic Operations
- always use `||` and `&&` for `AND` and `OR` in control structures
- assertion with single symbols is vectorized and applied to each element individually
- conditionally assign a value to `x` or `y` using `ifelse(logical_statement, x, y)`
- conditional assignment is vectorized, will apply per element in the logical statement, `ifelse(x > 0, TRUE, FALSE)`
- always use `seq_along()` to sequence over a vector's indices, never range (`:`); edge-case when sequencing over length zero

### 10.3 Execution time
- optimize efficiency by pre-allocating result object sizes or vectorizing when possible
- pre-allocate whole structures with empty values then assign them in a list, rather than growing them dynamically

## 11. Functions
- **S3 Methods:** generic function name applicable to different data types (mean, summary, print, ...)
- **Primatives:** a function compiled in the C programming language for efficiency
- function parameters are copies and do not risk mutating the original object
- define functions as `my_function <- function() { ... }

## 12. Plots

### 12.1 Basic Plots
- `plot(x, y)`: standard scatterplot, hand in vector representing `x` and `y` coordinates of the datapoints
- `hist(x, breaks = y)`: standard histogram, hand in vector and compare distribution of continuous data
- `barplot(x)`: standard boxplot, hand in vector and compare distribution across categories
- `boxplot(x)`: standard boxplot, hand in vector and visualize mean and IQR distribution per sample

### 12.2 Basic Properties
- set fixed plot dimension limits with `xlim = c(x, y)` and `ylim = c(x, y)`
- set axis labels using `xlab = "title"` and `ylab = "title"`
- set plot title using `main = "title"`
- add grid-lines by calling `grid()` after the call to `plot()`
- use `par()` to set plot window parameters such as the background and foreground colour

### 12.3 Colours
- refer to colours with 0-9 for primaries, by their name ("red", "green", "blue", ...), or by hex-triplet
- control colour transparency of data points with the `alpha` parameter
- R has built-in colour palettes such as `rainbow(n)`

## 13. Coding Style
- define global variables at the beginning of the code, in all capitals
- avoid importing full packages with `library(package_name)`, but use `package_name::function()`
- maintain granularity such that all objects that affect each other should be viewable on the same screen
- include headers in script files that state purpose, author, date, and version information
- include function doc-strings that describe purpose, parameters, and return values
- separate operators and arguments (including `!` for negation before a term)
- when asserting for the value of a boolean, explicitly assert for `x == TRUE` rather than implicitly with `x`
- always explicitly have the `else` case, even if its just `;` or `NULL`
- if a function is returning nothing, include `return(invisible(NULL))`
- always end code with an `# [END]` comment

# Conclusions
- adhere strictly to the coding style and efficiency guidelines for R
- there are some niche behaviours with built-in functions I will need to review

# References
- https://bcb420-2026.github.io/R_basics/