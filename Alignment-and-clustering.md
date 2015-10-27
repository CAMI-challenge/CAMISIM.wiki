[Mothur](http://www.mothur.org/)
[silva](http://www.arb-silva.de/)

[Mothur](http://www.mothur.org/) is used to alignment found marker genes to a silva reference alignment of marker genes. After that, [Mothur](http://www.mothur.org/) calculates the genetic distances between all sequences and creates a clustering based on these distances.

##[Silva](http://www.arb-silva.de/) reference preparation
A [silva](http://www.arb-silva.de/) reference of aligned marker genes is reduced by removing artificial sequences, and sequences from eukaryotes.
The original sequence names are replaced with shorter identifier to reduce the hard drive space requirement.
Then, the genetic distances between all reference genes is calculated (onegap, not counting ends) as to not recalculate them every time the pipeline is run. This is very compute intensive and can take weeks.

##Alignment with [Mothur](http://www.mothur.org/)
Found marker genes are aligned to the [silva](http://www.arb-silva.de/) reference and the genetic distance of them to each other and the references is calculated. Distances are calculated using a global pairwise alignment, [gotoh](ftp://statgen.ncsu.edu/pub/thorne/bioinf2/gotoh.pdf) (onegap, not counting ends).

##Clustering with [Mothur](http://www.mothur.org/)
Based on the genetic distance all marker genes, including the reference genes, are clustered using a furthest neighbour algorithm. Others methods are also available to be used and can be set in the configuration file.
This step takes a lot of time. A multi core option is available, but the code splitting the data to be processed separately was further modified to significantly increase speed.
An original version of [Mothur 1.34.0](http://www.mothur.org/) does work, but it might take several days of calculation to get results even with ~50 cores.

##[Mothur](http://www.mothur.org/) clustering output
The output file of Mothur offers cluster at different distances up to a specific distance set in the configuration file. The difference between each distance is set to 0.001.