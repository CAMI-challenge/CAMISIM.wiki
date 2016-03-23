MetagenomeSimulationPipeline is a pipeline for the simulation of a metagenome.

This repository contains all the individual steps to simulate metagenomic shotgun samples.

The pipeline is split into two parts, Genome Annotation and Metagenome simulation.
This was done so annotation can be replaced with any tool of choice, as long as the format of the [[meta data file|File-Formats#meta_datatsv]] is kept the same.
Also, the annotation is resource intensive and should be done only once, while the simulation of metagenomes is repeated any number of times, usually.

* [[Genome Annotation|Design-documentation#genome-annotation]]
	1. [[Reference data generation|Design-documentation#reference-data-generation]]
	2. [[Find and extract marker genes|Design-documentation#find-and-extract-marker-genes]]
	3. [[Alignment and clustering|Design-documentation#alignment-and-clustering]]
	4. [[Annotation|Design-documentation#annotation]]

* [[Metagenome simulation|Design-documentation#metagenome-simulation]]
	5. [[Community Design|Design-documentation#community-design]]
		- [[Grouping of genomes|Design-documentation#grouping-of-genomes]]
		- [[Strain Simulation|Design-documentation#strain-simulation]]
		- [[Selection of genomes|Design-documentation#selection-of-genomes]]
		- [[Genome distribution|Design-documentation#distribution-of-genome]]
		- [[Taxonomic Profile|Design-documentation#taxonomic-profile]]
	6. [[Read simulation|Design-documentation#read-simulation]]
	7. [[Assembly to contigs|Design-documentation#assembly-to-contigs-gold-standard-assembly]]
	8. [[Anonymization|Design-documentation#anonymization]]

##Genome Annotation
Annotation of genomes based on marker genes. This step can be skipped if known genomes are to be used for the simulation.

###[[Reference data generation|Silva]]
References based on an extracted alignment of SSU out of a arb-silva database is the basis of the taxonomic classification later.

###[[Find and extract marker genes|Find and extract marker genes]]

Using [Hmmer](http://hmmer.janelia.org/) marker genes are found and copied into a separate file.

###[[Alignment and clustering|Alignment and clustering]]
[Mothur](http://www.mothur.org/) is used to find the best alignment to a [[silva|Silva]] reference alignment of marker genes.  
After that [Mothur](http://www.mothur.org/) calculates the genetic distances between all sequences and creates a clustering based on these distances.

###[[Annotation|Annotation]]
Based on the clustering of marker genes, genomes are taxonomically classified, organised in [otus](https://en.wikipedia.org/wiki/Operational_taxonomic_unit) and put in novelty categories. Their average nucleotide identity to reference genomes is also calculated if possible, using [MUMmer](http://mummer.sourceforge.net/).

##Metagenome simulation
After genomes are annotated, a simulated metagenome can be generated.

###Validation
The format of all sequence files is required to be [fasta](https://en.wikipedia.org/wiki/FASTA_format) formatted and contain nucleotides, not amino acids.
Since fully known genomes are hard to come by, not only '[GATC](https://en.wikipedia.org/wiki/FASTA_format#Sequence_representation)' but ambiguous representations of nucleotides '[RYWSMKHBVDN](https://en.wikipedia.org/wiki/FASTA_format#Sequence_representation)' are also accepted.

###Community Design
To design a community for all samples, abundances are drawn based on a chosen distribution.
Genomes are selected with the goal of diversity.
Also, artificial strains are generated if required.

####[[Grouping of genomes|Grouping-of-genomes]]
It is possible to split genomes into groups and handle those groups individually.

####[[Strain-Simulation|Strain-Simulation]]
In case more genomes are wanted than are available, [[artificial strains|Strain-Simulation]] are generated to compensate.  
For this [sgEvolver](http://darlinglab.org/) by [Aaron Darling](http://darlinglab.org/) is used.

####[[Selection of genomes|Genome Selection]]
After it is known how many genomes are required, genomes are selected.

####[[Distribution of genomes|Distribution of genomes]]
For every genome, including artificial strains, abundances are drawn for every sample.

####Taxonomic Profile
Based on the abundances, files with the [taxonomic profile](https://github.com/bioboxes/rfc/blob/60263f34c57bc4137deeceec4c68a7f9f810f6a5/data-format/profiling.mkd) are made.

###Prepare genomes
A copy of each genome is made and placed into the project folder, but with their description removed.
The description was removed, because they  seem to cause [ART Illumina](http://www.niehs.nih.gov/research/resources/software/biostatistics/art/) to create corrupt [sam](http://genome.sph.umich.edu/wiki/SAM) files.
More importantly, if a sequence name is not unique it is renamed.
A file with a list of all changed sequence names is created and also placed into the folder.

###[[Read simulation|Read simulation]]
Currently only [ART Illumina](http://www.niehs.nih.gov/research/resources/software/biostatistics/art/) is fully implemented.
It creates simulated (pair end) reads based on error profiles and also [sam](https://samtools.github.io/hts-specs/SAMv1.pdf) files.  
The [pIRS](https://code.google.com/p/pirs/) read simulator still requires manual steps and is not fully implemented. [pIRS](https://code.google.com/p/pirs/) requires a configuration file generated dynamically for each genome.
[PBSIM](https://code.google.com/p/pbsim/) generates maf files that need to be converted, in combination with the sequence files, to [sam](http://genome.sph.umich.edu/wiki/SAM) files. Those are created by a script afterwards.

###Assembly to contigs (Gold standard assembly)
A gold standard assembly refers to the ideal assembly of reads.
Since reads are simulated, the position of those reads in relation to the raw sequence is known.
With that the simulated reads can be assembled to flawless contigs.
This is done using [SAMtools](http://www.htslib.org/) and its mpileup parameter on the generated [sam](https://samtools.github.io/hts-specs/SAMv1.pdf)/bam files.

###Anonymization
First all sequences are shuffled using the unix command [shuf](https://en.wikipedia.org/wiki/Shuf).
It has been ensured that paired end reads that belong to another stay together in that process.
The sequences are then labeled with a new name with an increasing index. 