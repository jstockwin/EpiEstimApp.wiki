# Serial Interval Data

[<-- Click here to go back a step](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation-State-6.2)

## What you should see

![State 7.3](https://github.com/jstockwin/TransmissibilityEstimator/wiki/images/State7.3.png)

## Input Documentation

### n1
A positive integer giving the size of the samples of the SI distributions to be drawn.
### n2
A positive integer giving the size of the sample drawn from the posterior distribution of _R_ for each serial interval distribution considered. 
### Mean.SI, Std.Mean.SI, Min.Mean.SI and Max.Mean.SI
The mean, standard deviation, lower bound and upper bound respectively of the distribution from which mean serial intervals are drawn. The mean of the serial interval is drawn from a truncated normal distribution with these parameters.
### Std.SI, Std.Std.SI, Min.Std.SI and Max.Std.SI
The mean, standard deviation, lower bound and upper bound respectively of the distribution from which standard deviation of the serial intervals are drawn. The standard deviation of the serial interval is drawn from a truncated normal distribution with these parameters.

### Set a seed

An optional integer used as a seed for the random number generator at the start of the function. Useful to get reproducible results. If the seed is left blank then a random seed will be chosen for you each time you click go, useful to see the variation over different runs.

## What Next?

Once you've filled in all your inputs as described above, click "Go" in the app.

[<-- Click here to go back a step](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation-State-6.2)
