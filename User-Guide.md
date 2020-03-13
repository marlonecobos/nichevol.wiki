<img src="https://github.com/marlonecobos/nichevol/blob/master/wiki_files/nichevol_logo.png" width="200" height="230">

Marlon E. Cobos, Hannah L. Owens, and A. Townsend Peterson

<hr>

  - [Getting started](#getting-started)
      - [Preparing your data](#preparing-your-data)
      - [Setting a directory](#setting-a-directory)
      - [Installing the package](#installing-the-package)
  - [A complete example](#a-complete-example)
      - [Loading the package](#loading-the-package)
      - [Exploring your data](#exploring-your-data)

<hr>

## Getting started

### Preparing your data
Some of the main functions of **nichevol** use data that need to be loaded from a local directory and others produce results that need to be written in a local directory. Loading data from a local directory and writing the results outside the R environment helps to avoid problems related to RAM limitations. The figure below shows how the directory needs to be structured when working on a project considering multiple variables and species.

<br>

<img src="https://github.com/marlonecobos/nichevol/blob/master/wiki_files/data_structure.png" width="2000" height="200">
<p class="caption">
Figure 1. Suggested structure of data in a working directory for starting analyses, when more than one environmental variable needs to be considered. An example of how each file should look like is presented.
</p>

### Setting a directory
The code below helps to set a working directory before starting analyses:

``` r
directory <- "DRIVE:/YOUR/DIRECTORY" # change the characters accordingly
setwd(directory) 
```

<br>

### Installing the package

#### Stable version
The stable version of **nichevol** is in CRAN and it can be installed using the code below:

``` r
install.packages("nichevol")
```


#### Latest version
The most recent version of **nichevol** is available at a GitHub repository and can be installed using the code below. Please, have in mind that updates will be done on this version continuously, which may introduce problems and instabilities.

Note: Try the code below first… If you have any problem during the installation, restart your R session, close other sessions you may have open, and try again. If during the installation you are asked to update packages, please do it. If any of the packages gives an error, please install it alone using `install.packages()`, then try re-installing **nichevol** again. Also, it may be a good idea to update R and RStudio (if you are using it).

``` r
# Installing and loading packages
if (!require(devtools)) {
    install.packages("devtools")
}
if (!require(nichevol)) {
    devtools::install_github("marlonecobos/nichevol")
}
```

<br>

## An example using one variable
### Loading the package

Once **nichevol** is installed you can load the package with the following line.

``` r
library(nichevol)
```

<br>

### Exploring your data

Knowing how your data looks like is an important first step before running further analyses.

First, let's see some descriptive statistics of environmental values in the accessible areas and in the species occurrences. 

``` r
# learn how to use the next function
help(stats_evals)

# now calculations
stats <- stats_evals()
```

Now, let's produce a graphical representation of how environmental values in the accessible areas and in the species occurrences.  

``` r
# learn how to use the next function
help(hist_evalues)

# now calculations
stats <- hist_evalues()
```
