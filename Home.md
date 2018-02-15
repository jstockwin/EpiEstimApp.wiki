# Welcome to the online documentation for the EpiEstim App!

EpiEstim App can be used to estimate disease transmissibility during an outbreak from incidence time series and information about the serial interval.

COMING SOON! In due course, the link www.epiestim.robin-thompson.co.uk will direct you to an online software interface where you can run EpiEstim App immediately and entirely online. 

Currently, however, it is necessary to download R and launch the application manually - this is very easy to do and can be completed in a few easy steps, which we describe here.

# Getting started

1. Download `R` from http://cran.us.r-project.org

2. In `R`, install `devtools` using the command `install.packages("devtools")`.

3. In `R`, install the app using the command `devtools::install_github("jstockwin/EpiEstimApp")`.

4. In 'R', run EpiEstim App using the command `EpiEstimApp::runEpiEstimApp()`. The app should then open in a web browser automatically, but if this does not happen then look for `Listening on http://127.0.0.1:xxxx` in your R console and open that page in a web browser manually.

# Documentation

For help using EpiEstim App, see our [interactive documentation](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation) pages.  Sample data for use with EpiEstim App can be found with the publication below.

# Reference

The authors request users to cite the original publication when referencing EpiEstim App, the format or results generated from it.

Thompson RN, Stockwin JE, van Gaalen RD, Polonsky JA, et al. An improved tool for estimating serial intervals and time-varying reproduction numbers during infection disease outbreaks. Submitted (2017).

# Issues

If you have any issues, please contact robin.thompson@chch.ox.ac.uk