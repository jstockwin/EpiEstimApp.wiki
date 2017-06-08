# Serial Interval Data

[<-- Click here to go back a step](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation-State-8.2)

## What you should see

![State 9.1](https://github.com/jstockwin/TransmissibilityEstimator/wiki/images/State9.1.png)

## Input Documentation

### Choose your serial interval distribution

The parametric distribution to use when estimating the serial interval from data on dates of symptoms of pairs of infector/infected individuals.

### Choose the posterior sample size (n1)

A positive integer giving the size of the sample of SI distributions to be drawn.

### Choose the number of iterations used as MCMC burnin
A positive integer giving the burinin used in the MCMC when estimating the serial interval distribution.

### Choose MCMC thin parameter
A positive integer corresponding to the thinning parameter. The MCMC Will be run for `burnin+n1*thin` iterations and then 1 in `thin` iterations will be recorded, after the burnin phase, leaving a sample size of `n1`.

### Choose n2
The posterior sample size to be drawn for R for each SI distribution sampled

### Set a seed (for MCMC)

An optional integer used as a seed for the random number generator inside MCMC. Useful to get reproducible results. 

## What Next?

Once you've filled in all your inputs as described above, click "Go" in the app.

[<-- Click here to go back a step](https://github.com/jstockwin/TransmissibilityEstimator/wiki/Interactive-Documentation-State-8.2)
