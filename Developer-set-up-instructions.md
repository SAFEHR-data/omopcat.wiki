# Set up

Make sure you have a [recent version of R](https://cloud.r-project.org/) (>= 4.0.0) installed.
Though not required, [RStudio](https://www.rstudio.com/products/rstudio/download/) is recommended as an IDE,
as it has good support for R package development and Shiny.

1. Clone this repository

    - Either with `git clone git@github.com:SAFEHR-data/omop-data-catalogue.git`
    - Or by creating [a new project in RStudio from version control](https://docs.posit.co/ide/user/ide/guide/tools/version-control.html#creating-a-new-project-based-on-a-remote-git-or-subversion-repository)

1. You will also need some packages installed on your OS for the next stage to work. If you don't perform this step the next stage will tell you (gradually) which packages to install, but it will be quicker if you install them ahead of time. The packages you need are as follows:
    - For Ubuntu/Debian: `libcurl4-openssl-dev libfontconfig1-dev libharfbuzz-dev libfribidi-dev libfreetype6-dev libpng-dev libtiff5-dev libjpeg-dev libxml2-dev`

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