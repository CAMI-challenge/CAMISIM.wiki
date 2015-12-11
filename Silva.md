[Sivla](http://www.arb-silva.de/) offers a high quality ribosomal RNA database.
The genome annotation used an extraction, the N99 SILVA SSU 119 dataset of fully align sequences.
While the database offers ncbi taxonomic identifiers ([EMBL](http://www.ebi.ac.uk/)), encountered taxonomic inconsistencies caused high level classifications.
The genome annotation by clustering marker genes relies heavily on taxonomic consistency.
The taxonomy used by [Sivla](http://www.arb-silva.de/) on the other hand is based on their own clustering and is manually curated, too.
For that reason were the taxonomic classification by silver mapped back to the ncbi taxonomy [(Mitra et al., BMC Genomics 2011, Analysis of 16S rRNA)](http://www.biomedcentral.com/1471-2164/12/S3/S17).
The N99 dataset includes representative sequences that are maximally 99% identical to others, reducing the calculation burden.
Furthermore it was reduced to Archaea and Bacteria, excluding eucaryote, artificial and unidentified sequences.
This reduced the silva reference dataset from 534968 sequences down to 482974 sequences.

The mapping results in taxonomic ids of the following ranks:  

    superkingdom: 938
    phylum: 20770
    class: 22602
    order: 28459
    family: 82789
    genus: 199909
    species: 127507
    
    total: 482974

Of those 18797 are of Archea and 464177 Bacteria


In further processing, the sequence names were replaced with short internal ids and the relative pairwise distance of each sequence, calculated up to 6% relative distances to save space.
Replacing the names drastically reduced the memory and hard drive space requirement.
Keeping the distances between all sequences would still require more then terabyte of space uncompressed in the currently required format using mothur.
Pre-calculating the distances prevents them from being calculated every time a new set of marker genes is to be clustered with the references. Calculating the distances between the reference sequences alone took a little more than a week using ~50 cores.

##[EMBL](http://www.ebi.ac.uk/)
AYZX01115664 classified as "3555", a Eukaryota  
DQ257424 classified as "124798", a Bacteria  
The alignment of the SSU results in a 100% match, in that the DQ257424 is a perfect 1379 long subset of the 1505 long AYZX01115664 SSU.
This would cause trouble in a cluster based classification.
The silva taxonomy classifies both DQ257424 and AYZX01115664 as Microbacterium, resolving the inconsistency.

##Silva mapping
A perfect mapping is impossible as for example specific groups in NCBI might be a merged group in the silva taxonomy.  
AB004755 of the group Escherichia-Shigella:  

    Bacteria;Proteobacteria;Gammaproteobacteria;Enterobacteriales;Enterobacteriaceae;Escherichia-Shigella;Raoultella planticola

In this case, since all but 'Escherichia-Shigella' is known and part of a consistent lineage. Therefore tha mapping will result in '575', Raoultella planticola.
FJ268997:  

    Bacteria;Proteobacteria;Gammaproteobacteria;Enterobacteriales;Enterobacteriaceae;Escherichia-Shigella;uncultured Stenotrophomonas sp.

Here, the prediction will fall back to family level 'Enterobacteriaceae'. 'uncultured Stenotrophomonas sp.' can be mapped, but belongs to the 'Xanthomonadales' order which is inconsistent with the rest of the silva lineage.

###Mitochondria and Chloroplast
While both are part of cells considered part of Eukaryota, they are related to bacteria and classified as such.
Silva groups mitochondria as 'mitochondria', in the order of 'Rickettsiales'.
'mitochondria' which is unknown to NCBI as name and is mapped to 'Rickettsiales'  
CBTL0108600854:

    Bacteria;Proteobacteria;Alphaproteobacteria;Rickettsiales;mitochondria;Triticum aestivum (bread wheat)
