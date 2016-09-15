# Preparing a reference sequence

Prior to alignment a bowtie2 index is created from the reference sequence. Got to the [bamboo genome database](http://www.bamboogdb.org/page/download.jsp) and fetch the file P.heterocycla-v1.0.Scaffold.masked.gz. Unzip it and copy it to a folder named _ref_. Then run:

`bowtie2-build ref/PH_refseq_maskScaf.fa ref/PH_refseq_maskScaf`

The actual alignment was carried out on the NIG cluster computer. You are invited to check out **bamboo_driverScript.sh** and **jobscriptTemplate.sh** in the **NIG_code** folder in this repo for the actual `qsub` commands. In short, for each tissue/replicate tophat2 was used like this:

```
tophat2 -o tophat2_TISSUE_REPLICATE ref/PH_refseq_maskScaf $fwdReads $revReads $singletons

```