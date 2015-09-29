The distribution will reflect the relative amount of genomes a strain will have in a sample.
A log normal distribution is always used to drawn genome abundances for the first sample.
The [[configuration file|Configuration-File-Options]] of the pipeline has five options that influence the distribution.
**log_mu** is the mean used for a log normal distribution.
**log_sigma** influences the deviation to the mean of a log normal distribution.
**gauss_mu** is the mean used for a log normal distribution.
**gauss_sigma** influences the deviation to the mean of a log normal distribution.
**mode** is only important if more than one sample is simulated.

##Mode
There are four possible options for **mode**:  
'replicates', 'timeseries_normal', 'timeseries_lognormal', 'differential'  

####replicates:
Using the values of the initial log normal distribution as basis, each consecutive sample will have a gauss distribution added to this initial distribution.

####timeseries normal:
Using the distribution of the previous sample, a gauss distribution is added to each consecutive sample.
The initial samples distribution is drawn from a log normal distribution.

####timeseries lognormal:


####differential:

##Extinction
Since the initial values are drawn from log normal, there are many strains with a low abundance.
There is a chance, if a gauss distribution is added, that a strain will have a negative abundance.
This would mean many strains die off over time and the last sample in a time series to have far fewer strains.
This is why extinction is prevented by setting it to a low number close to 0 if a abundance turns negative.
