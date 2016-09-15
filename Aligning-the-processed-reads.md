# Preparing a reference sequence

Prior to alignment a bowtie2 index is created from the reference sequence. Got to the [bamboo genome database](http://www.bamboogdb.org/page/download.jsp) and fetch the file P.heterocycla-v1.0.Scaffold.masked.gz. Unzip it and copy it to a folder named _ref_. Then run:

`bowtie2-build ref/PH_refseq_maskScaf.fa ref/PH_refseq_maskScaf`

The actual alignment was carried out on the NIG cluster computer. You are invited to check out _bamboo_driverScript.sh_ and __jobscriptTemplate.sh__ in the _NIG_code_ folder in this repo for the actual `qsub` commands. In short, for each tissue/replicate tophat2 was used like this:

```
tophat2 -o tophat2_TISSUE_REPLICATE ref/PH_refseq_maskScaf $fwdReads $revReads $singletons

```
with $fwdReads $revReads $singletons giving paths to the reads prepared in the previous chapter.