[Sivla](http://www.arb-silva.de/) offers a high quality ribosomal RNA database.
The genome annotation used an extraction, the N99 SILVA SSU 119 dataset of fully align sequences.
While the database offers ncbi taxonomic identifiers ([EMBL](http://www.ebi.ac.uk/)), encountered taxonomic inconsistencies caused high level classifications.
The genome annotation by clustering marker genes relies heavily on taxonomic consistency.
The taxonomy used by [Sivla](http://www.arb-silva.de/) on the other hand is based on their own clustering and is manually curated, too.
For that reason were the taxonomic classification by silver mapped back to the ncbi taxonomy [\[X\]](find reference!).
The N99 dataset includes representative sequences that are maximally 99% identical to others, reducing the calculation burden.
Furthermore it was reduced to Archaea and Bacteria, excluding eucaryote, artificial and unidentified sequences.
This reduced the silva reference dataset from 534968 sequences down to 480531 sequences.

In further processing, the sequence names were replaced with short internal ids and the relative pairwise distance of each sequence, calculated up to 10%.
Replacing the names drastically reduced the memory and hard drive space requirement.
Pre-calculating the distances prevents them from being calculated every time a new set of marker genes is to be clustered with the references. Calculating the distances between the reference sequences alone took a little more than a week using ~50 cores.