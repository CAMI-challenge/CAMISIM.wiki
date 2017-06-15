When genomes are selected, various methods are used to maximize diversity.
Part of the meta data of genomes must be the novelty category and [OTU](https://en.wikipedia.org/wiki/Operational_taxonomic_unit).

## [[Novelty Category|Novelty Category]]
A novelty category reflects how close a genome seems to be related to known whole genomes in reference databases.
An equal amount of genomes is drawn from each category.  
In case a category has insufficient genomes to draw from, equally more are drawn from the remaining categories.  
Within a category genomes are drawn at random, unless too many are within the same [OTU](https://en.wikipedia.org/wiki/Operational_taxonomic_unit).

## [OTU](https://en.wikipedia.org/wiki/Operational_taxonomic_unit)
Closely related genomes are grouped into [OTU](https://en.wikipedia.org/wiki/Operational_taxonomic_unit).
Drawing many too closely related genomes is avoided by setting a maximum, _max_strains_per_otu_ in the [[configuration file|Configuration-File-Options]].
Only if no other genomes are available is the maximum is exceeded.
In such a case, genomes are drawn at random from the pool of previously excluded genomes.

## Strains
To increase the chance of getting closely related, genomes within an OTU are drawn at random until a given OTU maximum is reached. Alternatively multiple strains of a species can be simulate [[artificial strains|Strain-Simulation]] using [sgEvolver](http://darlinglab.org/).