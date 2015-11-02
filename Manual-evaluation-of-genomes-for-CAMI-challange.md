#JGI
The data from JGI included unassembled 310 genomes and a taxonomic classification.

##Taxonomic classification conflicts
After the JGI genomes were annotated using GenomeAnnotationPipeline, the classifications were compared with the classifications offered by JGI. 
Of the 310 genomes, 23 genomes got a classification inconsistent with each other.
Two genomes were classified differently on phylum level, one on class level and six on family level.
The rest disagreed on genus (10) or species (4) level.
The nine high ranking conflicts were looked into and seemed to be caused by taxonomic inconsistencies between the silva taxonomy and the ncbi taxonomy.
In order to not give an unfair advantage to tools using one or the other, these nine were excluded.

#MGI
Data received from MGI included unassembled 463 genomes, but no classification.
Of those some ~45 had several 16S marker genes that got conflicting classifications.
A kmer analysis of the genomes revealed anomalies in 74 genomes indicating contaminations.
Those with conflicting marker gene classifications were a subset of those 74 genomes.
All 74 were removed from the metagenome simulation.