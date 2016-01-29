##Input
* mothur  
  Location of the mothur executable

* Silva reference
  - Sequence alignment of unique sequences  
    Aligned marker genes in fasta format.
  - Distances  
    Pairwise distances of all marker genes in column format.  
    Format: seq1 \t seq2 \t distance \n
  - Names  
    A name file created by mothur using _unique_ command of mothur on the sequence alignment.

* Query marker genes  
  A fasta formatted sequence file 

* Distance cutoff  
  Value between 0-1. 1 means all distances will be saved. Saving all distances can easily require more than 1 terabyte of disk space and is not recommended.
  A value of 0.08 to 0.1 is recommended.
* Precision  
  Clustering will save cluster at multiple distances up to the distance cut off.  
  The size of the steps between these clusterings can be set with 'Precision'  
  A precision of '1000' means that every 0.001 a clustering is saved.  
  A precision of '100' means that every 0.01 a clustering is saved.  
* Clustering method
  - 'average'  
    Seems to only work with a Distance cutoff of 1.0
  - 'furthest'
  - 'nearest'

* Multi processing  
  Amount of available processors.

* Temporary storage  
  Directory for temporary storage.

##Output
* Clustering file in [mothur format](http://www.mothur.org/wiki/Cluster)
