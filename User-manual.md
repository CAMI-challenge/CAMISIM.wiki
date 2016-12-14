Contents
===========

Introduction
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


###Output:

The 'genomeannotation.py' script produces taxonomically annotated genomes that are placed into novelty categories.
Fasta formated paired reads files, idealized contig files as simulated metagenome and Bam files to enable reproduction, are produced by the 'metagenomesimulation.py' script.
All files are described [[here|File-Formats#output-1]].



Installation:
===========
###From Source
Download the MetagenomeSimulationPipeline from the [github repository](https://github.com/CAMI-challenge/MetagenomeSimulationPipeline) into any directory and then make sure the following [[Dependencies|Dependencies]] are fullfiled.
The MetagenomeSimulationPipeline can be downloaded using git:

    git clone https://github.com/CAMI-challenge/MetagenomeSimulationPipeline

Or downloaded directly from [github](https://github.com/CAMI-challenge/MetagenomeSimulationPipeline)
The pipeline requires the availability of several [[tools|Dependencies#software]], which can be found following the links [[here|Dependencies#software]].
Please make sure that a software is of the required version. Outdated software can cause errors. In the [[configuration file|Configuration-File-Options]] the path to the binaries of those tools can be set.

###As docker
Alternatively a docker is available with everything installed as required:

    docker pull cami/emsep

Or from the Docker Hub [repository](https://hub.docker.com/r/cami/emsep/).


USAGE:
===========

    >> python genomeannotation.py configuration/gneome_annotation

    >> python metagenomesimulation.py configuration/metagenome_simulation
 

Overview
===========

The Pipeline connects several steps:  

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

#Taxonomic annotation, OTU inference and novelty category assignment for bacterial and archaeal genomes
For assignment of OTU membership and taxonomic novelty relative to sequenced genomes (novelty category) all genomes are analysed as described in the following.
For newly sequenced isolate genomes without taxonomic IDs assigned, taxonomic annotation can be done using 16S marker genes, as described in the following.

For each genome sequence, extracted marker genes are aligned (step 2) versus a manually prepared reference alignment of 16S marker genes (step 1) and then clustered (step 3). The genome is then taxonomically classified based on that clustering and assigned a taxonomic novelty category (step 4). This analysis is partly automated with codes available at https://github.com/CAMI-challenge/MetagenomeSimulationPipeline.

##Step 1. Reference data preparation
This is a manual step.
An alignment of marker genes is required and one as such is available from the ARB-SILVA database, which is a high quality ribosomal RNA database 4. As the focus is on bacteria and archaea, the data are recommended to be reduced to small subunit (SSU, corresponding to 16S + 18S) only, a N99 SILVA SSU dataset of fully aligned sequences.
The N99 subset of the ARB-SILVA database includes representative sequences that are maximally 99% identical to others, which reduces the calculation burden for compute-intensive applications such as clustering. Furthermore, we recommend reducing it to 16S genes of archaea and bacteria, excluding eukaryotic, artificial and unidentified sequences.

Practical advice:  
While it is possible to search for and use marker genes in reference genomes and use these for classification, too. It is likely unnecessary and substantially increases calculation time (alignment/clustering).
A silva reference database is likely to already contain the majority of marker genes.

###SILVA taxonomy to NCBI taxonomy mapping  
The ARB-SILVA database offers its own taxonomic classification, along with NCBI taxonomic identifiers.
Analysis of these found a small fraction of taxonomic inconsistencies, where distantly related NCBI taxonomic identifiers are assigned to closely related sequences, in conflict with the SILVA taxonomic assignments.

Taxonomic inconsistency example (EMBL classification):  

    AYZX01115664 classified as "3555", a eukaryote, called Beta vulgaris subsp. vulgaris
    DQ257424 classified as "124798", a bacterium called Microbacterium phyllosphaerae.

The alignment of the SSU results in a 100% match, in that the DQ257424 is a perfect 1379 long subset of the 1505 long AYZX01115664 SSU.
A conservative classification would end up being 'root'. The silva taxonomy classifies both DQ257424 and AYZX01115664 as Microbacterium.
This is reasonable, since an archae/bacteria origin is suspected.
This is an extreme case that is avoided by removing eukaryote sequences.

To reduce these, we performed another mapping of the taxonomic classification by SILVA to the NCBI taxonomy, as in 5, where the assigned taxon ID is the taxon corresponding to the lowest common ancestor of the two taxonomic paths assigned in SILVA and NCBI, respectively.
Missing taxon IDs on otherwise consistent taxonomic paths are ignored. 

For example, AB004755 is of the group Escherichia-Shigella in SILVA, specifically of the lineage

    Bacteria;Proteobacteria;Gammaproteobacteria;Enterobacteriales;Enterobacteriaceae;Escherichia-Shigella;Raoultella planticola

The group 'Escherichia-Shigella' is not known in the NCBI taxonomy, but the lineages are otherwise consistent. Therefore the mapping will result in assignment of taxon ID '575', Raoultella planticola.

If there are conflicts between taxonomies, higher level assignments, specifically to the taxon being the lowest common ancestor on the two taxonomic paths, are taken. For example, FJ268997 is assigned to 

    Bacteria;Proteobacteria;Gammaproteobacteria;Enterobacteriales;Enterobacteriaceae;Escherichia-Shigella;uncultured Stenotrophomonas sp.

in SILVA. This sequence belongs to the 'Xanthomonadales' order in the NCBI taxonomy, which is inconsistent with the rest of the SILVA lineage up to Enterobacteriales. Therefore, assignment to the first consistent NCBI taxon (the lowest common ancestor in both taxonomic paths) will be made, specifically to the class “Gammaproteobacteria”.

Done on the SILVA 119 dataset, the back mapping generated NCBI taxonomic IDs for the following ranks: superkingdom: 938, phylum: 20770, class: 22602, order: 28459, family: 82789, genus: 199909, species: 127507.  In total, 482974 IDs are assigned.

* Preparing the reference sequence collection for mothur 6 analysis  
A distance matrix holding the distances between all pairs of reference sequences is created using the following mother commands:  

    'unique.seqs(fasta=<SILVA alignment file path>)'

    The 'unique.seqs' command generates a names file that maps identical sequences to a single sequence id.

    'remove.seqs(fasta=current, name=current)'

    Then, 'remove.seqs' is used to remove duplicate sequences.

    'dist.seqs(cutoff=0.06, processors=<available processors>, calc=onegap, countends=F)' 

Finally 'dist.seqs' calculates the distance between all reference sequences, so that at a later time, these distances do not have to be calculated all over again every time new genomes are submitted and annotated.
It is recommended, that The pairwise relative distances of all sequences to each other is only saved in the distance matrix for pairs of sequences with no more than 6-8% sequence divergence, to save space (parameter cutoff).
Testing different values, we found that those being higher than 8% required substantially larger amounts of disk space, while for our benchmark data sets (comprising 1,000 sequenced genomes with marker genes found) and newly generated genome collection it was highly unlikely that any new marker gene sequence was less similar than that to a sequence of the reference collection.
Calculating the distances between the reference sequences can take more than a week using ~50 cores.
This process generated a mothur alignment file, a mothur name file, a mothur distances file and a mapping file that maps the sequence IDs to NCBI IDs.

Recommended processing:  
Sequence names should be replaced with short unique ids before using mothur.
Replacing the names drastically reduced the memory and hard drive space requirement.  

##Step 2. Finding and extracting marker genes
This is the first automated step in the [taxonomic annotation pipeline](https://github.com/CAMI-challenge/MetagenomeSimulationPipeline) which is applied to newly sequenced microbial genomes.
Marker genes are detected in the input genome sequences using [HMMER](www.hmmer.org) and extracted based on the found locations within a genome.
'[RNAmmer 1.2](www.cbs.dtu.dk/services/RNAmmer)' using HMMER2.0 7,8 with 16S profiles from 2006 can be used, which we found to be more sensitive than using HMMER 3.0 9 10 11 with a reference collection from 2010.
A minimum sequence length for further analysis of identified 16S sequences is set to 900 base pairs by default.
Any sequence shorter than this is discarded, as highly conserved regions within a marker gene can get very high alignment scores, even for very distant relatives.
The output of this step is a single FASTA formatted file containing all marker gene sequences. 

##Step 3. Alignment and clustering 
The alignment of the identified marker genes to the SILVA reference sequences (step 1.) is performed with mothur.
Distances are calculated from global pairwise alignments generated with the parameter 'gotoh', and the onegap penalty for indel gaps, not counting ends. 
Mothur is then used to update the existing distance matrix with the values for the identified marker genes, as outlined above. 
The cutoff is the same as in step 1, which is around 0.06. 
Based on the genetic distance obtained for all marker genes, including the reference genes, an agglomerative clustering using the furthest neighbor algorithm is performed using 0.06 as cut-off for cluster determination.

* Mothur Commands:  

    'unique.seqs(fasta={fasta file path with unaligned marker genes})'  
    'align.seqs(candidate=current, template={aligned silva reference fasta file path}, align=gotoh, flip=t, processors=<processors>)'  
    'remove.seqs(accnos={filename}.unique.flip.accnos, fasta=current, name=current)'  
    'merge.files(input={filename}.names-<silva referene names file path>, output={filename}.merged.names)'  
    'merge.files(input={filename}.pick.names-<silva referene names file path>, output={filename}.merged.names)'  
    'set.current(name={filename}.merged.names, column={local copy of silva reference distance file path})'  
    'dist.seqs(oldfasta={aligned silva reference fasta file path}, column=current, cutoff={cutoff}, processors={processors}, calc=onegap, countends=F)'  
    'set.current(column={local copy of silva reference distance file path})'  
    'cluster.split(cutoff={cutoff}, method={method}, precision={precision}, column={local copy of silva reference distance file path}, name={filename}.merged.names)'  

The 'merge.files' command is used twice on purpose.
The 'remove.seqs' might or might not execute which cannot be predicted.
This will influence the file path of the names file.
If 'remove.seqs' is not executed, then the second merge will fail but will continue as intended.
All files are copied to local before run, 
not only because some are overwritten, but also giving file paths not in the local directory sometimes cause bugs.

The 'method' can be 'average', 'furthest' and 'nearest'. The 'average' algorithm seems to only work with a cutoff of 1.0, which is why the 'furthest' method is used as default.

The outputs of this procedure are clusters of 16S genes at multiple distances thresholds, up to the cutoff value. 
The precision parameter (set to 1000) specifies the distance steps that are considered, which meant that clusters are generated for every 0.001 increase in distance.

##Step 4. Annotation
Based on the clustering of marker genes, input genomes are then taxonomically classified, organized in OTUs and placed in novelty categories as follows: 

* Taxonomic classification  
Genomes are taxonomically classified based on the clusters they are placed in based on their 16S gene.
As clusters are available for multiple distances, the classification is performed using the first cluster distance setting in which the cluster allows an informative assignment, defined as following:  
Starting from a minimum distance of 0.02, a given cluster is inspected for the taxonomic labels of the included reference gene sequences.
Then, the lowest ranking taxon on the respective taxon paths on which at least 90% of cluster reference sequences agree on, is assigned.
If, for a given threshold and cluster, there is less agreement even at the rank of domain, the cluster at the next distance threshold is inspected, until a taxon assignment has been made.  

* Novelty category  
A novelty category reflects how closely a query genome is related to sequenced entire genomes in a reference database (as opposed to the depth of the taxonomic classification assigned). 
To this end, for every one of the sequenced genomes that are used for generating a data sets, it is tested how many sequenced genomes are available in the assigned taxon from a reference collection of draft and complete genomes that can be compiled from NCBI RefSeq (microbial part), NCBI whole bacterial genomes, NCBI draft bacterial genomes and NCBI Human Microbiome Project.
The search is started from the taxon assignment at the lowest assigned rank, e.g. the species rank, and by successively moving up the taxonomic path, e.g. to the ranks of genus, family, order, class, phylum and domain, respectively, in case no reference genome is found.
If a genome is found, the novelty category assignment is set to “new” rank visited below.
For example, if a genome is classified on species level and a whole genome in the reference of the same species exists, the novelty is declared as 'new_strain'.
If no reference genome of the same species is found, but there is a reference genome of a different species of the same genus, the novelty category will be 'new_species' and so on. 

* OTU inference  
The OTU assigned to each marker gene is simply the clustered group at the distance threshold of 3%, which is later used in the metagenome sample simulation.

* Output  
The output of the taxonomic classification pipeline is a metadata table mapping each genome to a numeric NCBI ID, a novelty category and an OTU membership. 

* Quality control  
Genome entries with multiple 16S marker gene assignments are later ignored.

#Metagenome simulation 
Multiple kinds of simulated metagenome data sets can be created, 
single sample, differential abundance or time series data sets with 
different insert sizes and complexities. 
All simulated as paired-end sequencing with an Illumina HiSeq. 
For generation of data sets and their samples, the following steps are undertaken:  
After genome data validation (step 1), the community composition is designed according to specified criteria (step 2) and the metagenome data sets simulated (step 3). 
Creation of the gold standards (step 4) represents the last part of the pipeline. 
This analysis is automated with codes available at https://github.com/CAMI-challenge/MetagenomeSimulationPipeline.

##Step 1. Data preprocessing and validation
All sequences shorter than 1000 base pairs are removed from the provided genome assemblies and sequences validated to contain only valid characters.
The input genomes can be draft genomes in fasta format and as such contain beside the bases GATC also ambiguous DNA characters such as 'RYWSMKHBVDN'.

## Step 2. Community Design

### Genome selection

In this step, a specified number of sequences (either circular elements or genomes) is selected according to certain criteria, see below, from all input sequences (e.g. circular elements or genomes) to generate a specific data set. 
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

##Step 3. Metagenome sample simulation
Based on the genome abundance distribution, the genome sizes and the specified metagenome sample output size, for every genome, the coverage in the simulated samples is calculated. 
The ART read simulator 13 then generates tandem-oriented paired-end reads, sampling each genome proportionally to the specified abundance in the community. 
Paired end reads are simulated to represent Illumina data using a read profile chosen by the user. 
All reads can be generated with a user given mean insert size and a standard deviation. 
A read simulation of a dataset can be run a second time using a different mean insert size using the same genome abundances as before to replicate the use of a mix of technologies on the same samples. 
The size of every sample of each dataset can be set to any size.

Outputs of this step are for every sample of a data set, a FASTQ and a BAM file, which specifies the location of every read in the input sequences.

##Step 4. Creation of the gold standards and anonymization
A gold standard assembly is made with SAMtools 14 for each sample individually and for all samples of each dataset together, which included every sequence position with a coverage of at least one, respectively. 
Specifically, the SAM file obtained from the read simulation specifying the location of each read on the reference genomes is used with SAMtools for calculation of the per-site coverage. 
Sequences are then broken into gold standard contig sequences at zero coverage sites. 
The contig sequences are then labeled with a unique dataset and sample identifying prefix and an increasing index as suffix. 
In the last step, sequences of the simulated data sets are shuffled using the unix command 'shuf' and anonymized, thus creating the challenge data sets. 

File Formats
===========

Command line Arguments
===========
The Pipeline is split into two parts. The annotation of genomes, and the simulation of a metagenome.
* metagenomesimulation.py
* genomeannotation.py

Both require an extensive [[configuration file|User-manual#Configuration-File-Options]].
The first argument must be a path to such a [[file|User-manual#Configuration-File-Options]].
All other arguments are optional but some can be used to overwrite some of the configuration file options.

###required:
    config_file           path to the configuration file

###optional arguments:  
    -h, --help            show this help message and exit  
    -v, --version         show program's version number and exit  
    -verbose, --verbose   display more information  
    -debug, --debug_mode  more information,
                          temporary data will not be deleted  
    -log LOGFILE, --logfile LOGFILE  
                          output will also be written to this log file  

###optional config arguments:  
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

<!--
TIPS:
=====

not yet

-->


Acknowledgments/Contact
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