### Obtaining the MAPMAN ontology data for rice.
The complete MAPMAN ontology for _Oryza sativa_ Nipponbare based on the IRGSP V1.0 reference genome (Osa_RAPDB_mapping) was obtained from the [MAPMAN](http://mapman.gabipd.org/web/guest/mapmanstore) website.

###Creating a new bamboo MAPMAN ontology
The MAPMAN ontology from rice was manually curated for some typos and control characters. Then every bamboo gene identifier was associated with a rice gene identifier based on the best BLASTN hit. This information was then used to build an ontology for bamboo. Only bamboo genes expressed in our dataset were retained, resulting in a suitable background set for enrichment analyses.  
The R script for creating the background set is named [buildMMbgSet_Rscript.R](https://github.com/StefanReuscher/youngBambooShootsRNAseq/blob/master/R_scripts/buildMMbgSet_Rscript.R) and is included in this repo. The background set itself in found in the _data_ folder as _bg_MM_PH_.

