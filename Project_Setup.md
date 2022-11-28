To use this template for your `EpiModel` modelling project, go to the [code
section](https://github.com/EpiModel/EpiModelHIV-Template) of this template,
click the "Use this template" green button and select "Create a new repository".

Create the repository as usual and clone it to your computer.

# Assumptions

To simplify the process, we make some assumptions about your setup. Depart from
these only if you know what you are doing.

- You are working with this new repository you created and on your local
  computer. *As we will be using
  [`renv`](https://rstudio.github.io/renv/index.html), you should always start
  `R` from the root of the project and **never** use the `setwd` function. All
  paths will be relative paths from the root of the project.*
- You are using [RStudio / Posit](https://posit.co/downloads/).
- You have a working [Github Personal Access Token](https://github.com/EpiModel/EpiModeling/wiki/Using-git-on-command-line-to-access-Github-respositories#github-personal-access-token)
- You are using the [GitHub Desktop App](https://desktop.github.com/)

## Installing The Dependencies

Upon starting R in this project for the first time, you will see the following
message:

```
Run renv::init() to install the R packages for this project
```

If you have never used `renv` before, you can install it with

```r
install.packages("renv")
```

Then run:

```r
renv::init()
```

Restart the R session.

Finally, open the "R/z-setup_packages.R" script and run its contents. This will
install the packages that are not available on CRAN but live on GitHub
repositories.






