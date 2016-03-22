The strain selection tries to maximize variation by various methods.
Part of the meta data of genomes must be the novelty category and [OTU](https://en.wikipedia.org/wiki/Operational_taxonomic_unit).

##Novelty Category
The novelty category should be groups based on how close they are related to known strains in reference databases.
An equal amount of strains is drawn from each category. In case
If an category has insufficient strains to draw from, more are drawn from the remaining categories.

##[OTU](https://en.wikipedia.org/wiki/Operational_taxonomic_unit)
Closely related strains are grouped into [OTU](https://en.wikipedia.org/wiki/Operational_taxonomic_unit).
If more strains are available than need to be drawn from a category, drawing many too closely related strains can be avoided by setting a maximum _max_strains_per_otu_ in the [[configuration file|Configuration-File-Options]].
Only if no other strains are available is the maximum is exceeded.
In such a case, strains are drawn at random from the pool of previously excluded strains.