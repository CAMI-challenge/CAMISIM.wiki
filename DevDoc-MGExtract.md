#Input
Required input

##rnahmm script
A wrapper around rna_hmm, which is a wrapper around Hmmer, rnammer.
It is based on a PPSplus script by Ivan Gregor, but was stripped of the PPS part.
Furthermore, it was expanded to be able to use rnammer.
Marker genes are searched and written to a file.
It requires a configuration file, containing tool locations and other a parameter like minimum sequence length.
It searches one genome at a time, but can and usually is called multiple time to handle many genomes at the same time.

##query genome
A list of unidentified genomes.
###locations
A file containing all genome location, identified bu a genome id.

##reference genome
A list of taxonomically identified genomes.
###locations
A file containing all genome location, identified by a genome id.
###taxid mapping
A file containing the taxonomic classification (ncbi id), identified by a genome id.

##reference markergene
Alternatively, if reference marker genes were already extracted previously, a file containing marker genes in fasta format can be given.

##marker gene type
By default 16S is used.

##processor pool
To speed things up, multi processing is supported.

##temporary storage
A directory for temporary storage can be given. If not, system default is used.
Unless one uses debug mode, it will be cleaned after all processes are done.


#Output
Expected output
###Marker genes
A fasta formatted file. A internal id is used as sequence id

###Internal id
A mapping of internal ids to original ids to, if known, a taxonomic classification (ncbi id)
It contains all ids, including those from the silva references, used later.

