##Operation system

The pipeline runs only on [UNIX](https://en.wikipedia.org/wiki/Unix).

##Software
The following software is required for the simulation pipeline to run:

####[python 2.7.10](https://www.python.org/)

Python is the programming language most scripts were written in.

#####[Biopython](http://biopython.org/wiki/Main_Page)

Python package used in the Pipeline for reading/writing sequence files.

#####[NumPy](http://www.numpy.org/)

Python package offering methods for scientific computing.

#####[Matplotlib](http://matplotlib.org/)
  
Python package offering methods for plotting graphs.

#####Genome annotation:
####[Hmmer3](http://hmmer.janelia.org/) or [RNAmmer 1.2](http://www.cbs.dtu.dk/cgi-bin/sw_request?rnammer)

RNAmmer is a wrapper using [Hmmer2](http://hmmer.janelia.org/). 
Hmmer uses hidden markov profiles to search marker genes in sequences.

####[Mothur](http://www.mothur.org/)

A multi tool program. Alignment of sequences and clustering.  
Schloss, P.D., et al., Introducing mothur: Open-source, platform-independent, community-supported software for describing and comparing microbial communities. Appl Environ Microbiol, 2009. 75(23):7537-41.

####[MUMmer](http://mummer.sourceforge.net/)

A genome alignment software
  
#####Metagenome simulation:
####[Perl 5](https://www.perl.org/) and the library XML::Simple

Perl 5 is a programming language, used in the script that generates a perfect assembly from bam files.
The perl library XML::Simple can be installed from the unix package 'libxml-simple-perl'

####[ART](http://www.niehs.nih.gov/research/resources/software/biostatistics/art/)

ART is a set of simulation tools to generate synthetic next-generation sequencing reads.  
ART_Illumina (2008-2015) (Weichun Huang at whduke@gmail.com).

####[SAMtools 1.0](http://www.htslib.org/)

Microbial ecology software.

##Hardware

The simulation will be conducted primarily in the temporary folder declared in the [[configuration file|Configuration-File-Options]] or system tmp location by default.
The results will then be moved to the output directory. Be sure to have enough space at both locations.
Required hard drive space and RAM can vary a lot. Very small simulations can be run on a laptop with 4GB RAM, while realistic simulations of several hundred genomes, given a realistic metagenome size, can require several hundreds of gigabyte of both RAM and HD space, the chosen metagenome size being the relevant factor.

##Resources

A database dump of the [NCBI](http://www.ncbi.nlm.nih.gov/guide/taxonomy/) taxonomy is required and can be downloaded from the NCBI [FTP-Server](ftp://ftp.ncbi.nlm.nih.gov/pub/taxonomy/).
Furthermore, the genome annotation requires a modified [[Arb-Silva|Silva]] SSU sequence alignment file.
These resources are required to be set in the [[configuration files|Configuration-File-Options]].

###Genomes
Genomes in [fasta](https://en.wikipedia.org/wiki/FASTA) format to be sampled from are needed.

The pipeline needs three files relevant to these genomes. 

- A file containing, tab separated, a genome identifier and that path to the file of the genome.
- A file containing, tab separated, a genome identifier and that path to the gen annotation of genome.
  This one is uses in case strains are simulated based on a genome

- A [[meta data file|meta-data-file-format] that contains, tab separated and with header, genome identifier, novelty categorization, otu assignment and a taxonomic classification.

###[NCBI taxdump](ftp://ftp.ncbi.nlm.nih.gov/pub/taxonomy/)
At a minimum the following files are required: "nodes.dmp", "merged.dmp", "names.dmp"
