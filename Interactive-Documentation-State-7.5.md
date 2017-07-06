# Serial Interval Data

[<-- Click here to go back a step](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation-State-6.2)

## What you should see

![State 7.5](https://github.com/jstockwin/TransmissibilityEstimator/wiki/images/State7.5.png)

## Input Documentation

### Choose serialIntervalData file to upload
A vector of probabilities giving the discrete distribution of the serial interval, starting with the probability that the serial interval is zero (which must be 0), then the probability the serial interval is one, and so on.

Choose a file to upload from your computer containing serial interval data. Accepted file types are comma-separated values (csv), tab-separated values (tsv), and plain text (txt) files. Please [click here](https://github.com/jstockwin/EpiEstimApp/wiki/Uploading-your-own-data#serial-interval-data-sample) for a description of what your file should contain.

If your file has headers (i.e. the first row is not raw data), ensure you tick the `header` option.

You should fill in the correct separator and quote for your file.
`1, 2, 3, 4` has a comma as a separator and no quote, whereas `"1";"2";"3";"4"` has a semicolon as a separator and uses double quotes.

## What Next?

Once you've filled in all your inputs as described above, click "Go" in the app.

[<-- Click here to go back a step](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation-State-6.2)
