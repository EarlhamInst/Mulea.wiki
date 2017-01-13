Welcome to the Mulea wiki!

## Installation

To build MulEA with vignettes you need to follow instructions below:
install.packages(c("devtools", "roxygen2", "testthat", "knitr", "rmarkdown"))
devtools::install_github("hadley/devtools", force = TRUE)
library(devtools)
devtools::build_vignettes()

then click Build $ Reload in RStudio under Build tab. After that follow with:
devtools::build_vignettes()

## to display the vignette

click Build $ Reload in RStudio again and execute the following :
vignette("MulEA")

