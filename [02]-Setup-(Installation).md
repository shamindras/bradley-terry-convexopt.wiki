# Basic Setup & Installation

## `Python` Setup

### Installing the `conda` environments

Firstly you need to [install Anaconda](https://www.continuum.io/downloads) on your computer

First fork and then clone the repo locally on your computer. Change directory to the repo folder.

To install the 3 conda environments just use the `Makefile` as shown below.

To create **all 3 environments** use:

```bash
make conda_all
```

Or to install them **individually** you can run the following commands separately

```bash
make conda_prod0
make conda_prod1
```

To confirm that the conda environments have installed correctly you can run the following in the terminal:
```bash
conda info -e
```

You should now see the 3 installed environments listed as required `sklearndev0`, `sklearndev1`, `sklearndev2` and `sklearnprod0`, `sklearnprod1`. 

To **activate** the conda environments simply use conda as usual i.e. `source activate sklearndev2`

### Quick info on each of the conda environments

`sklearnprod0`: This contains the latest conda **production** `scikit-learn` build and is useful for current production testing of `sklearn`

`sklearnprod1`: This contains the latest conda **production** `scikit-learn` build including `jupyter lab` which is important for our prototyping

## `R` Setup

In order to run the `R` code we recommend using the
[RStudio](https://www.rstudio.com/products/rstudio/) editor.

You can the install the required packages as follows by running
the following command in an `R` session:
``` R
req_pkgs <- c("devtools", "tidyverse", "janitor", "here", "rvest", "xml2")
install.packages(pkgs = req_pkgs)
```
