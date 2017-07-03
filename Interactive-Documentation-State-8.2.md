# Serial Interval Data

[<-- Click here to go back a step](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation-State-7.2)

## What you should see

![State 8.2](https://github.com/jstockwin/TransmissibilityEstimator/wiki/images/State8.2.png)

## Input Documentation

### Choose serialIntervalData file to upload
The data on dates of symptoms of pairs of infector/infected individuals to be used to estimate the serial interval distribution.

Choose a file to upload from your computer containing serial interval data. Accepted file types are comma-separated values (csv), tab-separated values (tsv), and plain text (txt) files. Please [click here](https://github.com/jstockwin/EpiEstimApp/wiki/Uploading-your-own-data#serial-interval-data-raw) for a description of what your file should contain.

If your file has headers (i.e. the first row is not raw data), ensure you tick the `header` option.

You should fill in the correct separator and quote for your file.
`1, 2, 3, 4` has a comma as a separator and no quote, whereas `"1";"2";"3";"4"` has a semicolon as a separator and uses double quotes.

### Set a seed

An optional integer used as a seed for the random number generator at the start of the function. Useful to get reproducible results. 

## What Next?

Once you've filled in all your inputs as described above, click "Next" in the app, and also [click here](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation-State-9.1) to move to the next page of the interactive documentation.

[<-- Click here to go back a step](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation-State-7.2)
