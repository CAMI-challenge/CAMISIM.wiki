OVERVIEW:
===========

With this Metagenome-Simulation Pipeline you can create a simulated metagenome dataset out of a
list with genomes. It uses 16S Marker gene comparison to classify these genomes
and predict a novelty category to improve the generation of a simulated community. 
For the community design the program draws from different taxonomic ranks genomes to get a community complexity chosen by the user.
Then the ART readsimulator generates paired-end reads which get anonymized.

This software can generate four types of simulated metagenome samples:
- Individual simulate metagenome sample.  
  Uses a taxonomic profile sampled from a log-normal distribution
- A time series of simulated metagenome samples.  
  Uses a taxonomic profile sampled from a log-normal distribution with Gaussian noise, a normal distribution added to successively generated samples.
- A set of replicate simulated metagenome samples.  
  Uses a taxonomic profile sampled from a log-normal distribution, with Gaussian noise repeatedly added to the original log-normal values.
- Differential abundance metagenome samples.  
  Uses a taxonomic profile sampled from a log-normal distribution.


--------------------------------------------------------------------------------

OUTPUT:
======

The 'genomeannotation.py' script produces taxonomically annotated genomes that are placed into novelty categories.
Fasta formated paired reads files, idealized contig files as simulated metagenome and Bam files to enable reproduction, are produced by the 'metagenomesimulation.py' script.
All files are described [[here|File-Formats#output-1]].

--------------------------------------------------------------------------------

INSTALLATION FROM SOURCE:
=========================

Download the MetagenomeSimulationPipeline from the [github repository](https://github.com/CAMI-challenge/MetagenomeSimulationPipeline) into any directory and then make sure the following [[Dependencies|Dependencies]] are fullfiled.
The MetagenomeSimulationPipeline can be downloaded using git:

    git clone https://github.com/CAMI-challenge/MetagenomeSimulationPipeline

Or downloaded directly from [github](https://github.com/CAMI-challenge/MetagenomeSimulationPipeline)
The pipeline requires the availability of several [[tools|Dependencies#software]], which can be found following the links [[here|Dependencies#software]].
Please make sure that the software is of the required version. Outdated software can easily be the cause of unneeded frustration. In the required [[configuration file|Configuration-File-Options]] the path to the binaries of those tools can be set.

--------------------------------------------------------------------------------

PARAMETERS:
==========

The Pipeline is split into two parts. The annotation of genomes, and the simulation of a metagenome.
* metagenomesimulation.py
* genomeannotation.py

Both require an extensive [[configuration file|Configuration-File-Options]] as first argument. The files are described [[here|Configuration-File-Options]].
All [[command line arguments|Command-line-Arguments]] are described [[here|Command-line-Arguments]].

--------------------------------------------------------------------------------


USAGE:
======

    >> python genomeannotation.py configuration/file/path/gneome_annotation

    >> python metagenomesimulation.py configuration/file/path/metagenome_simulation
 

--------------------------------------------------------------------------------

Basic Concept:
======

The Pipeline connects several steps:  

* [[Genome Annotation|Design-documentation#genome-annotation]]
	1. [[Reference data generation|Design-documentation#reference-data-generation]]
	2. [[Find and extract marker genes|Design-documentation#find-and-extract-marker-genes]]
	3. [[Alignment and clustering|Design-documentation#alignment-and-clustering]]
	4. [[Annotation|Design-documentation#annotation]]

* [[Metagenome simulation|Design-documentation#metagenome-simulation]]
	5. [[Community Design|Design-documentation#community-design]]
		- [[Strain-Simulation|Design-documentation#strain-simulation]]
		- [[Selection of strains|Design-documentation#selection-of-strains]]
		- [[Strain distribution|Design-documentation#distribution-of-strains]]
		- [[Taxonomic Profile|Design-documentation#taxonomic-profile]]
	6. [[Read simulation|Design-documentation#read-simulation]]
	7. [[Assembly to contigs|Design-documentation#assembly-to-contigs-gold-standard-assembly]]
	8. [[Anonymization|Design-documentation#anonymization]]

A description of the individual steps can be found [[here|Design-documentation]].

<!--
(1) CLUSTER OTU & PREDICT TAXONOMY ID: 


Script for extracting 16S rRNA sequences from a set of genomes (new ones and reference genomes),
clustering of 16S sequences by first doing a multiple alignment, and then calculation the distance.
If the marker genes of the unpublished genomes clustered with one or more of the reference genomes, a taxonomic id is assign to them.  
Finally the ani is calculated for those unpublished genomes, that got clustered with reference genomes.

The three stages in short:  
1. Extraction of 16S sequences  
2. Creation of a multiple alignment of 16S sequences, distance matrix calculation and clustering  
3. Classification of genomes based on clustering and novelty prediction.  
4. ANI calculation and novelty prediction.  

OUTPUT:

metafile.csv	A file include tab separated: 	NCBI_ID
						OTU	

--------------------------------------------------------------------------------

(2) SPECIFY NOVELTY CATEGORY: 


Define the taxonomic 'novelty category' for a list of genomes with given NCBI_IDs
(taxon IDs, extracted from the metafile.csv) relative to a list of reference 
strain sequences (extracted from a directory which includes NCBI reference 
sequences named [taxID].[nr].fna). The taxon ID reflects the lowest rank until 
which the genome could be placed in the reference taxonomy, meaning that if the 
rank is above strain level, it is likely new up to the rank below where the taxon 
ID belongs to. The 'novelty_category' specifies the highest taxonomic rank that a
sequenced strain belongs to for which there is no sequenced genome yet in the 
list of reference strain sequences. This can be even a higher rank than one minus 
the rank of the taxon ID, as not all taxa which are known have sequenced genomes 
available. 

OUTPUT:

metafile.csv	A file include tab separated: 	NCBI_ID
						OTU	
						novelty_category

--------------------------------------------------------------------------------

(3) COMMUNITY DESIGN :

This part creates a community for the metagenome. The program set for organisms 
an abundance contributed to the log-normal distribution with parameters mu & sigma. 
It is possible to use different abundance settings:
- Single Run
- time series of simulated metagenome samples(log-normal distribution, with Gaussian 
  noise, added to successively generated samples)
- A set of replicate simulated metagenome samples ( log-normal distribution, with 
  Gaussian noise, repeatedly added to a centroid profile)
- Two differential abundance metagenome samples (using two different abundance profiles)

OUTPUT:

community.csv	A tab separated table with:		NCBI_ID
							sequence_ID
							path
							abundance
							sequence_length


--------------------------------------------------------------------------------

(4) READSIMULATOR:

The program uses the ART readsimulator (art_Illumina Q version) to generate sequence 
read data of Illumina MiSeq sequencer (250bp long paired-end reads, Insert size 
450bp with standard deviation 25%). The coverage is calculate out of the data from 
the COMMUNITY DESIGN step. The user can specify the output size which influence the 
coverage by a factor (higher output size leads to higher coverage).
 
OUTPUT:

- A FASTAQ file for each sequence_ID
- A SAM file for each sequence_ID

--------------------------------------------------------------------------------

(5) ANONYMIZE READS: 

In this step the program read in all the reads included in the fastaQ/SAM-files 
generated by the READSIMLATOR. It sort the reads pairwise and shuffle the pairs.
It also give new names without genome information to the reads and creates a 
mapping file connecting old and new names.

OUTPUT:

Reads			A file contains paired-end reads for the simulated metagenome
 			in FASTAQ format.

mapping.csv		A file for backmapping the anonymized reads to its reference.
-->
--------------------------------------------------------------------------------

TIPS:
=====

not yet

--------------------------------------------------------------------------------



--------------------------------------------------------------------------------

ACKNOWLEDGEMENTS/CONTACT
========================

We acknowledge the work done by the contributors and author(s) of the 
[Mothur](http://www.mothur.org/), 
[Hmmer](http://hmmer.janelia.org/), 
[rna_hmm](http://tools.camera.calit2.net/camera/meta_rna/index.htm),
[ART](http://www.niehs.nih.gov/research/resources/software/biostatistics/art/), 
[MUMmer](http://mummer.sourceforge.net/) 
[sgEvolver](http://darlinglab.org/)
and 
[SAMtools](http://www.htslib.org/) 
projects as well as all the other anonymous contributors.
Please tell us about any errors you encounter, problems with the installation, 
or suggestions how to make the release better.

For any questions, feedback or complaints, contact
CAMI_core@uni-duesseldorf.de