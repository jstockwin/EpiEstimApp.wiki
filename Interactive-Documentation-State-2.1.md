# Incidence Data

[<-- Click here to go back a step](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation-State-1.1)

## What you should see

![State 3.1](https://github.com/jstockwin/TransmissibilityEstimator/wiki/images/State2.1.png)

## Input Documentation

### Choose incidence data file to upload
Choose a file to upload from your computer containing incidence data. Accepted file types are comma-separated values (csv), tab-separated values (tsv), and plain text (txt) files. Please [click here](https://github.com/jstockwin/EpiEstimApp/wiki/Uploading-your-own-data#incidence-data) for a description of what your file should contain.

If your file has headers (i.e. the first row is not raw data), ensure you tick the `header` option.

You should fill in the correct separator and quote for your file.
`1, 2, 3, 4` has a comma as a separator and no quote, whereas `"1";"2";"3";"4"` has a semicolon as a separator and uses double quotes.

### Choose the width of the sliding time window for R estimation
Choose a width for the windows over which the reproduction number, R, will be estimated. From time `2` up to the final time in the incidence data, we estimate R over windows of this width. The estimate of R takes the form of a gamma distribution.

### Choose the prior for the mean
A positive number, namely the mean value of R in the prior (gamma) distribution.

### Choose the prior for the standard deviation
A positive number, namely the standard deviation of R in the prior (gamma) distribution.

## What Next?

Once you've filled in all your inputs as described above, click "Next" in the app, and also [click here](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation-State-3.1) to move to the next page of the interactive documentation.

[<-- Click here to go back a step](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation-State-1.1)