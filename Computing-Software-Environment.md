The CALM model design is not hardware-intensive and can be run on Windows computers where PTV VISUM 2020 is installed. In addition to VISUM, this model requires specific versions of common software kept in a "dependency package". This ensures that the correct version of software is always available in the model directory regardless of software installed elsewhere on the computer.

## Dependencies

The dependency package developed for Southern Oregon Activity-based Model (SOABM) is used here. This includes the following software packages:

- Java JDK 1.8.0_111
- ~~Pandoc~~ _(SOABM visualizer requirement, but not used in CALM)_
- Python 2.7.3
- Python 3.7.4
- R 3.4.1

## Additional Software
**7-zip** is required to be installed in order to generate ZMX matrix files for the University model.

## Additional R packages

CALM uses Open Matrix (OMX) format to exchange matrix data between VISUM and R. An OMX API for R is included in `template/rcode/OMX/omxapi.R` but also requires the [rhdf5](https://bioconductor.org/packages/release/bioc/html/rhdf5.html) package for R. This package is included in the R library in the dependency package.

## RData Files

R version 3.4.1 is an older version than what may be installed for general use. It is important to note that this version of R reads and writes an older format of RData files. R 3.5 and newer versions can read this older format, but do not write in this format by default. Therefore, modifying RData files in a newer version of R can cause errors if these are meant to be read in R 3.4.1.

A workaround, if necessary, is to point RStudio to R 3.4.1 by clicking on **Tools > Global Options** in the top toolbar. Then click **Change** next to the R Version setting. In the dialog box, click the radio button for **Choose a specific version of R**, then click **Browse** and look for the dependencies folder. Select the R 3.4.1 folder.
