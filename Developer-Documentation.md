* [[GenomeAnnotation]]  
   Annotation of genomes

   - [[MGExtract]]  
     Extracting SSU from a fasta formated file

   - [[MGCluster]]  
     Alignment to reference SSU and clustering.

   - [[MGAnnotate]]  
     Annotation of SSU based on a clustering.

* [[MetagenomeSimulation]]  
  Simulation of metagenomes

   - [[CommunityDesign]]  
     Design of a artificial community.

     - [[GenomePreperation]]  
       Moving, cleaning and validating of genomes.

     - [[StrainSelector]]  
       Select strains for the metagenome.

     - [[StrainSimulationWrapper]]  
       Simulation of strains.  

     - [[PopulationDistribution]]  
       Draw abundances for selected and simulated strains.

   - [[ReadSimulationWrapper]]  
     Wrapper for ART_Illumina read simulator.

   - [[GoldSdandardAssembly]]  
     Combine simulated reads to contigs.
     - bamToGold.pl  

   - [[FastaAnonymizer]]  
     Anonymization of sequences.
     - fastastreamer.py  
     - anonymizer.py  

* General  
   General Modules that make life more easy.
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
