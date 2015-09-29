These is a list of all configuration options that are required for the pipeline to run.
Some options can be overruled by alternative command line arguments.

###[Main]

phase=
- Starting point of the simulation  
  0: Do it all  
  1: Only community design  
  2: Start with read simulation  

max_processors=
- Maximum number of available processors

dataset_id=
- Identifier used as prefix for sequence names and sample folder.

output_directory=
- Directory where the output will be stored.
- Will be created if it does not exists.
- Generated samples will be placed in their own folders inside this folder

temp_directory=
- Directory for temporary data

gsa=
- Generate perfect assembly based on simulated reads of each sample
- True/False/Yes/No

pooled_gsa=
- Generate perfect assembly based on simulated reads of all samples
- True/False/Yes/No

anonymous=
- Anonymize all sequences
- True/False/Yes/No

compress=
- Compress output data (0-9) with 9 being the strongest compression, but slow.

seed=
- An optional seed to get consistent results

###[ReadSimulator]
samtools=
- Path to executable
- Samtools (http://www.htslib.org/) takes care of sam/bam files.
- Version 1.0 or higher required!

art_illumina=
- Path to executable
- ART_Illumina (2008-2015) (Weichun Huang at whduke@gmail.com).
- Version 2.3.6 recommended!

art_error_profiles=
- Directory containing error profiles for ART_Illumina

profile=
- Supported ART Illumina profiles:  
  'mi': EmpMiSeq250R  
  'hi': EmpHiSeq2kR  
  'hi150': HiSeq2500L150R  

size=
- Simulated samples size in giga base pairs

type=
- Read simulator type (only ART is currently supported)
- The simulator to be used for the read simulation  
  'pacbio', 'art' (Illumina) or 'pirs' (Illumina).

fragments_size_mean=
- Mean size of fragment simulated by ART (read length depends on error profile)

fragment_size_standard_deviation=
- Standard deviation of the insert size, parameter for the read simulator.

###[CommunityDesign]
ncbi_taxdump=
- Directory with files of a ncbi taxdump

strain_simulation_template=
- Directory of strain simulation template (optional, required if trains are to be simulated)

number_of_samples=
- The amount of samples to be simulated.

number_of_communities=
- The amount of (sub)communities used for a sample.
- A sample can be made from several (sub)communities.  
  For example: Eukaryote / Bacteria / Archaea / Virus / Plasmid

###[community0]
Has to start with 0. Increment number to define more communities, but 'number_of_communities' has to be incremented , too.

metadata=
- Path to a meta data file
- Metadata table, required tab separated columns: genome_ID, OTU, NCBI_ID, novelty_category
- the order of the columns is not fixed!

id_to_genome_file=
- File with genome file locations.
- Contains, tab separated, genome id, path to genome file  
- Format: GENOME_ID \t FILEPATH \n
- The order of the columns is fixed

id_to_gff_file=
- File with genome gen annotation file locations.
- Contains, tab separated, genome id, path to genome file  
- Format: GENOME_ID \t FILEPATH \n
- The order of the columns is fixed

genomes_total=
- Total number of genomes to be used based on this community

genomes_real=
- Real number of genomes to be drawn from this community, rest will be simulated

max_strains_per_otu=
- For more diversity, strains are drawn from the same otu only up to a maximum.
- Maximum is exceeded if no other genomes available.

ratio=
- Base pair ratio between communities.
- If one has a ratio of 1 and the other a ratio of 2, the second will have twice the abundance
- A float number is accepted, too.

mode=
- Simulated kind of distribution
- Avaiable options:  
  replicates:  
  timeseries_lognormal:  
  timeseries_normal:  
  differential:  

log_mu=  
- mu of a log distribution  

log_sigma=  
- sigma of a log distribution
- sigma > 0
- influences shape (higher sigma -> smaller peak and longer tail)

gauss_mu=  
- mu of a gauss distribution

gauss_sigma=  
- sigma of a gauss distribution

view=
- View and confirm distribution (requires x-window)
- True/False/Yes/No
- Pipeline aborts if x-window not available