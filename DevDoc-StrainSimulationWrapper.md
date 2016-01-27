Generates additional substrain-level diversity around a genome.
#Class GenomeOrganizer
Calculates how many strains of genomes are to be made.
##Input
* Maximum number of genomes, real genomes + simulated ones.
* Number of real genomes

##Output
* List of strain amounts that in sum equals 'Maximum number of genomes'

#Class StrainSimulationWrapper
Wrapper for 'sgEvolver', to simulate strains.
##Input
* executable_sim: filepath to 'simujobrun.pl'
* directory_template: directory with 'simujobparams.pm', 'template.tree'
* filename_prefix, prefix each simulated genome file will have.
* metadata table, so simulated strains can be added.
* amount of strains for each genome
* dictionary of genome id to file path of genome
* dictionary of genome id to file path of gene annotation

##Output
* Added entries to metadata table
* Added entries to dictionary of genome id to file path of genome
* Silulated strain genome files

##Notes
The amount of strains each genome id will have is assigned consecutively, since the list of genome id is assumed to be random to begin with.