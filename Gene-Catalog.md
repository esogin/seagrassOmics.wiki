# Gene Catalog Approach 
## EM Sogin 
## Created: May 19, 2019
## Updated: May 23, 2019

The goal of this approach is to created a gene catalog that can be used to map our libraries against in order to address the overall question: are there more sugar related genes inside then outside a seagrass meadow. 

**This page is divided into several parts: **
1. Dereplicate sequences, cluster sequences, call genes
2. Annotation 
3. Remapping 
4. Getting accurate featureCounts

## 1. Dereplicate sequences, cluster sequences, call genes

Before running these scripts, the assembles of all the individual libraries and the coassembly were combed into a single Fasta file. It was important to rename all the Fasta headers to avoid duplicates in the file names. Because there could be several of the same assembly, we first dereplicated the sequences using search. 

```bash
vsearch --derep_fulllength allcontigs_renamed.fa --output clusters/rep_set.fa  --relabel group --relabel_keep
```
Next, we wanted to cluster sequences together using vsearch uclust algorithm. However, this never completed in a reasonable time frame likely because we simply have too much data at hand. We choose to proceed instead with using mmseqs to cluster sequences based on proteins (https://github.com/soedinglab/MMseqs2). This was quite fast!

```bash
mmseqs easy-linclust clusters/rep_set.fa clusters tmp
```
From the clustered sequences, we called genes using prodigal. 
```
prodigal -i clusters/clusters_rep_seq.fasta -o genes/coords.gbk  -a genes/orfs.faa  -p meta -d genes/genes.fa
```

## 2. Annotation 

This I am struggling with the most. 
I am currently running Prokka, but I worry this will take a long time. 

A meta genome prokka call
```prokka clusters_rep_seq.fasta --outdir result --metagenome --cpus 48 --mincontiglen 500```


Instead, I would like to implement the CAZy database comparison. However, run dbcan fails on my dataset (too big), the hmmscaner appears to have worked but I am a bit concerned about the error message in the log file (```Error: Unexpected error 6 in opening hmm file caZy/dbCAN-fam-HMMs.txt.```)

Next steps in getting annotations: 

1. Try to re-implement the hmmscan option with the cazymes database. Start from scratch. 
2. Also compare gene library to other database (e.g., transporter database)

After I have the annotations: 
3. Assign gene calls to fasta headers in gene library (help???)

