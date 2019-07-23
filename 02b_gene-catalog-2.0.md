## Reformulating the Gene Catalog Approach 
## Maggie Sogin 
## Created: July 23, 2019
## Updated: July 23, 2019


Note: sequences used to create the gene catalog were first dereplicated and clustered before moving before. Briefly, here are the commands below used to initiate this process as implemented in initial gene catalog scripts. 

```
vsearch --derep_fulllength allcontigs_renamed.fa --output clusters/rep_set.fa  --relabel group --relabel_keep
mmseqs easy-linclust clusters/rep_set.fa clusters tmp
```

##1. Remove short sequences from clustered rep set of sequences

```
reformat.sh in=clusters_rep_seq.fasta minlength=500 out=clusters_rep_500bp.fasta
reformat.sh in=clusters_rep_seq_500bp.fasta out=clusters_rep_seq_500bp_fixed.fasta addunderscore
```

##2. Call prodigal 

```
prodigal -i clusters_rep_seq_500bp.fasta -o genes/coords.gff  -a genes/orfs.faa  -p meta -d genes/genes.fa -f gff;
```

##3. Annotate
New idea for annotation pipeline: 

3a. Annotate with emapper.py
3b. Select genes with ec numbers matching to CAZYms
3c. Get genes out of catalog and re-annotate with run_dbcan
3d. If feeling ambition, annotate with Pfam categories 
3e. annotate with KEGG

##4. Re-map libraries to gene catalog (make sure to fix catalog names first)
##5. implement feature counts using a new SAF with merged results from the emapper pipeline and cazymes results