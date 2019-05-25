## Visualize binning results 
## EM Sogin
## Created May 19,2019
## Updated: May 23, 2019

Description: Visaulize binning results with both GB tools to get cov. by gc stats and differential coverage. Also, experiment with anvio to see wha this tool can help with in terms of analyses. 

This page will focus on different ways to try to visualize bins from sediment metagenomes. 

1. With gbtools
2. With Anvio

### 1. With gbtools

Goal is to create differential coverage plots between inside and the edge of the seagrass meadows to better understand which MAGs are more abundant inside the meadow. Also, we can create gc - coverage plots colored by bin. 

First we need to prep the files for gbtools using the ```parse_bin_fasta_files.pl``` script that is part of the gbtools package. This works really well if you have a list of bins (file names) and bin ids. I split the lists up by high taxonomic groups to facilitate visualization so we are not trying to plot all bins at once. 

general call: 
``` ~/tools/genome-bin-tools-master/accessory_scripts/parse_bin_fasta_files.pl -i archaea.bins -o archaea.bins.table.tsv ```

We also need to reformat covstats files from the mapping. See gbtools [wiki](https://github.com/kbseah/genome-bin-tools) on best practices. 

Then we can start R and run the following commands for each bin set: 

```R
library(gbtools)
files<-list.files(pattern="*COVSTATS", recursive=T, include.dirs=T)
#Import covstats files 
d <- gbt(covstats=c("covstats/3847_A_COVSTATS", "covstats/3847_B_COVSTATS", "covstats/3847_C_COVSTATS","covstats/3847_D_COVSTATS","covstats/3847_E_COVSTATS", "covstats/3847_F_COVSTATS","covstats/3847_G_COVSTATS", "covstats/3847_H_COVSTATS","covstats/3847_I_COVSTATS"))
summary(d)
d.bins.archaea<-importBins(x=d, file="data/archaea.bins.table.tsv", to.list=T)

libs<-c('3847_A','3847_B','3847_C','3847_D','3847_E','3847_F','3847_G','3847_H','3847_I') 

bl<-list(d.bins.acido,d.bins.actino, d.bins.alpha, d.bins.alpha.kilo,d.bins.alpha.rhizo,d.bins.alpha.rhodo,d.bins.archaea,d.bins.bact,d.bins.desulfo,d.bins.gamma.gr1,d.bins.gamma.gr2,d.bins.gamma.gr3,d.bins.gamma.gr4,d.bins.gamma.pseudomonadales,d.bins.myo,d.bins.other,d.bins.other2)
lists<-c('acido','actino','alpha','alpha.kilo', 'alpha.rhizo','alpha.rhodo','archaea','bacteroida','desulfobacteria','gamma_gr1','gamma_gr2','gamma_gr3','gamma_gr4','gamma_pseudomonadales', 'myxococcota','other','other2')

# Create plots for all lists --> inspect plots
for (l in 1:length(bl)){
pdf(file=paste("gc_cov_plot_",lists[l],sep='',".pdf"),width=15, height=15)
par(mfrow=c(3,3))
	for(i in 1:9){
		multiBinPlot(d, bins=bl[[l]], binNames=names(bl[[l]]),slice=i,cutoff=10000, main=libs[i],legend=T, ylim=c(0.0001,1E3))
	}
	dev.off()
}

#Do differential coverage plots for all bins
#Edge vs. In
for (l in 1:length(bl)){
pdf(file=paste("diff_cov_plot_",lists[l],sep='',".pdf"),width=15, height=15)
par(mfrow=c(3,3))
#Edge slice 4
multiBinPlot(d, bins=bl[[l]], binNames=names(bl[[l]]),slice=c(4,7),cutoff=10000,legend=F, ylim=c(0.0001, 1E03),xlim=c(0.0001, 1E03))
abline(0,1)
multiBinPlot(d, bins=bl[[l]], binNames=names(bl[[l]]),slice=c(4,8),cutoff=10000,legend=F,ylim=c(0.0001, 1E03),xlim=c(0.0001, 1E03))
abline(0,1)
multiBinPlot(d, bins=bl[[l]], binNames=names(bl[[l]]),slice=c(4,9),cutoff=10000,legend=F,ylim=c(0.0001, 1E03),xlim=c(0.0001, 1E03))
abline(0,1)
#Edge slice 5
multiBinPlot(d, bins=bl[[l]], binNames=names(bl[[l]]),slice=c(5,7),cutoff=10000,legend=F,ylim=c(0.0001, 1E03),xlim=c(0.0001, 1E03))
abline(0,1)
multiBinPlot(d, bins=bl[[l]], binNames=names(bl[[l]]),slice=c(5,8),cutoff=10000,legend=F,ylim=c(0.0001, 1E03),xlim=c(0.0001, 1E03))
abline(0,1)
multiBinPlot(d, bins=bl[[l]], binNames=names(bl[[l]]),slice=c(5,9),cutoff=10000,legend=F,ylim=c(0.0001, 1E03),xlim=c(0.0001, 1E03))
abline(0,1)
#Edge Slice 6
multiBinPlot(d, bins=bl[[l]], binNames=names(bl[[l]]),slice=c(6,7),cutoff=10000,legend=F,ylim=c(0.0001, 1E03),xlim=c(0.0001, 1E03))
abline(0,1)
multiBinPlot(d, bins=bl[[l]], binNames=names(bl[[l]]),slice=c(6,8),cutoff=10000,legend=F,ylim=c(0.0001, 1E03),xlim=c(0.0001, 1E03))
abline(0,1)
multiBinPlot(d, bins=bl[[l]], binNames=names(bl[[l]]),slice=c(6,9),cutoff=10000,legend=T,ylim=c(0.0001, 1E03),xlim=c(0.0001, 1E03))
abline(0,1)
dev.off()
}


#Do differential coverage plots for all bins
#Out vs. In
for (l in 1:length(bl)){
pdf(file=paste("diff_cov_plot_",lists[l],sep='',".pdf"),width=15, height=15)
par(mfrow=c(3,3))
#Out slice 1
multiBinPlot(d, bins=bl[[l]], binNames=names(bl[[l]]),slice=c(1,7),cutoff=10000,legend=F, ylim=c(0.0001, 1E03),xlim=c(0.0001, 1E03))
abline(0,1)
multiBinPlot(d, bins=bl[[l]], binNames=names(bl[[l]]),slice=c(1,8),cutoff=10000,legend=F,ylim=c(0.0001, 1E03),xlim=c(0.0001, 1E03))
abline(0,1)
multiBinPlot(d, bins=bl[[l]], binNames=names(bl[[l]]),slice=c(1,9),cutoff=10000,legend=F,ylim=c(0.0001, 1E03),xlim=c(0.0001, 1E03))
abline(0,1)
#Out slice 5
multiBinPlot(d, bins=bl[[l]], binNames=names(bl[[l]]),slice=c(2,7),cutoff=10000,legend=F,ylim=c(0.0001, 1E03),xlim=c(0.0001, 1E03))
abline(0,1)
multiBinPlot(d, bins=bl[[l]], binNames=names(bl[[l]]),slice=c(2,8),cutoff=10000,legend=F,ylim=c(0.0001, 1E03),xlim=c(0.0001, 1E03))
abline(0,1)
multiBinPlot(d, bins=bl[[l]], binNames=names(bl[[l]]),slice=c(2,9),cutoff=10000,legend=F,ylim=c(0.0001, 1E03),xlim=c(0.0001, 1E03))
abline(0,1)
#Out Slice 6
multiBinPlot(d, bins=bl[[l]], binNames=names(bl[[l]]),slice=c(3,7),cutoff=10000,legend=F,ylim=c(0.0001, 1E03),xlim=c(0.0001, 1E03))
abline(0,1)
multiBinPlot(d, bins=bl[[l]], binNames=names(bl[[l]]),slice=c(3,8),cutoff=10000,legend=F,ylim=c(0.0001, 1E03),xlim=c(0.0001, 1E03))
abline(0,1)
multiBinPlot(d, bins=bl[[l]], binNames=names(bl[[l]]),slice=c(3,9),cutoff=10000,legend=T,ylim=c(0.0001, 1E03),xlim=c(0.0001, 1E03))
abline(0,1)
dev.off()
}
```

I used for loops to plot all libraries for each set of bins to make life a bit easier. 

**Overall impression:**

1. I identified 25 bins that showed higher abundance inside then at the edge of the meadow
2. These are really hard to plot all at once, need a different method to make it work. 
3. Look at Out vs. In bins as well (code modified above)

**New idea!**

Plot contig coverage for each bin of interest across libraries using a violin plot with ggplot2
Still take advantage of the info learned above with gbtools and the bin parser script developed by Brandon. 

workflow:

1. get columns of interest from covstats files
```bash
libs=$(echo 3847_{A..I}_COVSTATS)
for i in $libs; do cut -f 1,2,3 $i > "$i"_forR;done
```
2. import covstats files into R and associated with bins
```r
# Import COV Stats Files 
files<-list.files(pattern='forR',recursive=T, full.names=T)
LIBS<-c('3847_A','3847_B','3847_C','3847_D','3847_E','3847_F','3847_G','3847_H','3847_I')

#Read in covstats and paste into dataframe
covstats<-data.frame()
for (i in 1:length(files)){
lib_import<-read.table(files[i],header=T)
lib_import<-lib_import[which(lib_import$Length > 1000),]
lib_import$library<-LIBS[i]
covstats<-rbind(covstats, data.frame(lib_import))
}
# read bin files of meadow bins 
bins<-read.table('data/meadow.bins.tsv', header=F)
colnames(bins)<-c('name','contigID')

#match to names
covstats$name<-bins[match(covstats$ID,bins$contigID),'name'] 
covstats2<-covstats[complete.cases(covstats),]

#Save for plotting
write.csv(covstats2,'results/annotated_covstats.csv')
```

Next steps: 

1. Develop lists of In, Edge, Out bins across libraries 
2. Investigate meadow bins in greater detail
3. Check to see if meadow bins align with predicting from 16S Reads. 


Other Options for visualization: 

1. Try Vizbin [here](http://claczny.github.io/VizBin/) (but not really what I want... just saying)
2. Try anvio (see below for implementation)


### 2. With Anvio

Basically this takes some time to adapt and will need to figure out a way to get across the ssh but not impossible. Keep working on in background

```bash
conda activate anvio5
#Reformat fasta file of contigs and remove contigs with length less then 1000
#Keep bin names the same so that we can import other mapping data onto contigs database at end
anvi-script-reformat-fasta contigs.fa -o contigs-fixed.fa -l 1000 
mv contigs-fixed.fa contigs.fa
anvi-gen-contigs-database -f contigs.fa -o contigs.db -n "Sediment MG Database"
anvi-run-hmms -c contigs.db --num-threads 48
#anvi-display-contigs-stats contigs.db  # only run if have ssh tunnel in place 
#anvi-setup-ncbi-cogs #do only once
#Annotate assembly with cog categories, may be useful later on
anvi-run-ncbi-cogs -c contigs.db --num-threads 48
#Initialize BAM files
bams=$(echo 3847_{A..I}_sorted.bam)
#for sample in $bams; do anvi-init-bam bam/$sample -o $sample; done
#Profile BAM files
bams=$(echo 3847_{A..I})
for i in $bams;do
	anvi-profile -i data/${i}_sorted.bam -c contigs.db --output-dir ${i}_profile --sample-name profile_"$i" -T 1;
done

conda deactivate
```