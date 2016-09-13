# Downloading the raw data
The raw RNAseq reads have been deposited at the sequence read archive (<http://trace.ncbi.nlm.nih.gov/Traces/sra/>). The relevant accessions (runs) are SRR4209871 to SRR4209890. Each run contains paired end reads from one tissue/replicate. To download the raw reads you can use the SRA download tool (<http://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=software>). With SRA toolkit in your system's path, downloading a single run resulting in the creation of two fastq files is achieved by running:

`fastq-dump --split-3 SRR4209871`

Repeat this for all 20 runs, preferably using some kind of loop structure. Then rename the files according to the information found in SRAmetadata in the root of this repo.


# Trimming and re-pairing of reads
After downloading and renaming, for each pair of files the following action are performed:
1. reads are paired properly and single reads are collected in a separate file

2. reads are quality controlled and trimmed if necessary

3. unpaired reads (those which never had a mate and those which lost their mate during trimming) are collected again

Pairing of reads was performed using Pairfq (https://github.com/sestaton/Pairfq) and trimming was performed using trimmomatic (<http://www.usadellab.org/cms/?page=trimmomatic>)



