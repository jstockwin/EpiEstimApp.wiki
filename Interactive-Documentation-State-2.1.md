# Incidence Data

[<-- Click here to go back a step](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation-State-1.1)

## What you should see

![State 3.1](https://github.com/jstockwin/TransmissibilityEstimator/wiki/images/State2.1.jpg)

## Input Documentation

### Choose incidence data file to upload
Choose a `.csv` file to upload from your computer containing incidence data. Please [click here](https://github.com/jstockwin/EpiEstimApp/wiki/Uploading-your-own-data#incidence-data) for a description of what your file should contain.

If your file has headers (i.e. the first row is not the first entry of the incidence data), ensure you tick the `header` option.

### Choose the width of the sliding time window for _R_ estimation
Choose a width for the windows over which the reproduction number, _R_, will be estimated. From time `2` up to the final time in the incidence data, we estimate _R_ over windows of this width. The estimate of _R_ takes the form of a gamma distribution.

### Choose the prior for the mean value of _R_
A positive number, namely the mean value of _R_ in the prior (gamma) distribution.

### Choose the prior for the standard deviation value of _R_
A positive number, namely the standard deviation of _R_ in the prior (gamma) distribution.

## What Next?

Once you've filled in all your inputs as described above, click "Next" in the app, and also [click here](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation-State-3.1) to move to the next page of the interactive documentation.

[<-- Click here to go back a step](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation-State-1.1)