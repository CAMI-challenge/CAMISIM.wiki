#Class ReadSimulationWrapper
Generic methods for calculating multiplication factor for abundance.
The coverage of a strain is calculated using this factor times the abundance.
The bigger a sample size, the bigger the coverage.

##Input
* Dictionary of genome id to file path
* Dictionary of genome id to abundance
* Size of sample in base pairs
* Minimum length of a sequence in base pairs


##Output
* Factor that will be multiplied with abundance to get coverage.

#Class ReadSimulationArt
Wrapper using Art Illumina simulator for pair end read simulation.

##Input
* Error profile
* Read length
* Mean fragment size and standard deviation
* Total size of sample
* Sample distribution
* File path of file with genome locations
* Output folder for fastq and sam files

##Output
* fastq and sam files