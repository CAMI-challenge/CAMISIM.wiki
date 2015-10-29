Marker genes are found using [HMMER](http://hmmer.janelia.org/) and extracted based on the found locations.
Two options are available. [HMMER3.0](http://hmmer.janelia.org/) with a profile from 2010 and [RNAmmer 1.2](http://www.cbs.dtu.dk/cgi-bin/sw_request?rnammer) using [HMMER2.0](http://hmmer.janelia.org/) with a profile from 2006.
[RNAmmer 1.2](http://www.cbs.dtu.dk/cgi-bin/sw_request?rnammer) finds more marker genes, but is also slower compared to [HMMER3.0](http://hmmer.janelia.org/).
A minimum sequence length can be set and is 900 base pairs long by default.
Any sequence shorter than this is discarded.
Both are wrapper wiht script made by [Ying Huang, Paul Gilna and Weizhong Li](http://tools.camera.calit2.net/camera/meta_rna/index.htm).

#####Note:
It is possible to search marker genes in reference genomes and use these for classification. But this is likely unnecessary and only increasing calculation time (alignment/clustering). The reference database offered by [silva](http://www.arb-silva.de/) is likely to already include all marker genes.  
The wrapper for finding the marker genes is base on a script from [PhyloPythiaS+](http://arxiv.org/abs/1406.7123), but only the first step, finding marker genes, is used.

