# File preparation
The output from tophat2 is used to quantify gene expression based on alignments found in the _accepeted_hits.bam_ files. Alignments will be found in separate folders for each tissue/replicate.
We are using the R package [Rsubread](https://bioconductor.org/packages/release/bioc/html/Rsubread.html) for quantification and [Biostrings](https://bioconductor.org/packages/release/bioc/html/Biostrings.html) for making fasta headers parsable. 

Rsubread  requires genomic features (transcripts) to be described in a dataframe. Head over to [bamboo genome database] (http://www.bamboogdb.org/page/download.jsp) again and fetch the file **P.heterocycla-v1.0.CDS-DNA.gz**. Unzip it and put it in your R working directory. The fasta headers in this file contain information describing the genomic features.

The actual code to quantify transcripts is found in [bamToCounts.R](https://github.com/StefanReuscher/youngBambooShootsRNAseq/blob/master/R_scripts/bamToCounts.R) in the folder _R_scripts_ in this repo.

The concludes the generation of raw count data. Next, the raw counts are used to analyse gene expression in a biological context.
