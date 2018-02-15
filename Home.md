# Welcome to the online documentation for the EpiEstim App!

COMING SOON! In due course, the link www.epiestim.robin-thompson.co.uk will direct you to an online software interface where you can run EpiEstim App immediately and entirely online. 

Currently, however, it is necessary to download R and launch the application manually - however this is very easy to do and can be completed in a few easy steps, which we describe here!

Please see the relevant sections below. Please note, we recommend that you collapse GitHub's automatic "Pages" sidebar on the right, and instead use our own sidebar to navigate through the wiki - there are a lot of pages that do not deserve to be in the navigation list!

# About EpiEstimApp

This application estimates disease transmissibility from incidence time series and time-censored serial interval data. Our plan is to host the application online so it can be used directly without the user requiring `R` software locally. For now, however, the application can be used by downloading `R` from http://cran.us.r-project.org and following the very simple instructions below.

The authors request users to cite the original publication when referencing this tool, the format or results generated from it.

Thompson RN, Stockwin JE, van Gaalen RD, Polonsky JA, et al. EpiEstim 2: An improved tool for estimating serial intervals and time-varying reproduction numbers during infection disease outbreaks. Submitted (2017).

# Installing EpiEstimApp
In `R`, install `devtools` if you have not already done so with `install.packages("devtools")`. After this you can run `devtools::install_github("jstockwin/EpiEstimApp")` to install the app.

# Using EpiEstimApp

Once installed, you can run the app with `EpiEstimApp::runEpiEstimApp()`. It should then open your web browser at the correct web address, but if not look for the `Listening on http://127.0.0.1:xxxx` in your R console and open that page.

See our [interactive documentation](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation) pages.

# Issues

Please log issues in the [issue tracker](https://github.com/jstockwin/TransmissibilityEstimator/issues). The authors will try our best to respond to any queries!