#Module MGAnnotate 
For the annotation of marker genes.

##Class MothurCluster
Reading [cluster file](http://www.mothur.org/wiki/Cluster) from Mothur.

##Class TaxonomicCluster
Taxonomic classification using cluster.

##Class Novelty
For Novelty categorization.

##Input
* NCBI taxonomy  
  Mysql database dump from the NCBI website.

* Nucmer  
  From [MUMmer](http://mummer.sourceforge.net/), a genome alignment tool.

* Genomes
  - Query  
    File with the location of genomes
  - Reference  
    File with the location of genomes
  - Internal ID map
    File with the internal ids of query genomes, reference genomes and silva references.  
    It contains the taxonomic classification of the references.
* Clustered Marker genes  
  Clustering file using [format of Mothur](http://www.mothur.org/wiki/Cluster).

##Output
* Meta data table with annotated query genomes.