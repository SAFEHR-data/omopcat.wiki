# Developer set up instructions

Make sure you have a [recent version of R](https://cloud.r-project.org/) (>= 4.0.0) installed. The current workflows are being tested on R 4.6.2. 
Though not required, [RStudio](https://www.rstudio.com/products/rstudio/download/) is recommended as an IDE,
as it has good support for R package development and Shiny.

1. Clone this repository

    - Either with `git clone https://github.com/SAFEHR-data/omopcat.git`
    - Or by creating [a new project in RStudio from version control](https://docs.posit.co/ide/user/ide/guide/tools/version-control.html#creating-a-new-project-based-on-a-remote-git-or-subversion-repository)

1. You will also need some packages installed on your OS for the next stage to work. If you don't perform this step the next stage will tell you (gradually) which packages to install, but it will be quicker if you install them ahead of time. The packages you need are as follows:
    - For Ubuntu/Debian: `libcurl4-openssl-dev libfontconfig1-dev libharfbuzz-dev libfribidi-dev libfreetype6-dev libpng-dev libtiff5-dev libjpeg-dev libxml2-dev`

1. Open navigate to `App` directory and open the `omopcat.Rproj` file in Rstudio
1. Install [`{renv}`](https://rstudio.github.io/renv/index.html) and restore the project library by running the following from an R console in the project directory:

    ```r
    install.packages("renv")
    renv::restore()
    ```
1. Configure the "low-frequency statistics masking" feature, by defining a threshold and a replacement value (values below the threshold will be replaced, in the summary statistics), as environment variables.

    When running the app locally in development mode, these variables need to be defined in a `.Renviron` file. To add and edit this file locally, run 

    ```r
    usethis::edit_r_environ("project")
    ```

    and paste the following lines in

    ```
    LOW_FREQUENCY_THRESHOLD=5
    LOW_FREQUENCY_REPLACEMENT=2.5
    ```

1. To preview the app locally, run the following from an R console within the project directory:

    ```r
    golem::run_dev()
    ```

The `dev/02_dev.R` script contains a few helper functions to get you started.

## Install pre-commit

We use the [pre-commit](https://pre-commit.com/) framework to run automated checks before committing code.
To set this up locally, follow the steps below.

1. Make sure you have `pre-commit` installed on your machine, [installation instructions here](https://pre-commit.com/#installation)
1. Install the [`precommit` R package](https://github.com/lorenzwalthert/precommit) from within R with
   ```r
   install.packages("precommit")
   ```
1. Initialise `precommit` in your local repo, from within R
   ```r
   precommit::use_precommit(config_source = "./.pre-commit-config.yaml")
   ```

For more information on the available hooks for R, see the [`precommit` documentation](https://lorenzwalthert.github.io/precommit/articles/precommit.html).


# Updating the `renv` lockfile

Make sure to regularly run `renv::status(dev = TRUE)` to check if your local library and the lockfile
are up to date.

When adding a new dependency, install it in the `renv` library with

```r
renv::install("package_name")
```

and then use it in your code as usual.
`renv` will pick up the new package if it's installed and used in the project.

To update the lockfile, run

```r
renv::snapshot(dev = TRUE)
```

The `dev = TRUE` argument ensures that development dependencies (e.g. those recorded under
`Suggests` in the `DESCRIPTION` file) are also included in the lockfile.


# Coding style

We'll mainly follow the [tidyverse style guide](https://style.tidyverse.org/).
The [`{styler}`](https://styler.r-lib.org/index.html) package can be used to automatically format R code to this style,
by regularly running

```r
styler::style_pkg()
```

within the project directory.
It's also recommended to install [`{lintr}`](https://github.com/r-lib/lintr) and regularly run

```r
lintr::lint_package()
```

(or have it [run automatically in your IDE](https://lintr.r-lib.org/articles/editors.html)).
