Selects strains for the metagenome using given metadata of genomes.
##Input
* Metadata with available strains
  - genome id
  - otu id
  - novelty category
* Number of strains to be drawn
* Maximum number of strains allowed from the same otu.  
  Not strict. More strains from a otu can be drawn, if no other strains available.

##Output
* List of drawn genome id
