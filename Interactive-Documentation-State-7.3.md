# Serial Interval Data

[<-- Click here to go back a step](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation-State-6.2)

## What you should see

![State 7.3](https://github.com/jstockwin/TransmissibilityEstimator/wiki/images/State7.3.jpg)

## Input Documentation

### n1
A positive integer giving the size of the samples of the SI distributions to be drawn.
### n2
A positive integer giving the size of the sample drawn from the posterior distribution of _R_ for each serial interval distribution considered.
### mean_si, std_mean_si, min_mean_si and max_mean_si
The mean, standard deviation, lower bound and upper bound respectively of the distribution from which mean serial intervals are drawn. The mean of the serial interval is drawn from a truncated normal distribution with these parameters.
### std_si, std_std_si, min_std_si and max_std_si
The mean, standard deviation, lower bound and upper bound respectively of the distribution from which standard deviation of the serial intervals are drawn. The standard deviation of the serial interval is drawn from a truncated normal distribution with these parameters.

### Set a seed

An optional integer used as a seed for the random number generator at the start of the function. Useful to get reproducible results. If the seed is left blank then a random seed will be chosen for you each time you click go, useful to see the variation over different runs.

## What Next?

Once you've filled in all your inputs as described above, click "Go" in the app.

[<-- Click here to go back a step](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation-State-6.2)
