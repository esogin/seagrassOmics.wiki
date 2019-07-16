# Processing data with anvio
## Created: May 29, 2019
## Updated: July 15 2019

This wiki follows along with the tutorial instructions provided by Meren http://merenlab.org/2016/06/22/anvio-tutorial-v2/

### 1. Prepare database of contigs (e.g., coassembly file) 
```bash
conda activate anvio5
#Reformat fasta file of contigs and remove contigs with length less then 1000
#Keep bin names the same so that we can import other mapping data onto contigs database at end
anvi-script-reformat-fasta contigs.fa -o contigs-fixed.fa -l 1000 
mv contigs-fixed.fa contigs.fa
anvi-gen-contigs-database -f contigs.fa -o contigs.db -n "Sediment MG Database"
anvi-run-hmms -c contigs.db --num-threads 48
anvi-display-contigs-stats contigs.db  # only run if have ssh tunnel in place 
anvi-setup-ncbi-cogs #do only once
#Annotate assembly with cog categories, may be useful later on
anvi-run-ncbi-cogs -c contigs.db --num-threads 48
conda deactivate
```
### 2. Profile samples against contigs database 
This is where I am stuck. The profiling of the BAM files seems to not be working. Part of this is likely because I missed up the initialization step, I didn't need to run it because I had already sorted and indexed my bam files. Alternatively, this could have been an issue associated with the memory allocation on the machine. I would like to run a test to try to determine if I can solve this issue. 

general steps: 
* copy my test library A to data directory, I am assuming the bam file was created against the original contig database that was prepared in 1. ✅ 
* re-sort and index library using the anvi script -- make sure to save as a new name! ✅ 
* profile data using anvio with a min contig length of 100,000 bp. This will save a lot of time and is only for testing purposes. ✅ 

```bash
conda activate anvio5

cd /to/anvio/directory/
cp bam/3847_A.bam ./data/

# sort and index bam file (this time using anvio software to do)
anvi-init-bam data/3847_A.bam -o data/3847_A_sorted.bam

# run profiling on database only using really long contigs (this is a test to see if it is working)
anvi-profile -i data/3847_A_sorted.bam -c contigs.db --output-dir 3847_A_profile --sample-name profile_3847_A -T 1 --min-contig-length 100000;
```
This worked and I got the happy face signal. 

Next: 
* Scale profiling up for min contig length of 5000 bp
* Repeat steps with all samples
 

## Scaling Up

### 1. Initialize all BAM files  ✅ 
 
```bash
conda activate anvio5
libs=$(echo 3847_{A..I})
for i in $libs; do
	anvi-init-bam data/$i.bam -o data/"$i"_sorted.bam;
done
conda deactivate
```

### 2. Profile BAM files on high men computer 

Note: run in groups of three for scripts to balance server space vs. speed to get the job done. 
Started: 
*Example Script* 
```
#!/bin/bash
#
#$ -cwd
#$ -j y
#$ -S /bin/bash
#$ -pe smp 48
#$ -V
#$ -q main.q@@himem
## Profile with anvio

echo "job started: " 
echo "job ID: $JOB_ID"
date
hostname
echo "shell: $SHELL"
mkdir /scratch/sogin/tmp.$JOB_ID -p; 
rsync -a /opt/extern/bremen/symbiosis/sogin/Data/SedimentMG/processed_reads/libraries/library_3847/coassembly/binning_v2/anvio/ /scratch/sogin/tmp.$JOB_ID/
cd /scratch/sogin/tmp.$JOB_ID
conda activate anvio5
#Library A
anvi-profile -i data/3847_A_sorted.bam -c contigs.db --output-dir 3847_A_profile --sample-name profile_3847_A -T 1 --min-contig-length 5000;
anvi-profile -i data/3847_B_sorted.bam -c contigs.db --output-dir 3847_B_profile --sample-name profile_3847_B -T 1 --min-contig-length 5000;
anvi-profile -i data/3847_C_sorted.bam -c contigs.db --output-dir 3847_C_profile --sample-name profile_3847_C -T 1 --min-contig-length 5000;
conda deactivate
rsync -a /scratch/sogin/tmp.$JOB_ID/ /opt/extern/bremen/symbiosis/sogin/Data/SedimentMG/processed_reads/libraries/library_3847/coassembly/binning_v2/anvio/out_profiles/;
rm /scratch/sogin/tmp.$JOB_ID -R;
echo "job finished: "
date
```

UPDATE: anvio still not working with profiling. Not sure I understand exactly the error but I am going to go with a fresh start below and run anvio on the MPI server after processing some samples in Cologne for simplicity. 

## ANVIO Take-2
**In Cologne**
1. Reformat contigs database 
```
conda activate anvio5
#Reformat fasta file of contigs and remove contigs with length less then 1000
#Keep bin names the same so that we can import other mapping data onto contigs database at end
anvi-script-reformat-fasta contigs.fa -o contigs-fixed.fa -l 1000 
mv contigs-fixed.fa contigs.fa
```
2. Re-map library reads (using error corrected files) to get BAM files

Do in a for loop
```
libs=$(echo 3847_{A..I})
for i in $libs; do
lib=$i;
in1=/opt/extern/bremen/symbiosis/sogin/Data/SedimentMG/processed_reads/libraries/library_3847/$lib/assembly/spades/corrected/${lib}_highfreq_kmers_1.00.0_0.cor.fastq.gz
in2=/opt/extern/bremen/symbiosis/sogin/Data/SedimentMG/processed_reads/libraries/library_3847/$lib/assembly/spades/corrected/${lib}_highfreq_kmers_2.00.0_0.cor.fastq.gz
bbmap.sh in=$in1 in2=$in2 ref=contigs.fa covstats=bam/"$lib"_COVSTATS out=bam/"$lib".bam scafstats=bam/"$lib"_scafstats.txt statsfile=bam/"$lib"_stderr; 
done
```

**In MPI**
Copy contigs database and BAM files to MPI server with scp 
```scp sogin@cucumber.mpipz.mpg.de:/opt/extern/bremen/symbiosis/sogin/Data/SedimentMG/processed_reads/libraries/library_3847/coassembly/binning_v2/anvio_v2/contigs.fa ./```

3. Generate Contig database
```
anvi-gen-contigs-database -f contigs.fa -o contigs.db -n "Sediment MG Database"
#profile with hmm profiles 
anvi-run-hmms -c contigs.db --num-threads 64
anvi-setup-ncbi-cogs # only run once
anvi-run-ncbi-cogs -c contigs.db --num-threads 48
```

4. Profile BAM files across contig database


```
#prepare bam files for profiling
anvi-init-bam 3847_H.bam -o 3847_H_sorted.bam
anvi-profile -i bam/3847_H_sorted.bam -c contigs.db --output-dir 3847_H_profile --sample-name profile_3847_H -T 1 --min-contig-length 5000
```