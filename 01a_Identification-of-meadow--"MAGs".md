## Identification of meadow mags
### EM Sogin 
### Created: May 27, 2019
### Updated: May 28, 2019

Following the creation of a visualization pipeline to help identify sediment metagenomic bins that occurred inside, at the edge and outside seagrass meadows, I filtered the bins in two different ways to help identify bacteria/archaea taxa that occur inside the meadow and are less abundant (and most of the time absent) outside the meadow. 

General pipeline: 
1. As in the visualization wiki page, I visualized the coverage of each contig for each bin as a dot plot. 

![](https://github.com/esogin/seagrassOmics/blob/master/example_visualization.png?raw=true)

2. I used a 1-way ANOVA model across the average coverage of each bin for each sample to test if habitat had an influence on the coverage of each bin. (model formulation in R: ```aov(log(mean+1) ~ Habitat, data=.)``` The p-values were adjusted using the BH method. 

3. If the model was significant, I ran a Tukeys HSD test for each bin and used the results to determine if the bin occurred in what habitat. 

4. If the model wasn't significant, I investigated the visualization results to determine if it was possible to determine which habitat the bin originated from. The issue is sometimes a bin (especially a meadow bin) only occurs in 1 of the 3 samples, this is likely because there is more heterogeneity inside the meadow then outside the meadow. 

In total, I was able to identify 20 bins that occurred inside the meadow in comparison to the edge/ outside the meadow. 

Next Steps for Bins: 

1. determine which ASV's they are most closely related to in the 16S dataset by comparing the GTBTK taxonomy results ✅ 
2. Run bins through antiSMASH ✅ 
3. Run bins through prokka 
4. Take ASV's associated with meadow bins, map Illumina libraries against meadow bins to determine which tags are more likely the ASV of interest (99% accuracy!!!)
5. Get HGV to build me a 16S tree from the ASV tags of interest (identified above)
6. Get COG profiles of in-edge-out bins and do some sort of comparison of habitats for each category
7. Generate separate plots (in - edge - out) for all bins, and denote bins that only occur in one sample, duplicated samples etc. ✅ 
8. Rename bins for each habitat by highest classification ✅ 