### Downloading the raw data
The raw RNAseq reads have been deposited at the [sequence read archive] (http://trace.ncbi.nlm.nih.gov/Traces/sra/). The relevant accessions (runs) are SRR4209871 to SRR4209890. Each run contains paired end reads from one tissue/replicate. To download the raw reads you can use the [SRA download tool] (http://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=software). With SRA toolkit in your system's path, downloading a single run resulting in the creation of two fastq files is achieved by running:

`fastq-dump --split-3 SRR4209871`

Repeat this for all 20 runs, preferably using some kind of loop structure. Then rename the files according to the information found in _SRAmetadata_ in the root of this repo. Then all fastq files should be moved to a folder named 1_merged.


### Trimming and re-pairing of reads
After downloading and renaming, for each pair of files the following action are performed:


1. reads are paired properly and single reads are collected in a separate file

2. reads are quality controlled and trimmed if necessary

3. unpaired reads (those which never had a mate and those which lost their mate during trimming) are collected again

Pairing of reads was performed using [Pairfq](https://github.com/sestaton/Pairfq) and trimming was performed using [trimmomatic] (http://www.usadellab.org/cms/?page=trimmomatic).

First a directory structure is created:

```
mkdir 2_synced  
mkdir 3_trimmed  
mkdir 3_trimmed/from_paired  
mkdir 3_trimmed/from_singleton  
mkdir final
```

Then reads are paired...

`/pathToPairfq/pairfq makepairs -s -f 1_merged/SAM_A_fwd.fastq -r 1_merged/SAM_A_rev.fastq -fp 2_synced/SAM_A_fwd_P.fastq -rp 2_synced/SAM_A_rev_P.fastq -fs 2_synced/SAM_A_fwd_S.fastq -rs 2_synced/SAM_A_rev_S.fastq`

and trimmed...
```
# properly paired reads
java -jar /pathToTrimmomatic/trimmomatic-0.36.jar PE 2_synced/SAM_A_fwd_P.fastq 2_synced/SAM_A_rev_P.fastq 3_trimmed/from_paired/SAM_A_fwd_P.fastq 3_trimmed/from_paired/SAM_A_fwd_S.fastq 3_trimmed/from_paired/SAM_A_rev_P.fastq 3_trimmed/from_paired/SAM_A_rev_S.fastq ILLUMINACLIP:/usr/NGS_tools/Trimmomatic-0.36/adapters/TruSeq2-PE.fa:2:30:10 TRAILING:3 MINLEN:30
# single reads
java -jar /pathToTrimmomatic/trimmomatic-0.36.jar SE 2_synced/SAM_A_fwd_S.fastq 3_trimmed/from_singleton/SAM_A_fwd_S.fastq  ILLUMINACLIP:/usr/NGS_tools/Trimmomatic-0.36/adapters/TruSeq2-PE.fa:2:30:10 TRAILING:3 MINLEN:30
java -jar /pathToTrimmomatic/trimmomatic-0.36.jar SE 2_synced/SAM_A_rev_S.fastq 3_trimmed/from_singleton/SAM_A_rev_S.fastq  ILLUMINACLIP:/usr/NGS_tools/Trimmomatic-0.36/adapters/TruSeq2-PE.fa:2:30:10 TRAILING:3 MINLEN:30
```

and collected in the final folder.
```
cat 3_trimmed/from_paired/SAM_A_fwd_S.fastq 3_trimmed/from_singleton/SAM_A_fwd_S.fastq > 4_final/SAM_A_fwd_S.fastq
cat 3_trimmed/from_paired/SAM_A_rev_S.fastq 3_trimmed/from_singleton/SAM_A_rev_S.fastq > 4_final/SAM_A_rev_S.fastq
mv 3_trimmed/from_paired/SAM_A_fwd_P.fastq 4_final/
mv 3_trimmed/from_paired/SAM_A_rev_P.fastq 4_final/
```

Repeat this for all 20 samples. To automate one could save the above code as a shell script and do something like `sed -i -e 's/SAM_A/SAM_B/g' bambooReadPrep.sh` before executing the script. If you run this as `./bambooReadPrep.sh > logSAM_A.txt 2>&1` you can also capture the logs from trimming.
This concludes preparation of the read files for alignment.



