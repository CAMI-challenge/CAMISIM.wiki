Contents
===========

* [[Introduction|User-manual#introduction]]  
* [[Installation|User-manual#installation]]  
	* [[Dependencies|User-manual#dependencies]]
* [[Usage|User-manual#usage]]  
* [[Overview|User-manual#overview]]  
	* [[Taxonomic annotation, OTU inference and novelty category assignment for bacterial and archaeal genomes|User-manual#taxonomic-annotation-otu-inference-and-novelty-category-assignment-for-bacterial-and-archaeal-genomes]]
		1. [[Reference data preparation|User-manual#step-1-reference-data-preparation]]  
		2. [[Finding and extracting marker genes|User-manual#step-2-finding-and-extracting-marker-genes]]  
		3. [[Alignment and clustering|User-manual#step-3-alignment-and-clustering]]  
		4. [[Annotation|User-manual#step-4-annotation]]  
	* [[Metagenome simulation|User-manual#metagenome-simulation]]  
		1. [[Data preprocessing and validation|User-manual#step-1-data-preprocessing-and-validation]]  
		2. [[Community Design|User-manual#step-2-community-design]]  
			- [[Genome selection|User-manual#genome-selection]]  
			- [[Creating the community abundances|User-manual#creating-the-community-abundances]]  
		3. [[Metagenome sample simulation|User-manual#step-3-metagenome-sample-simulation]]  
		4. [[Creation of the gold standards and anonymization|User-manual#step-4-creation-of-the-gold-standards-and-anonymization]]  
* [[Command line Arguments|User-manual#command-line-arguments]]  
* [[Configuration File Options|User-manual#configuration-file-options]]  
	* [[Genome annotation|User-manual#genome-annotation]]  
	* [[Metagenome Simulation|User-manual#metagenome-simulation-1]]  
* [[File Formats|User-manual#file-formats]]  
	* [[Genome annotation|User-manual#genome-annotation-1]]  
	* [[Metagenome Simulation|User-manual#metagenome-simulation-2]]  
* [[References|User-manual#references]]
* [[Acknowledgments/Contact|User-manual#acknowledgmentscontact]]

Introduction
===========
With CAMISIM you can create simulated metagenome data sets out of taxonomic profiles or *de novo* from a list of genomes. If a taxonomic profile is used as input, the output data set is created from the NCBI complete genomes, reflecting the input profile as closely as possible and will contain the same number of samples as the input profile, if not specified otherwise. If the community is desgined *de novo*, a user-defined number of the complete genomes is used for creating a community which maximizes genome novelty as well as phylogenetic spread.

CAMISIM can generate four types of simulated metagenome samples *de novo*:
- Individual simulate metagenome sample.  
  Uses a taxonomic profile sampled from a log-normal distribution
- A time series of simulated metagenome samples.  
  Uses a taxonomic profile sampled from a log-normal distribution with Gaussian noise, a normal distribution added to successively generated samples.
- A set of replicate simulated metagenome samples.  
  Uses a taxonomic profile sampled from a log-normal distribution, with Gaussian noise repeatedly added to the original log-normal values.
- Differential abundance metagenome samples.  
  Uses a taxonomic profile sampled from a log-normal distribution.


### Output:

The output of CAMISIM is the read files in fastq format, a mapping of these reads to the used genomes in BAM format, "gold standards" for assembly (fasta), binning (CAMI format) and profiling (CAMI format).
All files are described [[here|User-manual#File-Formats]].

Installation:
===========
### From Source
Download CAMISIM from the [github repository](https://github.com/CAMI-challenge/MetagenomeSimulationPipeline) into any directory and make sure the following [[Dependencies|Dependencies]] are fullfilled.
The metagenome simulation pipeline can be downloaded using git:

    git clone https://github.com/CAMI-challenge/MetagenomeSimulationPipeline

Please make sure that a software is of the specified version, as outdated (or sadly sometimes too new) software can cause errors. The path to the binaries of those tools can be set in the [[configuration file|Configuration-File-Options]].

### Docker

You can also use Docker image with necessary tools installed:

~~~BASH
docker pull cami/camisim:latest
~~~

Please see [[usage section|User-manual#usage]] for usage instructions.

# Dependencies
## Operation system

The pipeline has only been tested on [UNIX](https://en.wikipedia.org/wiki/Unix) systems and might fail to run on any other systems (and no support for these will be provided).

## Software
The following software is required for the simulation pipeline to run:

#### [python 2.7.10](https://www.python.org/)

Python is the programming language most scripts were written in.

##### [Biopython](http://biopython.org/wiki/Main_Page)

Python package used in the Pipeline for reading/writing sequence files.

##### [BIOM](https://pypi.python.org/pypi/biom-format)

Python package for the handling of BIOM files

##### [NumPy](http://www.numpy.org/)

Python package offering methods for scientific computing.

##### [Matplotlib](http://matplotlib.org/)
  
Python package offering methods for plotting graphs.

##### Genome annotation:
#### [Hmmer3](http://hmmer.janelia.org/) or [RNAmmer 1.2](http://www.cbs.dtu.dk/cgi-bin/sw_request?rnammer)

RNAmmer is a wrapper of [Hmmer2](http://hmmer.janelia.org/). 
Hmmer uses hidden markov profiles to search marker genes in sequences.

#### [Mothur](http://www.mothur.org/)

A multi tool program. Alignment of sequences and clustering.  
Schloss, P.D., et al., Introducing mothur: Open-source, platform-independent, community-supported software for describing and comparing microbial communities. Appl Environ Microbiol, 2009. 75(23):7537-41.

#### [MUMmer](http://mummer.sourceforge.net/)

A genome alignment software
  
#### [Perl 5](https://www.perl.org/) and the library XML::Simple

Perl 5 is a programming language, used in the script that generates a perfect assembly from bam files.
The perl library XML::Simple can be installed from the unix package 'libxml-simple-perl'

#### [ART](http://www.niehs.nih.gov/research/resources/software/biostatistics/art/)

ART is a set of simulation tools to generate synthetic next-generation sequencing reads.  
ART_Illumina (2008-2015) (Weichun Huang at whduke@gmail.com). It is shipped within CAMISIM and does not have to be installed manually.

#### [wgsim](https://github.com/lh3/wgsim)

Read simulator which offers error-free and uniform error rates. wgsim is also shipped within CAMISIM and does not have to be installed manually.

#### [NanoSim](https://github.com/abremges/NanoSim)

Read simulator for the generation of Oxford Nanopore Technologies (ONT) reads. Does not have a random seed in the original version, so cloning and installing the fork by [abremges](https://github.com/abremges) is advised if NanoPore reads should be simulated.

#### [PBsim](https://github.com/pfaucon/PBSIM-PacBio-Simulator)

Read simulator for generating Pacific Biosciences (PacBio) reads. Has to be cloned/installed manually if PacBio reads should be simulated.

#### [SAMtools 1.0](http://www.htslib.org/)

Microbial ecology software.

## Hardware

The simulation will be conducted primarily in the temporary folder declared in the [[configuration file|Configuration-File-Options]] or system tmp location by default.
The results will then be moved to the output directory. Be sure to have enough space at both locations.
Required hard drive space and RAM can vary a lot. Very small simulations can be run on a laptop with 4GB RAM, while realistic simulations of several hundred genomes, given a realistic metagenome size, can easily require several hundreds of gigabyte of both RAM and HD space, the chosen metagenome size being the relevant factor.

## Resources

A database dump of the [NCBI](http://www.ncbi.nlm.nih.gov/guide/taxonomy/) taxonomy is included, current versions can be downloaded from the NCBI [FTP-Server](ftp://ftp.ncbi.nlm.nih.gov/pub/taxonomy/).
Furthermore, genome annotation requires a modified [[Arb-Silva|Silva]] SSU sequence alignment file.
These resources are required to be set in the [[configuration files|Configuration-File-Options]].

### Genomes
If the community design should be performed *de novo*, genomes in [fasta](https://en.wikipedia.org/wiki/FASTA) format to be sampled from are needed. Otherwise they will be downloaded from the NCBI complete genomes.

The *de novo* community design needs three files to run: 

- A file containing, tab separated, a genome identifier and that path to the file of the genome.
- A file containing, tab separated, a genome identifier and that path to the gen annotation of genome.
  This one is uses in case strains are simulated based on a genome

- A [[meta data file|meta-data-file-format] that contains, tab separated and with header, genome identifier, novelty categorization, otu assignment and a taxonomic classification.

### [NCBI taxdump](ftp://ftp.ncbi.nlm.nih.gov/pub/taxonomy/)
At minimum the following files are required: "nodes.dmp", "merged.dmp", "names.dmp"

USAGE:
===========

    >> python metagenome_from_profile.py -p path/to/16Sprofile

    >> python metagenomesimulation.py configuration/metagenome_simulation

    >> python genomeannotation.py configuration/genome_annotation
 
### Docker

You can also use the camisim docker image

Example call:

~~~BASH
docker run -it -v "/path/to/input/directory:/input:rw" -v "/path/to/output/directory:/output:rw"  cami/camisim:latest  metagenome_from_profile.py -p /input/mini.biom -o /output
~~~

where

 * /path/to/input/directory contains a biom file.

 * /path/to/output/directory is the output directory.

**Note!** You can replace the latest tag with any release number listed on the releases [page](https://github.com/CAMI-challenge/CAMISIM/releases).

Overview
===========

The taxonomic annotation pipeline is currently not under development and might be deprecated. The information on this part of the pipeline might not be accurate.

* [[Taxonomic annotation, OTU inference and novelty category assignment for bacterial and archaeal genomes|User-manual#taxonomic-annotation-otu-inference-and-novelty-category-assignment-for-bacterial-and-archaeal-genomes]]
	1. [[Reference data preparation|User-manual#step-1-reference-data-preparation]]
	2. [[Finding and extracting marker genes|User-manual#step-2-finding-and-extracting-marker-genes]]
	3. [[Alignment and clustering|User-manual#step-3-alignment-and-clustering]]
	4. [[Annotation|User-manual#step-4-annotation]]

CAMISIM proceeds in the following four steps:

* [[Metagenome simulation|User-manual#metagenome-simulation]]
	1. [[Data preprocessing and validation|User-manual#step-1-data-preprocessing-and-validation]]
	2. [[Community Design|User-manual#step-2-community-design]]
		- [[Genome selection|User-manual#genome-selection]]
		- [[Creating the community abundances|User-manual#creating-the-community-abundances]]
	3. [[Metagenome sample simulation|User-manual#step-3-metagenome-sample-simulation]]
	4. [[Creation of the gold standards and anonymization|User-manual#step-4-creation-of-the-gold-standards-and-anonymization]]

# Taxonomic annotation, OTU inference and novelty category assignment for bacterial and archaeal genomes

For assignment of OTU membership and taxonomic novelty relative to sequenced genomes (novelty category) all genomes are analysed, as follows.
For newly sequenced genomes without taxonomic IDs assigned, taxonomic annotation is performed using 16S marker genes, as described below.

For each genome sequence, extracted marker genes are aligned (step 2) to a manually prepared reference alignment of 16S marker genes (step 1) and then clustered (step 3). 
The genome is then taxonomically classified based on that clustering and assigned a taxonomic novelty category (step 4). 
This analysis is partly automated with code available at https://github.com/CAMI-challenge/MetagenomeSimulationPipeline. A dockerized version is available at https://hub.docker.com/r/cami/emsep/.

## Step 1. Reference data preparation
This is a manual step.
An alignment of marker genes is required and one as such is available from the [ARB-SILVA](https://www.arb-silva.de/) database ([7](#references)), which is a high quality ribosomal RNA database.
As the focus is on bacteria and archaea, we recommend the N99 SILVA small subunit (SSU) dataset of fully aligned sequences, and the removed all 18S rRNA sequences from it.
The N99 subset of the ARB-SILVA database includes representative sequences that are maximally 99% identical to others, which reduces the calculation burden for compute-intensive applications such as clustering. 
Furthermore, we recommend excluding eukaryotic, artificial and unidentified sequences.

Practical advice:  
While it is possible to search for and use marker genes in reference genomes and use these for classification, it is probably unnecessary and substantially increases calculation time (alignment/clustering).
A silva reference database is likely to already contain the majority of marker genes.

#### _SILVA taxonomy to NCBI taxonomy mapping_  
The ARB-SILVA database offers its own taxonomic classification, along with NCBI taxonomic identifiers.
Their analysis resulted in a small fraction of taxonomic inconsistencies, where distantly related NCBI taxonomic identifiers are assigned to closely related sequences, in conflict with the SILVA taxonomic assignments.

Taxonomic inconsistency example (EMBL classification):  
```
AYZX01115664 classified as "3555", a eukaryote, called Beta vulgaris subsp. vulgaris
DQ257424 classified as "124798", a bacterium called Microbacterium phyllosphaerae.
```
The alignment of the SSU results in a 100% match, in that the DQ257424 is a perfect 1379 long subset of the 1505 long AYZX01115664 SSU.
A conservative classification would end up being 'root'. The silva taxonomy classifies both DQ257424 and AYZX01115664 as Microbacterium.
This is reasonable, since an archae/bacteria origin is suspected.
This is an extreme case that is avoided by removing eukaryote sequences.

For that reason, we recommend a mapping of the taxonomic classification by SILVA to the NCBI taxonomy, as in [2](#references), where the assigned taxon ID is the taxon corresponding to the lowest common ancestor of the two taxonomic paths assigned by SILVA and NCBI, respectively. 
The missing taxon IDs on otherwise consistent taxonomic paths were ignored. 

For example, AB004755 is of the group Escherichia-Shigella in SILVA, specifically of the lineage
```
Bacteria;Proteobacteria;Gammaproteobacteria;Enterobacteriales;Enterobacteriaceae;Escherichia-Shigella;Raoultella planticola
````
The group 'Escherichia-Shigella' is not known in the NCBI taxonomy, but the lineages are otherwise consistent. Therefore the mapping will result in assignment of taxon ID '575', Raoultella planticola.

If there are conflicts between taxonomies, higher level assignments, specifically to the taxon being the lowest common ancestor on the two taxonomic paths, are taken. For example, FJ268997 is assigned to 
```
    Bacteria;Proteobacteria;Gammaproteobacteria;Enterobacteriales;Enterobacteriaceae;Escherichia-Shigella;uncultured Stenotrophomonas sp.
```
in SILVA. This sequence belongs to the 'Xanthomonadales' order in the NCBI taxonomy, which is inconsistent with the rest of the SILVA lineage up to Enterobacteriales. Therefore, assignment to the first consistent NCBI taxon (the lowest common ancestor in both taxonomic paths) will be made, specifically to the class “Gammaproteobacteria”.

Done on the SILVA 119 dataset, the back mapping generated NCBI taxonomic IDs for the following ranks: 
* superkingdom: 938
* phylum: 20770
* class: 22602
* order: 28459
* family: 82789
* genus: 199909
* species: 127507  
In total, 482974 IDs are assigned.

#### _Preparing the reference sequence collection for mothur 6 analysis_  

mothur ([9](#references)) is an open-source, platform-independent, community-supported software for describing and comparing microbial communities.
A distance matrix holding the distances between all pairs of reference sequences is created using the following mothur commands:

1. __unique.seqs__(fasta=\<SILVA alignment file path\>)  
generates a names file that maps identical sequences to a single sequence id;

2. __remove.seqs__(fasta=current, name=current)  
removes any duplicate sequence;

3. __dist.seqs__(cutoff=0.06, processors=\<available processors\>, calc=onegap, countends=F)  
calculates the distance between all reference sequences, so that later on they can be reused when  new genomes are submitted and annotated.
It is recommended, that the pairwise relative distances of all sequences to each other is only saved in the distance matrix for pairs of sequences with no more than 6-8% sequence divergence, to save space (parameter cutoff).
Testing different values, we found that those being higher than 8% required substantially larger amounts of disk space, while for our benchmark data sets (comprising 1,000 sequenced genomes with marker genes found) and newly generated genome collection it was highly unlikely that any new marker gene sequence was less similar than that to a sequence of the reference collection.

Calculating the distances between the reference sequences can take more than a week using ~50 cores.
This process generated a mothur alignment file, a mothur name file, a mothur distances file and a mapping file that maps the sequence IDs to NCBI IDs.

Recommended processing:  
Sequence names should be replaced with short unique ids before using mothur.
Replacing the names drastically reduced the memory and hard drive space requirement.  

## Step 2. Finding and extracting marker genes
This is the first automated step in the [taxonomic annotation pipeline](https://github.com/CAMI-challenge/MetagenomeSimulationPipeline) which is applied to newly sequenced microbial genomes.
Marker genes are detected in the input genome sequences using [HMMER](www.hmmer.org) and extracted based on the found locations within a genome.
'[RNAmmer 1.2](www.cbs.dtu.dk/services/RNAmmer)' using HMMER2.0 ([10,11](#references)) with 16S profiles from 2006 can be used, which we found to be more sensitive than using HMMER 3.0 ([9,10,11](#references)) with a reference collection from 2010.
Both options can be set in the configurations.
A minimum sequence length for further analyses of the identified 16S sequences was set to 900 base pairs, meaning that any shorter sequence was discarded, as highly conserved regions within a marker gene can get very high alignment scores, even for very distant relatives. 
The output of this step is a single FASTA formatted file containing all marker gene sequences. 

## Step 3. Alignment and clustering 
The alignment of the identified marker genes to the SILVA reference sequences (step 1.) is performed with [mothur](http://www.mothur.org/).
Distances are calculated from global pairwise alignments generated with the align-parameter 'gotoh', and the onegap penalty for indel gaps, not counting ends. 
mothur is then used to update the existing distance matrix with the values for the identified marker genes, as outlined above. 
The cutoff is the same as in step 1, which is around 0.06. 
Based on the genetic distance obtained for all marker genes, including the reference genes, an agglomerative clustering using the furthest neighbor algorithm ([12](#references)) is performed using 0.06 as cut-off for cluster determination.

#### mothur commands used internally:  
* __unique.seqs__(fasta={fasta file path with unaligned marker genes}) 
align.seqs(candidate=current, template={aligned silva reference fasta file path}, align=gotoh, flip=t, processors=<processors>)
* __remove.seqs__(accnos={filename}.unique.flip.accnos, fasta=current, name=current)
* __merge.files__(input={filename}.names-<silva referene names file path>, output={filename}.merged.names)
* __merge.files__(input={filename}.pick.names-<silva referene names file path>, output={filename}.merged.names)
* __set.current__(name={filename}.merged.names, column={local copy of silva reference distance file path})  
* __dist.seqs__(oldfasta={aligned silva reference fasta file path}, column=current, cutoff={cutoff}, processors={processors}, calc=onegap, countends=F)
* __set.current__(column={local copy of silva reference distance file path})
* __cluster.split__(cutoff={cutoff}, method={method}, precision={precision}, column={local copy of silva reference distance file path}, name={filename}.merged.names)

The 'merge.files' command is used twice on purpose, since the 'remove.seqs' might or might not execute which cannot be predicted but will will influence the file path of the names file.
If 'remove.seqs' is not executed, then the second merge will fail but commands will continue as intended.
All files are copied to local before run, 
not only because some are overwritten, but also giving file paths not in the local directory sometimes cause bugs.

The 'method' parameter can be 'average', 'furthest' and 'nearest'. The 'average' algorithm seems to only work with a cutoff value of 1.0, which is why the 'furthest' method is used as default.

The outputs of this procedure are clusters of 16S genes at multiple distances thresholds, up to the cutoff value. 
The precision parameter (set to 1000) specifies the distance steps that are considered, which meant that clusters are generated for every 0.001 increase in distance.

## Step 4. Annotation
Based on the clustering of marker genes, input genomes are then taxonomically classified, organized in OTUs and placed in novelty categories.

### _Taxonomic classification_
Genomes are taxonomically classified based on the clusters they are placed in based on their 16S gene.
As clusters are available for multiple distances, the classification is performed using the first cluster distance setting in which the cluster allows an informative assignment, defined as following:  
Starting from a minimum distance of 0.02 (default parameter), a given cluster is inspected for the taxonomic labels of the included reference gene sequences.
Then, the lowest ranking taxon on the respective taxon paths on which at least 90% of cluster reference sequences agree on, is assigned.
If, for a given threshold and cluster, there is less agreement even at the rank of domain, the cluster at the next distance threshold is inspected, until a taxon assignment has been made.  

### _Novelty category_
A novelty category reflects how closely a query genome is related to sequenced entire genomes in a reference database (as opposed to the depth of the taxonomic classification assigned). 
To this end, for every one of the sequenced genomes that are used for generating a data sets, it is tested how many sequenced genomes are available in the assigned taxon from a reference collection of draft and complete genomes that can be compiled from NCBI RefSeq (microbial part), NCBI whole bacterial genomes, NCBI draft bacterial genomes and NCBI Human Microbiome Project.
The search is started from the taxon assignment at the lowest assigned rank, e.g. the species rank, and by successively moving up the taxonomic path, e.g. to the ranks of genus, family, order, class, phylum and domain, respectively, in case no reference genome is found.
If a genome is found, the novelty category assignment is set to “new” rank visited below.
For example, if a genome is classified on species level and a whole genome in the reference of the same species exists, the novelty is declared as 'new_strain'.
If no reference genome of the same species is found, but there is a reference genome of a different species of the same genus, the novelty category will be 'new_species' and so on. 

### _OTU inference_
The OTU assigned to each marker gene is simply the clustered group at the distance threshold of 3%, which is later used in the metagenome sample simulation.

### _Output_
The output of the taxonomic classification pipeline is a metadata table mapping each genome to a numeric NCBI ID, a novelty category and an OTU membership. 

* Quality control  
Genome entries with multiple 16S marker gene assignments are an indication that a genome is not pure but rather a combination of two or more genomes and are ignored in the further processing.

# Metagenome simulation 
Multiple kinds of simulated metagenome data sets can be created, either using an existing 16S rRNA profile or _de novo_: Single sample, differential abundance or time series data sets with 
different insert sizes and complexities. 
All data sets can be simulated as paired-end sequencing from Illumina HiSeq or other machines as well as other technologies (like ONT or PacBio) and error rates.
For generation of data sets and their samples, the following steps are undertaken:  
After genome data validation (step 1), the community composition is designed according to specified criteria or the given taxonomic profile (step 2) and the metagenome data sets simulated (step 3). 
Creation of the gold standards (step 4) represents the last part of the pipeline. 

## Step 1. Data preprocessing and validation
For the _de novo_ metagenome simulation, all sequences shorter than 1000 base pairs are removed from the provided genome assemblies and sequences validated to contain only valid characters.
The input genomes can be draft genomes in fasta format and as such contain beside the bases ACGT also ambiguous DNA characters such as 'RYWSMKHBVDN'.

## Step 2. Community Design

### Genome selection

If the input is a taxonomic profile in [CAMI](https://github.com/CAMI-challenge/contest_information/blob/master/file_formats/CAMI_TP_specification.mkd) or [BIOM](http://biom-format.org/) format, the taxa appearing in it, are matched to closely related, complete genomes from the NCBI RefSeq or additional reference files with e.g. new genoems, such that the simulated metagenome (genomes and their abundances) reflects the input profile as closely as possible. This is done via the matching of scientific names in the input profile. Given the taxonomic names of the OTUs in the BIOM profile (this is required), a NCBI taxonomy ID is inferred. For all reference genomes, a taxonomy ID is also required. In the next step, the lineages between the OTUs and the genomes are compared and an OTU is mapped to a genome which has the smallest path between OTU taxonomy ID and genome taxonomy ID. Since the shortest path might be really long, a threshold is set to family level: An OTU will not get mapped to a genome, which is not in the same family, i.e. for every mapped genome it is guaranteed that they are at least of the same family.
Usually this leaves some OTUs unassigned, either because their scientific name did not yield a NCBI taxonomy ID or because for the taxonomy ID no complete genomes are available. It is possible to assign "random" genomes from the reference collection(s) to the unmapped OTUs to increase complexity via an extra option.
 
For the _de novo_ community design, a specified number of sequences (either circular elements or genomes) is selected according to certain criteria, see below, from all input sequences (e.g. circular elements or genomes) to generate a specific data set. 
The random selection of genomes for a particular data set is guided based on their membership in novelty category (Taxonomic annotation step 4.) and OTUs: 
To increase taxonomic spread, for a specified overall number of genomes to be included in a particular data set, the selection algorithm attempts to draw the same number of genomes from each novelty category (new strain, new species, new genus, new family, new order). 
If a category does not have enough genomes to thus enable coming up with the specified genome number, more genomes are drawn from the other categories, in equal amounts, if possible. 
This is repeated until the specified number of genomes has been sampled. 
To model strain level diversity within a species, for every OTU, all available genomes are included in one particular data set up to five genomes at most. 
More than five genomes per OTU are only included, if the specified data set size requires more genomes to be added, that are not available otherwise. 

To increase strain level diversity in the data sets, a number of additional genomes can be simulated with sgEvolver12, representing related strains to the genomes selected above (see below). 
To this end, a genome is randomly chosen, and a strain number is drawn from a geometric distribution (p=0.3), which represented the number of related strains to be created for that particular genome.
This is repeated, until the specified overall number strains to be generated is reached. 
For each of these genomes, sgEvolver simulates 40 strains, with an increasing genetic distance (in steps of 0.1%) to the preceding ones, up to a total distance of 4%. From the 40 strains, the specified strain number is randomly selected and added to the genome set.

### Creating the community abundances  
For data set simulation, genome and circular element abundance distributions are required for every data set. 
For a single sample data set, the abundance distribution is created by sampling from a log-normal distribution with mu set to 1 and sigma to 2 by default. 
To reflect a differential abundance experiment, two or more abundance samples can be drawn independently from a log-normal distribution with the same parameter settings.
For consecutive samples of a time series, abundances for the next sample are calculated by sampling new values from the log-normal distribution, adding these to the previous value and dividing by two.
The absolute abundance of the circular elements can be set to be like 15 times as high as the abundance of the microbial genomes, to replicate high natural plasmid abundances. 
For each sample, a taxonomic profile for higher ranking taxa is calculated based on the genome abundance values and their taxonomic IDs.

## Step 3. Metagenome sample simulation
Based on the genome abundance distribution, the genome sizes and the specified metagenome sample output size, for every genome, the coverage in the simulated samples is calculated. 
The chosen read simulator then generates reads, using the technology and properties (like read length, insert size or error rates if applicable) as specified by the user, sampling each genome proportionally to the specified abundance in the community. 
A read simulation of a dataset can be run a second time using a different mean insert size using the same genome abundances as before to replicate the use of a mix of technologies on the same samples. 
The size of every sample of each dataset can be set to any size.

Outputs of this step are for every sample of a data set, a FASTQ and a BAM file, which specifies the location of every read in the input sequences.

## Step 4. Creation of the gold standards and anonymization
A gold standard assembly is made with SAMtools for each sample individually and for all samples of each dataset together (pooled gold standard), which included every sequence position with a coverage of at least one, respectively. 
Specifically, the SAM file obtained from the read simulation specifying the location of each read on the reference genomes is used with SAMtools for calculation of the per-site coverage. 
Sequences are then broken into gold standard contig sequences at zero coverage sites. 
The contig sequences are then labeled with a unique dataset and sample identifying prefix and an increasing index as suffix. 
In the last step, sequences of the simulated data sets are shuffled using the unix command 'shuf' and anonymized, thus creating the challenge data sets. 


Command line Arguments
===========
The Pipeline is split into two parts. The annotation of genomes, and the simulation of a metagenome.
* metagenomesimulation.py or metagenome_from_profile.py
* genomeannotation.py

Both require a [[configuration file|User-manual#Configuration-File-Options]], and while a default config is provided, altering it offers vast possibilities for personalization.

### usage: metagenome_from_profile.py 
    -h, --help          show this help message and exit
    -p PROFILE, --profile PROFILE
                        16S profile to create metagenome from. Can either be
                        CAMI-format or biom-format.
    -s SAMPLES, --samples SAMPLES
                        Number of samples to be generated. If nothing is
                        given, this defaults to 1 (CAMI format) or the number
                        of samples present in the biom file. If a specific
                        number is given, the samples are simulated using the
                        first sample of the biom file
    -o OUT PATH         Output directory, default: out/
    -tmp TMP            Path where temporary files are stored (gets deleted
                        after pipeline is finished)
    -ref REFERENCE_GENOMES, --reference-genomes REFERENCE_GENOMES
                        File pointing to reference genomes of the format: NCBI
                        id Scientific name NCBI ftp address of full genome.
                        Default: tools/assembly_summary_complete_genomes.txt
    -c CONFIG FILE, --config CONFIG FILE
                        Path to config file. Careful when setting "metadata",
                        "id_to_genome_file", "distribution_file_paths"(they
                        will be set by the pipeline) and the out path
                        differently from the command line out path, default:
                        defaults/default_config.ini
    --ncbi NCBI         Path to the NCBI taxdump for finding corresponding
                        reference genomes, default = tools/ncbi-
                        taxonomy_20170222.tar.gz
    --seed SEED         Seed for the random generator
    --debug             get more debug information

### metagenomesimulation.py:
### required:
    config_file           path to the configuration file

### optional arguments:  
    -h, --help            show this help message and exit  
    -v, --version         show program's version number and exit  
    -verbose, --verbose   display more information  
    -debug, --debug_mode  more information,
                          temporary data will not be deleted  
    -log LOGFILE, --logfile LOGFILE  
                          output will also be written to this log file  

### optional config arguments:  
    -seed SEED            seed for random number generators  
    -s {0,1,2}, --phase {0,1,2}  
                          available options: 0,1,2
                          0 -> Full run,  
                          1 -> Only Comunity creation,  
                          2 -> Only Readsimulator  
    -id DATA_SET_ID, --data_set_id DATA_SET_ID  
                          id of the dataset,
                          part of prefix of read/contig sequence ids  
    -p MAX_PROCESSORS, --max_processors MAX_PROCESSORS  
                          maximum number of processors available  


Configuration File Options
===========
This is a list of all configuration options that are required for the pipeline to run.
The genome annotation and metagenome simulation require both a configuration file.
Some options can be overruled by alternative [[command line arguments|User-manual#Command-line-Arguments]].

* [[Genome Annotation Config|User-manual#genome-annotation]]
* [[Metagenome Simulation Config|User-manual#metagenome-simulation-1]]

## Genome Annotation

### [Main]

phase=
- Run all, or only a specific part
  0: Full run (Default)  
  1: Marker gene extraction  
  2: Gene alignment and clustering  
  3: Annotation of Genomes  

max_processors=
- Maximum number of available processors

output_directory=
- Directory where the output will be stored.
- Will be created if it does not exists.
- Generated samples will be placed in their own folders inside this folder

temp_directory=
- Directory for temporary data
- left empty, system default it used

validate_genomes=
- Set True if the file format of genomes should be validated before running the pipeline.  
- recommended to run once

### [MarkerGeneExtraction]

[hmmer](http://hmmer.janelia.org/)=
- available choices:  
  2: [RNAmmer 1.2](http://www.cbs.dtu.dk/cgi-bin/sw_request?rnammer) (HMMER 2.x). Recommended, but slow.  
  3: [Hmmer3](http://hmmer.janelia.org/). Faster, but not as sensitive!  

[rnammer](http://www.cbs.dtu.dk/cgi-bin/sw_request?rnammer)=
- Required if hmmer=2
- Path the the [RNAmmer](http://www.cbs.dtu.dk/cgi-bin/sw_request?rnammer) binary file
- [RNAmmer](http://www.cbs.dtu.dk/cgi-bin/sw_request?rnammer) is using [hmmer2](http://hmmer.janelia.org/)

hmmerBinDir=
- Required if hmmer=3
- Directory containing the [HMMER 3.0](http://hmmer.janelia.org/) binaries
- 'hmmsearch' is expected to be in this directory

rnaHmmInstallDir=
- Directory location of the 'rna_hmm' folder.
- Part of pipeline: /../MetagenomeSimulationPipeline/ppsplus/rna_hmm
- Contains wrapper for finding Marker genes
- Original script from: http://weizhong-lab.ucsd.edu/meta_rna/

reference_genomes_file=
- Path to a file containing list of reference genomes paths by genome id
- Format: \<genome_id\>\\t\<path\>
- No column names!

reference_genomes_map_file=
- Path to a file containing a mapping from genome id to a taxonomic id from ncbi
- Format: \<genome_id\>\\t\<taxonomic id\>
- No column names!

input_reference_fna_file=
- Left empty by default
- Path to a fasta file containing 16S marker genes of reference genomes from a previous run
- When a path is offered, no reference genome will be searched and added.


input_genomes_file=
- Path to a file containing list of query genomes paths by genome id
- Format: \<genome_id\>\\t\<path\>
- No column names!

minSeqLen=900
- Minimum length of a sequence, shorter sequences will be ignored
- Default: 900

### [MarkerGeneClustering]

[mothur](http://www.mothur.org/)=
- Path to the [mothur](http://www.mothur.org/) binary file
- Version >= 1.33.3 recommended
- WARNING: Do not use Mothur 1.34.0, contains bug!

[[metadata_table_in|User-manual#meta_datatsv]]=
- Path to file containing tab separated list of query genomes
- At a minimum metadata_table_in should contain a single column of genome ids with the column head 'genome_ID'

silva_reference_directory=
- Directory must contain:  
  "mothur_ref_distances": Silva reference distances in column format  
  "mothur_alignment_ref.fasta":  Silva marker gene sequence alignment (unique)  
  "mothur_ref_names": Name file generated by [Mothur](http://www.mothur.org/) (unique)  
  "map.tsv": Mapping of original sequence identifier to a shorter space saving one.  
- All files but the alignment were made using [Mothur](http://www.mothur.org/) on a [[Silva|Silva]] reference file.

cluster_method=  
- Default: furthest
- method used for clustering
- available:
  'average', 'furthest', 'nearest'
- Warning 'average' method does not seem to work at the moment. Might require max_threshold=1.0, which is not recommended.

max_threshold=0.04
- Default: 0.04
- Only distances up to the threshold will be stored.

otu_distance=0.03
- Default: 0.03
- Genetic, relative distances at which clustered groups will be assumed to be [otus](https://en.wikipedia.org/wiki/Operational_taxonomic_unit).

classification_distance=0.02
- Default: 0.03
- Minimum distance threshold classification starts at.


### [MarkerGeneAnnotation]
ncbi_reference_directory=
- Path to a directory containing the ncbi taxonomy reference.
- Directory must contain the following files:
  "nodes.dmp"
  "merged.dmp"
  "names.dmp"

nucmer=
- Path to the nucmer binary file
- Part of [MUMmer](http://mummer.sourceforge.net/)

classify=
- Default: True
- Classify genomes

novelty=
- Default: True
- Establish novelty category by comparing with reference taxonomic ids of full genomes

otu=
- Default: True
- Group genomes into [otu](https://en.wikipedia.org/wiki/Operational_taxonomic_unit)

ani=
- Default: True
- Calculate average nucleotide identity

## Metagenome Simulation

Options which are required/important not only for the _de novo_ community design but also for the taxonomic profile based community design, are marked with an asterisk. 
### [Main]

phase=
- Starting point of the simulation  
  0: Do it all  
  1: Only community design  
  2: Start with read simulation  

max_processors=\*
- Maximum number of available processors

dataset_id=\*
- Identifier used as prefix for sequence names and sample folder.

output_directory=
- Directory where the output will be stored.
- Will be created if it does not exists.
- Generated samples will be placed in their own folders inside this folder

temp_directory=
- Directory for temporary data

gsa=\*
- Generate perfect assembly based on simulated reads of each sample
- True/False/Yes/No

pooled_gsa=\*
- Generate perfect assembly based on simulated reads of all samples
- True/False/Yes/No

anonymous=\*
- Anonymize all sequences
- True/False/Yes/No

compress=\*
- Compress output data (0-9) with 9 being the strongest compression, but slow.

seed=
- An optional seed to get consistent results

### [ReadSimulator]
samtools=
- Path to executable
- [Samtools](http://www.htslib.org/) takes care of sam/bam files.
- Version 1.0 or higher required!

readsim=
- Path to read simulation executable (ART is shipped within CAMISIM)

error_profiles=\*
- Directory containing specific error profiles for the different read simulators

profile=\*
- The explicit profile which is used by CAMISIM 

size=\*
- Simulated samples size in giga base pairs

type=\*
- Read simulator type (only ART is currently supported), choose from 'art', 'wgsim', 'nanosim' or 'pbsim'

fragments_size_mean=\*
- Mean size of fragment simulated (relevant for 'art' and 'wgsim', while the other read simulators have built-in read and fragment sizes)

fragment_size_standard_deviation=\*
- Standard deviation of the insert size, parameter for the read simulator.

### [CommunityDesign]
ncbi_taxdump=
- Directory with files of a [ncbi taxdump](ftp://ftp.ncbi.nlm.nih.gov/pub/taxonomy/)
- 'merged.dmp', 'names.dmp' and 'nodes.dmp'

strain_simulation_template=  
- Directory of strain simulation template  
- optional and required if strains are to be simulated

number_of_samples=\*
- The amount of samples to be simulated. For the taxonomic profile based community design, the number of samples in the profile is taken, or the first if number_of_samples is set 1

number_of_communities=
- The amount of (sub)communities used for a sample.
- A sample can be made from several (sub)communities.  
  For example: Eukaryote / Bacteria / Archaea / Virus / Plasmid

### [community0]
Has to start with 0. Increment number to define more communities, but 'number_of_communities' has to be incremented , too.

[[metadata|User-manual#meta_datatsv]]=
- Path to a meta data file
- Metadata table, required tab separated columns: genome_ID, OTU, NCBI_ID, novelty_category
- the order of the columns is not fixed!

id_to_genome_file=
- File with genome file locations.
- Contains, tab separated, genome id, path to genome file  
- Format: GENOME_ID \t FILEPATH \n
- The order of the columns is fixed

id_to_gff_file=
- File with genome gen annotation file locations.
- Contains, tab separated, genome id, path to genome file  
- Format: GENOME_ID \t FILEPATH \n
- The order of the columns is fixed

genomes_total=
- Total number of genomes to be used based on this community

genomes_real=
- Real number of genomes to be drawn from this community, rest will be simulated

max_strains_per_otu=
- For more diversity, strains are drawn from the same otu only up to a maximum.
- Maximum is exceeded if no other genomes available.

ratio=
- Base pair ratio between communities.
- If one has a ratio of 1 and the other a ratio of 2, the second will have twice the abundance
- A float number is accepted, too.

mode=
- Simulated kind of distribution
- Avaiable options:  
  replicates:  
  timeseries_lognormal:  
  timeseries_normal:  
  differential:  

log_mu=  
- mu of a log distribution  

log_sigma=  
- sigma of a log distribution
- sigma > 0
- influences shape (higher sigma -> smaller peak and longer tail)

gauss_mu=  
- mu of a gauss distribution

gauss_sigma=  
- sigma of a gauss distribution

view=
- View and confirm distribution (requires x-window)
- True/False/Yes/No
- Pipeline aborts if x-window not available


File Formats
===========
The following file format definitions are used in data exchange between stages of the CAMI pipeline.

## Genome annotation
### \#Input
#### [[Configuration File|User-manual#annotation]]
This [[file|Configuration-File-Options#annotation]] contains the options and values required for the pipeline to run and a path to this file is a required program argument.
The following arguments from this file expect a file path.

* [[reference_genomes_file|User-manual#markergeneextraction]]  
Tab separated data table. It maps genome ids with the file path to reference genomes with known taxonomic ids.
  - Column 1: Genome id
  - Column 2: file path

* [[reference_genomes_map_file|User-manual#markergeneextraction]]  
Tab separated data table. It maps a genome id with a taxonomic id.
  - Column 1: Genome id
  - Column 2: NCBI taxnonomic ID

* [[input_reference_fna_file|User-manual#markergeneextraction]]  
Fasta formatted sequence file.
Contains marker genes of reference data of known genomes.
Is optional and usually left empty.
If set to a empty file, marker genes of reference genomes will not be extracted.

* [[input_genomes_file|User-manual#markergeneextraction]]  
Tab separated data table.
It maps genome ids with the file path to genomes of which the taxonomic id is unknown.
  - Column 1: Genome id
  - Column 2: file path

* [[mothur_ref_distances|User-manual#markergeneclustering]]  
Tab separated data table.
It contains the distances between every sequence, up to a maximum distance.
  - Column 1: Sequence id
  - Column 2: Sequence id
  - Column 2: Distance

* [[mothur_alignment_ref.fasta|User-manual#markergeneclustering]]  
Fasta formatted file generated from a arb-silva alignment.
Contains aligned SSU sequences.

* [[mothur_ref_names|User-manual#markergeneclustering]]  
Generated by mothur using the unique() command

* [[map.tsv|User-manual#markergeneclustering]]  
Tab separated data table.
It maps internal ids with original sequence ids and taxonomic ids if available.
  - Column 1: Internal sequence id
  - Column 2: Original sequence id
  - Column 3: NCBI taxnonomic ID (Silva), if known
  - Column 4: NCBI taxnonomic ID (EMBL), if known

### \#Output
Files available when finished.

#### meta_data.tsv
Tab separated data table with the annotation of genomes. It is the only file later used for the metagenome simulation.  
Column have no fixed order. First row must have column names.
* genome_ID: Original genome id
* prediction_threshold: A relative genome distance threshold a taxonomic classification was made of.
* NCBI_ID: Taxonomic classification. NCBI Taxonomic id
* SCIENTIFIC_NAME: Scientific name of taxonomic classification
* novelty_category: Novelty category of a genome
* OTU: Id of genomes that were clustered together
* ANI: Average nucleotide identity to the closest reference genome
* ANI_NOVELTY_CATEGORY: Novelty category based on ani
* ANI_TAXONOMIC_COMPARE: Taxonomic id of closest reference genome
* ANI_SCIENTIFIC_NAME: Scientific name of closest reference genome

#### 16S_rRNA.fna
Fasta formated file. Contains accepted marker genes.  
Sequence ids are internal ids found in the 'id_mapping.tsv' file.

#### 16S_rRNA.fna.rejected.fna
Fasta formated file. Contains rejected marker genes.  
Sequence ids are internal ids found in the 'id_mapping.tsv' file.

#### id_mapping.tsv
Tab separated data table. It maps internal ids with original sequence ids and taxonomic ids if available.
* Column 1: Internal id
* Column 2: Original id
* Column 3: NCBI taxnonomic ID (Silva), if known
* Column 4: NCBI taxnonomic ID (EMBL), if known

#### mothur_cluster_16S_rRNA.list
Tab separated data table. This is a output of [mothur](http://www.mothur.org/).
First row must have column names.
* Column 1 'label': Relative genome distance thresholds. Example: unique, 0.01, 0.02, 0.03
* Column 2 'numOtus': Number of groups (otu)
* Column 3+ 'Otu\<index\>': Comma separated lists of internal ids

Example:  
`  label	numOtus	Otu001  `  
`unique	518	SR_517,SR_518,SR_462  `  
`0.001	469	SR_517,SR_518,SR_462  `  


## Metagenome Simulation
### \#Input
#### [[Configuration File|User-manual#annotation]]
This [[file|Configuration-File-Options#simulation]] contains the options and values required for the pipeline to run and a path to this file is a required program argument.
The following arguments from this file expect a file path.

<!--
* [[strain_simulation_template|User-manual#communitydesign]]  
N/A
-->
* [[id_to_genome_file|User-manual#community0]]  
Tab separated data table.
It maps genome ids with the file path to genomes.
  - Column 1: Genome id
  - Column 2: file path

* [[id_to_gff_file|User-manual#community0]]  
Tab separated data table.
It maps genome ids with the file path to the gene annotation of a genome.
  - Column 1: Genome id
  - Column 2: file path

### \#Output
#### {out}/distributions/distribution_{i}.txt
'{i}' is the index for each sample that is to be generated.
* Column 1: genome_ID
* Column 2: abundance

'genome_ID' is the identifier of the genomes used.  
'abundance' is the relative abundance of a genome to be simulated. 'abundance' does not reflect the amount of genetic data of a genome, but the amount of genomes.  
In a set of two genomes, with both having a abundance of 0.5 but one genome is double the size of the other, the bigger genome will be 66% of the genetic data in the simulated metagenome.

#### {out}/source_genomes/*.fna
All given genomes will be copied and placed in this folder. Doing this, sequence names are made sure to be unique and renamed if required. Comments and descriptions of sequences are removed.

#### {out}/source_genomes/sequence_id_map.txt
This file contains a list of replaced sequence ids.

* Column 1: genome_ID
* Column 2: original sequence id
* Column 3: new sequence id

#### {out}/internal/genome_locations.tsv
List of genomes paths to the copies in the output directory in the 'source_genomes' folder.
* Column 1: genome_ID
* Column 2: file path

#### {out}/internal/meta_data.tsv
Merged [[meta data|User-manual#meta_datatsv]] of genomes of each community that are actually used for the simulation.

#### {out}/internal/unused_c{i}_{original_name}.tsv
Unused [[meta data|User-manual#meta_datatsv]] of genomes of every community.

#### {out}/sample_{i}/bam/{genome_id}.bam
bam files generated based on reads generated from the read simulator

#### {out}/sample_{i}/fastq/*.fq
If no anonymization is not done in which case the original fastq files will be here.

#### {out}/sample_{i}/fastq/anonymous_reads.fq
If anonymization is done, this will be the only fastq file.

#### {out}/sample_{i}/fastq/reads_mapping.tsv
Mapping of reads for evaluation

* Column 1: anonymous read id
* Column 2: genome id
* Column 3: taxonomic id
* Column 4: read id

#### {out}/sample_{i}/anonymous_gsa.fasta
Fasta file with perfect assembly of reads of this sample

#### {out}/sample_{i}/gsa_mapping.tsv
Mapping of contigs for evaluation

* Column 1: anonymous contig id
* Column 2: genome id
* Column 3: taxonomic id
* Column 4: sequence id of the original genome (in 'source_genomes' folder)
* Column 5: number of reads used in the contig
* Column 6: start position
* Column 7: end position

#### {out}/anonymous_gsa_pooled.fasta
Fasta file with perfect assembly of reads from all samples

#### {out}/gsa_pooled_mapping.tsv
Mapping of contigs from pooled reads for evaluation.

* Column 1: anonymous_contig_id
* Column 2: genome id
* Column 3: taxonomic id
* Column 4: sequence id of the original genome (in 'source_genomes' folder)
* Column 5: number of reads used in the contig
* Column 6: start position
* Column 7: end position

#### {out}/taxonomic_profile_{i}.txt
Taxonomic profile for each sample

#### {out}/taxonomic_profile_{i}.txt



<!--
TIPS:
=====

not yet

-->
References
=====
3.	Eddy, S. R. A new generation of homology search tools based on probabilistic inference. Genome Inform 23, 205-211 (2009).
4.	Finn, R. D., Clements, J. & Eddy, S. R. HMMER web server: interactive sequence similarity searching. Nucleic Acids Res 39, W29-37, doi:10.1093/nar/gkr367 (2011).
5.	Eddy, S. R. Accelerated Profile HMM Searches. PLoS Comput Biol 7, e1002195, doi:10.1371/journal.pcbi.1002195 (2011).
6.	Clark, K., Karsch-Mizrachi, I., Lipman, D. J., Ostell, J. & Sayers, E. W. GenBank. Nucleic Acids Res 44, D67-72, doi:10.1093/nar/gkv1276 (2016).
7.	Pruesse, E. et al. SILVA: a comprehensive online resource for quality checked and aligned ribosomal RNA sequence data compatible with ARB. Nucleic Acids Res 35, 7188-7196, doi:10.1093/nar/gkm864 (2007).
8.	Mitra, S., Stark, M. & Huson, D. H. Analysis of 16S rRNA environmental sequences using MEGAN. BMC Genomics 12 Suppl 3, S17, doi:10.1186/1471-2164-12-S3-S17 (2011).
9.	Schloss, P. D. et al. Introducing mothur: open-source, platform-independent, community-supported software for describing and comparing microbial communities. Appl Environ Microbiol 75, 7537-7541, doi:10.1128/AEM.01541-09 (2009).
10.	Eddy, S. R. Profile hidden Markov models. Bioinformatics 14, 755-763 (1998).
11.	Lagesen, K. et al. RNAmmer: consistent and rapid annotation of ribosomal RNA genes. Nucleic Acids Res 35, 3100-3108, doi:10.1093/nar/gkm160 (2007).
12.	Duda, R. O., Hart, P. E. & Stork, D. G. Pattern Classification. Second edn,  680.
13.	Darling, A. C., Mau, B., Blattner, F. R. & Perna, N. T. Mauve: multiple alignment of conserved genomic sequence with rearrangements. Genome Res 14, 1394-1403, doi:10.1101/gr.2289704 (2004).
14.	Huang, W., Li, L., Myers, J. R. & Marth, G. T. ART: a next-generation sequencing read simulator. Bioinformatics 28, 593-594, doi:10.1093/bioinformatics/btr708 (2012).
15.	Li, H. et al. The Sequence Alignment/Map format and SAMtools. Bioinformatics 25, 2078-2079, doi:10.1093/bioinformatics/btp352 (2009).

Acknowledgments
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
<!--
Please tell us about any errors you encounter, problems with the installation, 
or suggestions how to make the release better.

For any questions, feedback or complaints, contact
CAMI_core@uni-duesseldorf.de
-->