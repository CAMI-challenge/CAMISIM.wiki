[MUMmer](http://mummer.sourceforge.net/).
###[[Annotation|Annotation]]
Based on the clustering of marker genes, genomes are taxonomically classified, organised in [otus](https://en.wikipedia.org/wiki/Operational_taxonomic_unit) and put in novelty categories. Their average nucleotide identity to reference genomes is also calculated if possible, using [MUMmer](http://mummer.sourceforge.net/).

##Classification
Genomes are classified based on the clusters they are found in. Since clusters are made for several distances, the classification can be done using the clusters at every distance.
Starting with a distance **classification_distance** given in the configuration file, and then increasing, the first successful classification is then chosen. Starting with the lowest distance leads sometimes to small clusters with only one reference, which if miss classified, would be bad.

If a marker gene of a genome is in a cluster together with reference genes, a taxonomy that 90% of sequences agree with will be the predicted classification of a cluster and for all marker genes in it.  
The 90% is arbitrary chosen. It is required because of taxonomic inconsistencies, else one wrongly classified reference can easily cause classifications of high ranks.

##Novelty categorisation
Novelty categorisation is based on the predicted taxon's rank. In practise, a high rank (phylum, order, class) in a cluster of low genetic distance can be a strong indicator for taxonomic inconsistencies.

##Average nucleotide identity
To lessen the calculation burden, only reference genomes with a marker gene within the same cluster as an unknown genome are compared.
In case only SILVA sequences are in a cluster, no comparison can be done.
The tool [MUMmer](http://mummer.sourceforge.net/) is used for the genome comparison.
Novelty predictions are made only for genomes with ani's better than 96%

  - ani > 96% same species
  - ani > 98% same strain
