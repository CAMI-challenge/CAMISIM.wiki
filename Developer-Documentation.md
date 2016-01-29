List of Python Modules:

##[[GenomeAnnotation|DevDoc-GenomeAnnotation]]  
   Annotation of genomes

   - [[MGExtract|DevDoc-MGExtract]]  
     Extracting SSU from a fasta formated file

   - [[MGCluster|DevDoc-MGCluster]]  
     Alignment to reference SSU and clustering.

   - [[MGAnnotate|DevDoc-MGAnnotate]]  
     Annotation of SSU based on a clustering.
     - [[MothurCluster|DevDoc-MGAnnotate#class-mothurcluster]]
     - [[TaxonomicCluster|DevDoc-MGAnnotate#class-taxonomiccluster]]
     - [[Novelty|DevDoc-MGAnnotate#class-novelty]]

##[[MetagenomeSimulation|DevDoc-MetagenomeSimulation]]  
  Simulation of metagenomes

   - [[CommunityDesign|DevDoc-CommunityDesign]]  
     Design of a artificial community.

     - [[GenomePreperation|DevDoc-GenomePreperation]]  
       Moving, cleaning and validating of genomes.

     - [[StrainSelector|DevDoc-StrainSelector]]  
       Select strains for the metagenome.

     - [[StrainSimulationWrapper|DevDoc-StrainSimulationWrapper]]  
       Simulation of strains.  

     - [[PopulationDistribution|DevDoc-PopulationDistribution]]  
       Draw abundances for selected and simulated strains.

   - [[ReadSimulationWrapper|DevDoc-ReadSimulationWrapper]]  
     Wrapper for ART_Illumina read simulator.

   - [[GoldStandardAssembly|DevDoc-GoldStandardAssembly]]  
     Combine simulated reads to contigs.
     - bamToGold.pl  

   - [[FastaAnonymizer|DevDoc-FastaAnonymizer]]  
     Anonymization of sequences.
     - fastastreamer.py  
     - anonymizer.py  

##Generic modules  
   Python modules that make life more easy.
   - Archive  
     Reading and writing compressed files.

   - MetaDataTable  
     Reading, writing and manipulation of metadata tables.

   - NcbiTaxonomy  
     Accessing a local taxonomy-dump of the ncbi taxonomy.
     
   - Validator  
     Validation of file paths, directories and permissions of executables.  
     Validation of fasta and fastq file formats.

   - configparserwrapper.py  
     Comfortable parsing of configuration files.

   - loggingwrapper.py  
     Managing of log messages.

   - parallel.py  
     Handling of parallel computations.

   - argumenthandler.py  
     Parsing command line arguments and those read from the configuration file.

   - projectfilefolderhandler.py  
     Handling of project folder and file locations.
