##Input
* Dictionary of genome id to genome file path.  
* Output directory where all cleaned up genome files are to be stored.  
* Minimum sequence length of sequences. Short sequences will be discarded.
* List of sequence names. To keep sequence names unique, they care looked up if this list already contains a name. If a sequence name is not unique, it is renamed. All sequence names are added to the list.

##Output
* File containing a map of renamed sequences.  
Format: \<genome_id\> \t \<sequence_name\> \t \<unique_sequence_name\> \n
* Clean genomes files in output folder.
* Dictionary genome_id to file path mapping is overwritten with the new file paths.

##Notes
* Genome file format is assumed to be fasta.
* Sequence descriptions are removed.
* Renamed sequenced keep their original name but with an index added.