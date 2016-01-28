#Module TaxonomicProfile
Based on a abundance file a taxonomic profile file is created according to the [CAMI (Taxonomic) Profiling Output Format](https://github.com/CAMI-challenge/contest_information/blob/master/file_formats/CAMI_TP_specification.mkd)
##Note
The abundance of the taxonomic profile is based on genome abundance, not the amount of nucleotides of a given strain.

##Input
* Metadata of genomes (file path)
* List of abundance file paths
* Output file path

##Output
* Taxonomic profile file files

#Module CommunityDesign
Clean up genome files, select strains, simulate artificial sub-strains and draw a genome distribution of samples.

##Class Community
A Community is not the sample community, but represents a sub group within a sample community.
For example, Bacteria, Archaea and Plasmids/Viruses could be split in subgroups, 'communities'.  
This class contains all information related to a community.
It also tries to validate given values.

##Class CommunityDesign

###Input
* Output path for taxonomic profiles
* [Community|DevDoc-CommunityDesign#Class-Community]
* Amount of samples to be simulated
* Metadata of genomes
* Directory with strain simulation template (Optional if nothing is to be simulated)

###Output
* Abundance files  
  Format: genome_id \t abundance
* [Taxonomic profiles](https://github.com/CAMI-challenge/contest_information/blob/master/file_formats/CAMI_TP_specification.mkd)
* Prepared genome files
* Split metadata of drawn strains and those that were not