# 02c_annotation with run_dbcan
## Created: July 16 2019
## Updated: July 16 2019

Re-run dbcan on all bins so we have comparable results for all bins detected (even low quality ones). Filter out the low quality results afterwards. 

## 1. Call prodigal on all bins

```
#!/bin/bash
#
#$ -cwd
#$ -j y
#$ -S /bin/bash
#$ -pe smp 24
#$ -V
#$ -q main.q
## Annotate bins run dbcan 
echo "job started: " 
echo "job ID: $JOB_ID"
date
hostname
echo "shell: $SHELL"
mkdir /scratch/sogin/tmp.$JOB_ID -p; 
rsync -a /opt/extern/bremen/symbiosis/sogin/Data/SedimentMG/processed_reads/libraries/library_3847/coassembly/binning_v2/dastool_finalized_bins/result/prodigial/ /scratch/sogin/tmp.$JOB_ID/

bins=$(echo ls *fa)
for i in $bins; 
	do
		# run prodigial 
		prodigal -i bins/$i -o genes/${i%%.fa}_genes.fa -a proteins/${i%%.fa}_proteins.faa;
done

rsync -a /scratch/sogin/tmp.$JOB_ID/ /opt/extern/bremen/symbiosis/sogin/Data/SedimentMG/processed_reads/libraries/library_3847/coassembly/binning_v2/dastool_finalized_bins/result/prodigial/ 
rm /scratch/sogin/tmp.$JOB_ID -R;
echo "job finished: "
date
```

Copy proteins over to run_dbcan directory

## 2. Implement run_dbcan on all protein calls. 

```
#!/bin/bash
#
#$ -cwd
#$ -j y
#$ -S /bin/bash
#$ -pe smp 24
#$ -V
#$ -q main.q
## Annotate bins run dbcan 
echo "job started: " 
echo "job ID: $JOB_ID"
date
hostname
echo "shell: $SHELL"
mkdir /scratch/sogin/tmp.$JOB_ID -p; 

rsync -a /opt/extern/bremen/symbiosis/sogin/Data/SedimentMG/processed_reads/libraries/library_3847/coassembly/binning_v2/dastool_finalized_bins/result/run_dbcan/ /scratch/sogin/tmp.$JOB_ID/
bins=$(echo *.faa)
for i in $bins; do 
 python run_dbcan.py $i protein --out_dir ${i%%.faa}_output --dia_cpu 24 --hmm_cpu 24 --hotpep_cpu 24;
done
rsync -a /scratch/sogin/tmp.$JOB_ID/ /opt/extern/bremen/symbiosis/sogin/Data/SedimentMG/processed_reads/libraries/library_3847/coassembly/binning_v2/dastool_finalized_bins/result/run_dbcan/ 
rm /scratch/sogin/tmp.$JOB_ID -R;
echo "job finished: "
date
```
