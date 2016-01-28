#Module Anonymizer
Anonymizes single sequences, or paired sequences.

##Input
* Location for sequence id mapping file.  
New anonymous id to original id.
* Fasta/Fastq file location or stream of sequences

##Output
* Anonymized Fasta/Fastq file
* Sequence id mapping file

#Module FastaStreamer
Reading of a fasta/fastq file, or directory of several files, and streaming it as one stream.
Paired end read sequences are paired.

## Note
* Newline character is \0, not \n.  
This is done so shuffling works for groups of multiple lines.

##Input
* File or directory location

##Output
* Stream of sequences

#Module FastaAnonymizer
A wrapper for the streaming with [[FastaStreamer|DevDoc-FastaAnonymizer#module-fastastreamer]], shuffling with ['shuf' (unix)](http://linux.die.net/man/1/shuf) and the anonymization with [[Anonymizer|DevDoc-FastaAnonymizer#module-anonymizer]], of sequences.

##Input
* Fasta File path, or directory
* Output location for mapping file
* Output location for anonymized sequence file

##Output
* Mapping file
* Anonymized sequence file