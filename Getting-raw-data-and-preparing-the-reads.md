# Downloading the raw data
The raw RNAseq reads have been deposited at the sequence read archive (<http://trace.ncbi.nlm.nih.gov/Traces/sra/>). The relevant accessions (runs) are SRR4209871 to SRR4209890. Each run contains paired end reads from one tissue/replicate. To download the raw reads you can use the SRA download tool (<http://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=software>). With SRA toolkit in your system's path, downloading a single run resulting in the creation of two fastq files is achieved by running:

`fastq-dump --split-3 SRR4209871`

Repeat this for all 20 runs, preferably using some kind of loop structure. Then rename the files according to the metadata to get more intuitive file names.


 

# trimming and re-pairing of reads


