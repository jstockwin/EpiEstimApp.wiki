# Serial Interval Data

[<-- Click here to go back a step](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation-State-7.2)

## What you should see

![State 8.3](https://github.com/jstockwin/TransmissibilityEstimator/wiki/images/State8.3.jpg)

## Input Documentation

### Choose serialIntervalData file to upload
Choose a `.csv` file to upload from your computer containing serial interval data. Please [click here](https://github.com/jstockwin/EpiEstimApp/wiki/Uploading-your-own-data#serial-interval-data-sample) for a description of what your file should contain.

If your file has headers (i.e. the first row is not raw data), ensure you tick the `header` option.

### Choose n2

A positive integer giving the size of the sample drawn from the posterior distribution of _R_ for each serial interval distribution considered.

### Set a seed

An optional integer used as a seed for the random number generator at the start of the function. Useful to get reproducible results. If the seed is left blank then a random seed will be chosen for you each time you click go, useful to see the variation over different runs.

## What Next?

Once you've filled in all your inputs as described above, click "Go" in the app.

[<-- Click here to go back a step](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation-State-7.2)
