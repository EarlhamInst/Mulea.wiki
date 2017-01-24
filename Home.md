Welcome to the Mulea wiki!

## Environment Set Up

To develop, build and etc. MulEA on your own computer you have to install some necessary packages. It is also nice to set up some optional one to help you with process of developing and so on. Optional steps are with asterix *.

### Ubuntu (Debian)

* Install R on your machine:  
sudo su  
echo "deb http://www.stats.bris.ac.uk/R/bin/linux/ubuntu precise/" >> /etc/apt/sources.list  
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E084DAB9  
apt-get update  
apt-get install r-base r-base-dev  
apt-get install libatlas3-base  
apt-get install libopenblas-base  
* Install RStudio*:  
Go to https://www.rstudio.com/products/rstudio/download/ and download for example rstudio-1.0.136-amd64.deb  
dpkg -i rstudio-1.0.136-amd64.deb  
* Get sources of MulEA project (Galaxy plug-in, Knowledge DB scripts, R package):  
git clone https://github.com/TGAC/Mulea.git  
* Install all dependencies of MulEA package, you can do it by hands or using this long line of code:  
install.packages(gsub("\\s.*", "", trimws(unlist(strsplit(dcf[, intersect(c("Depends", "Imports", "Suggests"), colnames(read.dcf(file.path("~/repositories/Mulea/Rpackage/", "DESCRIPTION"))))], ","), use.names=FALSE)))[gsub("\\s.*", "", trimws(unlist(strsplit(dcf[, intersect(c("Depends", "Imports", "Suggests"), colnames(read.dcf(file.path("~/repositories/Mulea/Rpackage/", "DESCRIPTION"))))], ","), use.names=FALSE))) != "R"])  
source("https://bioconductor.org/biocLite.R")  
biocLite()  


## Installation

To build MulEA with vignettes you need to follow instructions below:

* download sources by pulling this repo https://github.com/TGAC/Mulea
* open the Mulea.Rproj project in R Studio 
* run installation

install.packages(c("devtools", "roxygen2", "testthat", "knitr", "rmarkdown"))  
devtools::install_github("hadley/devtools", force = TRUE)  
library(devtools)  
devtools::build_vignettes()  

then click Build $ Reload in RStudio under Build tab. After that follow with:  
devtools::build_vignettes()

## to display the vignette

click Build $ Reload in RStudio again and execute the following: 
vignette("MulEA")

