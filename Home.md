MetagenomeSimulationPipeline is a pipeline for the simulation of a metagenome.

This repository contains all the individual steps to simulate metagenomic shotgun samples.

##Metagenome simulation
After all meta data of genomes are gathered, the simulated metagenome can be generated.

###Validation
As preparation the format of all sequence files is validated to be [fasta](https://en.wikipedia.org/wiki/FASTA_format) formatted and contain nucleotides, not amino acids.
Since fully known genomes are hard to come by, not only '[GATC](https://en.wikipedia.org/wiki/FASTA_format#Sequence_representation)' but ambiguous representations of nucleotides '[RYWSMKHBVDN](https://en.wikipedia.org/wiki/FASTA_format#Sequence_representation)' are also accepted.

###Community Design

To design a community for all samples, abundances are drawn based on a chosen distribution.
Strains are selected with the goal of diversity.
Also, artificial strains are generated if required.

####[[Strain-Simulation|Strain-Simulation]]
In case more genomes are wanted than are available, [[artificial strains|Strain-Simulation]] are generated to compensate.

####[[Selection of strains|Strain Selection]]
After it is known how many strains are required, strains are selected.

####[[Distribution of strains|Strain Distribution]]
For every strain, including artificial strains, abundances are drawn for every sample.

####[[Taxonomic Profile|Taxonomic Profile]]

###Prepare genomes
A copy of each genome is made and placed into the project folder, but with their description removed.
The description was removed, because they  seem to cause Art Illumina to create corrupt [sam](http://genome.sph.umich.edu/wiki/SAM) files.
More importantly, if a sequence is not unique it is renamed.
A file with a list of all changed sequences is created and also placed into the folder.

###[[Read simulation|Read simulation]]

###[[Assembly to contigs|Gold standard assembly]]

###[[Anonymization]]
