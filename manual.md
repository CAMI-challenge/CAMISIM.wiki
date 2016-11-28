# Documentation

* [[Taxonomic annotation, OTU inference and novelty category assignment for bacterial and archaeal genomes|manual]]
	1. [[Reference data preparation|manual#step-1-reference-data-preparation]]
	2. [[Finding and extracting marker genes|manual#step-2-finding-and-extracting-marker-genes]]
	3. [[Alignment and clustering|manual#step-3-alignment-and-clustering]]
	4. [[Annotation|manual#step-4-annotation]]

* [[Metagenome simulation|manual#metagenome-simulation]]
	1. [[Data preprocessing and validation|manual#step-1-data-preprocessing-and-validation]]
	2. [[Community Design|manual#step-2-community-design]]
		- [[Genome selection|manual#genome-selection]]
		- [[Creating the community abundances|manual#creating-the-community-abundances]]
	3. [[Metagenome sample simulation|manual#step-3-metagenome-sample-simulation]]
	4. [[Creation of the gold standards and anonymization|manual#step-4-creation-of-the-gold-standards-and-anonymization]]

#Taxonomic annotation, OTU inference and novelty category assignment for bacterial and archaeal genomes
For assignment of OTU membership and taxonomic novelty relative to sequenced genomes (novelty category) all genomes were analysed as described in the following. For the 310 genome sequences of isolates from culture collections, the already assigned taxonomic IDs were used. For 488 newly sequenced isolate genomes without taxonomic IDs assigned (all genomes isolated from the environment), taxonomic annotation was done using 16S marker genes, as described in the following.

For each genome sequence, extracted marker genes were aligned (step 2) versus a manually prepared reference alignment of 16S marker genes (step 1) and then clustered (step 3). The genome was then taxonomically classified based on that clustering and assigned a taxonomic novelty category (step 4). This analysis was partly automated with codes available at https://github.com/CAMI-challenge/MetagenomeSimulationPipeline.

##Step 1. Reference data preparation
This is a manual step. An alignment of marker genes is required and one as such is available from the ARB-SILVA database, which is a high quality ribosomal RNA database 4. As the focus is on bacteria and archaea, the data were reduced to small subunit (SSU, corresponding to 16S + 18S) only, the N99 SILVA SSU 119 dataset of fully aligned sequences. The N99 subset of the ARB-SILVA database includes representative sequences that are maximally 99% identical to others, which reduces the calculation burden for compute-intensive applications such as clustering. Furthermore, we reduced it to 16S genes of archaea and bacteria, excluding eukaryotic, artificial and unidentified sequences. This reduced the dataset from 534,968 sequences to 482,974 sequences. Of those, 18,797 are archaea and 464,177 bacteria.

###SILVA taxonomy to NCBI taxonomy mapping  
The ARB-SILVA database offers its own taxonomic classification, along with NCBI taxonomic identifiers.
Analysis of these found a small fraction of taxonomic inconsistencies, where distantly related NCBI taxonomic identifiers were assigned to closely related sequences, in conflict with the SILVA taxonomic assignments.

Taxonomic inconsistency example (EMBL classification):  

    AYZX01115664 classified as "3555", a eukaryote, called Beta vulgaris subsp. vulgaris
    DQ257424 classified as "124798", a bacterium called Microbacterium phyllosphaerae.

The alignment of the SSU results in a 100% match, in that the DQ257424 is a perfect 1379 long subset of the 1505 long AYZX01115664 SSU. A conservative classification would end up being 'root'. The silva taxonomy classifies both DQ257424 and AYZX01115664 as Microbacterium, resolving the inconsistency.

For that reason, we performed another mapping of the taxonomic classification by SILVA to the NCBI taxonomy, as in 5, where the assigned taxon ID is the taxon corresponding to the lowest common ancestor of the two taxonomic paths assigned in SILVA and NCBI, respectively. Missing taxon IDs on otherwise consistent taxonomic paths are ignored. 

For example, AB004755 is of the group Escherichia-Shigella in SILVA, specifically of the lineage

    Bacteria;Proteobacteria;Gammaproteobacteria;Enterobacteriales;Enterobacteriaceae;Escherichia-Shigella;Raoultella planticola

The group 'Escherichia-Shigella' is not known in the NCBI taxonomy, but the lineages are otherwise consistent. Therefore the mapping will result in assignment of taxon ID '575', Raoultella planticola.

If there are conflicts between taxonomies, higher level assignments, specifically to the taxon being the lowest common ancestor on the two taxonomic paths, are taken. For example, FJ268997 is assigned to 

    Bacteria;Proteobacteria;Gammaproteobacteria;Enterobacteriales;Enterobacteriaceae;Escherichia-Shigella;uncultured Stenotrophomonas sp.

in SILVA. This sequence belongs to the 'Xanthomonadales' order in the NCBI taxonomy, which is inconsistent with the rest of the SILVA lineage up to Enterobacteriales. Therefore, assignment to the first consistent NCBI taxon (the lowest common ancestor in both taxonomic paths) will be made, specifically to the class “Gammaproteobacteria”.

Overall, the back mapping generated NCBI taxonomic IDs for the following ranks: superkingdom: 938, phylum: 20770, class: 22602, order: 28459, family: 82789, genus: 199909, species: 127507.  In total, 482974 IDs were assigned.

* Preparing the reference sequence collection for mothur 6 analysis  
A distance matrix holding the distances between all pairs of reference sequences was created using the following mother commands:  

    'unique.seqs(fasta=<SILVA alignment file path>)'

    The 'unique.seqs' command generates a names file that maps identical sequences to a single sequence id.

    'remove.seqs(fasta=current, name=current)'

    Then, 'remove.seqs' is used to remove duplicate sequences.

    'dist.seqs(cutoff=0.06, processors=<available processors>, calc=onegap, countends=F)' 

    Finally 'dist.seqs' calculates the distance between all reference sequences, so that at a later time, these distances do not have to be calculated all over again every time new genomes are submitted and annotated. The pairwise relative distances of all sequences to each other were only saved in the distance matrix for pairs of sequences with no more than 6% sequence divergence, to save space (parameter cutoff). Testing different values, we found that those being higher than 8% required substantially larger amounts of disk space, while for our benchmark data sets (comprising 1,000 sequenced genomes with marker genes found) and newly generated genome collection it was highly unlikely that any new marker gene sequence was less similar than that to a sequence of the reference collection. Keeping the distances between all sequences would require more than a terabyte of space uncompressed in the format used by mothur. Calculating the distances between the reference sequences took a little more than a week using ~50 cores. This process generated a mothur alignment file, a mothur name file, a mothur distances file and a mapping file that maps the sequence IDs to NCBI IDs.

Recommended processing:  
Sequence names should be replaced with short unique ids before using mothur. Replacing the names drastically reduced the memory and hard drive space requirement.  

##Step 2. Finding and extracting marker genes
This is the first automated step in the taxonomic annotation pipeline (https://github.com/CAMI-challenge/MetagenomeSimulationPipeline) which was applied to the newly sequenced microbial genomes.
Marker genes were detected in the input genome sequences using HMMER (www.hmmer.org) and extracted based on the found locations within a genome.
Here, 'RNAmmer 1.2' (www.cbs.dtu.dk/services/RNAmmer) using HMMER2.0 7,8 with 16S profiles from 2006 was used, which we found to be more sensitive than using HMMER 3.0 9 10 11 with a reference collection from 2010. A minimum sequence length for further analysis of identified 16S sequences was set to 900 base pairs. Any sequence shorter than this was discarded, as highly conserved regions within a marker gene can get very high alignment scores, even for very distant relatives. The output of this step is a single FASTA formatted file containing all marker gene sequences. 

Practical advice:  
While it is possible to search for marker genes in reference genomes and use these for classification, too. It is likely unnecessary and substantially increases calculation time (alignment/clustering). The silva reference database is likely to already contain the majority of marker genes.

##Step 3. Alignment and clustering 
The alignment of the identified marker genes to the SILVA reference sequences (step 1.) was performed with mothur. Distances were calculated from global pairwise alignments generated with the parameter 'gotoh', and the onegap penalty for indel gaps, not counting ends. Mothur was then used to update the existing distance matrix with the values for the identified marker genes, as outlined above. The cutoff was the same as in step 1, which in our case is 0.06. Based on the genetic distance obtained for all marker genes, including the reference genes, an agglomerative clustering using the furthest neighbor algorithm was performed using 0.06 as cut-off for cluster determination.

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

The outputs of this procedure are clusters of 16S genes at multiple distances thresholds, up to the cutoff value. The precision parameter (set to 1000) specifies the distance steps that are considered, which meant that clusters were generated for every 0.001 increase in distance.

##Step 4. Annotation
Based on the clustering of marker genes, input genomes were then taxonomically classified, organized in OTUs and placed in novelty categories as follows: 

* Taxonomic classification  
Genomes were taxonomically classified based on the clusters they were placed in based on their 16S gene.
As clusters are available for multiple distances, the classification is performed using the first cluster distance setting in which the cluster allows an informative assignment, defined as following: 
Starting from a minimum distance of 0.02, a given cluster is inspected for the taxonomic labels of the included reference gene sequences. Then, the lowest ranking taxon on the respective taxon paths on which at least 90% of cluster reference sequences agree on, is assigned. If, for a given threshold and cluster, there is less agreement even at the rank of domain, the cluster at the next distance threshold is inspected, until a taxon assignment has been made.  

* Novelty category  
A novelty category reflects how closely a query genome is related to sequenced entire genomes in a reference database (as opposed to the depth of the taxonomic classification assigned). To this end, for every one of the newly sequenced genomes that were used for generation of the challenge data sets, we tested how many sequenced genomes were available in the assigned taxon from a reference collection of 14,957 draft and complete genomes that we compiled from NCBI RefSeq (microbial part), NCBI whole bacterial genomes, NCBI draft bacterial genomes and NCBI Human Microbiome Project. The search was started from the taxon assignment at the lowest assigned rank, e.g. the species rank, and by successively moving up the taxonomic path, e.g. to the ranks of genus, family, order, class, phylum and domain, respectively, in case no reference genome was found. If a genome was found, the novelty category assignment was to “new” rank visited below. For example, if a genome was classified on species level and a whole genome in the reference of the same species exists, the novelty was declared as 'new_strain'. If no reference genome of the same species was found, but there was a reference genome of a different species of the same genus, the novelty category will be 'new_species' and so on. 

* OTU inference  
The OTU assigned to each marker gene is simply the clustered group at the distance threshold of 3%, which is later used in the metagenome sample simulation.

* Output  
The output of the taxonomic classification pipeline is a metadata table mapping each genome to a numeric NCBI ID, a novelty category and an OTU membership (Supplementary Table 9). 

* Quality control  
A quality control of assembled genomes was performed based on tetranucleotide content analysis, to remove contaminated samples including multiple isolates were removed (24 genomes of the cultured isolates from environmental samples) and taxonomic analyses. The taxonomic assignments were manually inspected, and genome entries with multiple 16S marker gene assignments (48 of environmental genomes, 1 of culture collections) or no marker genes (28 of environmental genomes). The provided taxonomic classification of nine sequenced genomes from the culture collections were in conflict with the inferred ones on 'family' to 'phylum' level and thus these genomes were excluded. The taxonomic classification for the other culture collection genomes were assumed to be correct and used. This included 14 cases of minor taxonomic discrepancies on genus and species levels. This resulted in 388 of 464 genomes of cultured isolates from environmental samples and 301 of 311 of the genomes from the culture collections that were maintained. The novelty categorization was repeated for these genomes using their original taxonomic classifications.

The genetic sequences of 26 viruses, 240 plasmids and 332 unknown circular elements were manually assigned to these three groups that were used as OTU and taxonomic novelty categories for the analysis pipeline. 

#Metagenome simulation 
We created three kinds of simulated metagenome data sets in the CAMI challenge (Supplementary Table 5), 
a single sample data set of a low complexity community (40 genomes and 20 circular elements), 
a differential abundance data set with two samples of a medium complexity community (132 genomes and 100 circular elements) and 
two insert sizes and a time series data set with five samples from a high complexity community (596 genomes and 478 circular elements). 
All simulated paired-end sequencing with an Illumina HiSeq. 
For generation of the three data sets and their samples, the following steps were undertaken: 
After genome data validation (step 1), the community composition was designed according to specified criteria (step 2) and the metagenome data sets simulated (step 3). 
Creation of the gold standards (step 4) represents the last part of the pipeline. 
This analysis was automated with codes available at https://github.com/CAMI-challenge/MetagenomeSimulationPipeline.

##Step 1. Data preprocessing and validation
All sequences shorter than 1000 base pairs were removed from the provided genome assemblies and sequences validated to contain only valid characters. The input genomes can be draft genomes in fasta format and as such contained beside the bases GATC also ambiguous DNA characters such as 'RYWSMKHBVDN'.

## Step 2. Community Design

### Genome selection

In this step, a specified number of sequences (either circular elements or genomes) is selected according to certain criteria, see below, from all input sequences (e.g. circular elements or genomes) to generate a specific data set. All sequences of genomes and circular elements were assigned to only one of the three simulated  data sets. The random selection of genomes for a particular data set was guided based on their membership in novelty category (Taxonomic annotation step 4.) and OTUs: To increase taxonomic spread, for a specified overall number of genomes to be included in a particular data set, the selection algorithm attempts to draw the same number of genomes from each novelty category (new strain, new species, new genus, new family, new order). If a category does not have enough genomes to thus enable coming up with the specified genome number, more genomes are drawn from the other categories, in equal amounts, if possible. This is repeated until the specified number of genomes has been sampled. To model strain level diversity within a species, for every OTU, all available genomes are included in one particular data set up to five genomes at most. More than five genomes per OTU were only included, if the specified data set size requires more genomes to be added, that were not available otherwise. 

To increase strain level diversity in the data sets, a number of additional genomes were simulated with sgEvolver12, representing related strains to the genomes selected above (see below).  To this end, a genome was randomly chosen, and a strain number was drawn from a geometric distribution (p=0.3), which represented the number of related strains to be created for that particular genome. This was repeated, until the specified overall number strains to be generated was reached. For each of these genomes, sgEvolver simulated 40 strains, with an increasing genetic distance (in steps of 0.1%) to the preceding ones, up to a total distance of 4%. From the 40 strains, the specified strain number was randomly selected and added to the genome set.

Thus, 28 original genomes selected for the low complexity data set together with 12 simulated strains, resulted in an overall data set size of 40 genomes. Of the circular elements, 20 were added. The medium complexity dataset consists of 132 genomes, of which 13 were simulated and 100 circular elements. The high complexity dataset comprises 542 genomes, 54 simulated genomes and 478 circular elements (Supplementary Table 5).

### Creating the community abundances  
For data set simulation, genome and circular element abundance distributions are required for every data set. For the single sample data set, the abundance distribution was created by sampling 28 times (number of genomes) from a log-normal distribution with mu set to 1 and sigma to 2. For the medium complexity data set, reflecting a differential abundance experiment, two abundance samples of sizes 119 were drawn independently from a log-normal distribution with the same parameter settings. For the high complexity dataset, sampling from a log normal distribution 544 times with mu set to 1.5 and a sigma set to 1 was used initially. For the 5 consecutive samples, abundances for the next sample were calculated by sampling new values from the log-normal distribution, adding these to the previous value and dividing by two. The absolute abundance of the circular elements was set to be 15 times as high as the abundance of the microbial genomes, to replicate high natural plasmid abundances, with 20 circular elements sampled for the low complexity sample, 100 for the medium complexity and 478 for the high complexity one.  For each sample, a taxonomic profile for higher ranking taxa was calculated based on the genome abundance values and their taxonomic IDs.

##Step 3. Metagenome sample simulation
Based on the genome abundance distribution, the genome sizes and the specified metagenome sample output size, for every genome, the coverage in the simulated samples is calculated. The ART read simulator13 then generates tandem-oriented paired-end reads, sampling each genome proportionally to the specified abundance in the community. Paired end reads were simulated to represent Illumina data using a high throughput profile for 150 bp long reads. All reads were generated with a mean insert size of 270 bp and a standard deviation of 10%. The read simulation of the medium complexity dataset was run a second time using a mean insert size of 5000 bp using the same genome abundances as before. The size of every sample of each dataset was set to 15 Gb. Except for the samples with the insert mean size of 5000 bp, which were set to 5 Gb. Outputs of this step are for every sample of a data set, a FASTQ and a SAM file, which specifies the location of every read in the input sequences.

##Step 4. Creation of the gold standards and anonymization
A gold standard assembly was made with SAMtools 14 for each sample individually and for all samples of each dataset together, which included every sequence position with a coverage of at least one, respectively. Specifically, the SAM file obtained from the read simulation specifying the location of each read on the reference genomes was used with SAMtools for calculation of the per-site coverage. Sequences were then broken into gold standard contig sequences at zero coverage sites. The contig sequences were then labeled with a unique dataset and sample identifying prefix and an increasing index as suffix. In the last step, sequences of the simulated data sets were shuffled using the unix command 'shuf' and anonymized, thus creating the challenge data sets. 
