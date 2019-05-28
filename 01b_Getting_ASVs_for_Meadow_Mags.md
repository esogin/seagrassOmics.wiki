## Input for 16S tree
### Created May 28, 2019
### Updated: May 28, 2019


We are now working with two datasets - full length 16S - and a set of 114 bins that originated from the same input samples. Both datasets have been annotated using the GBTCK tool kit so we can get the same taxonomic strings for the input data. 

Expected problem: Often times there are more full length ASVs associated to the same taxonomy. e.g., for the tax string: d__Bacteria;p__Desulfobacterota;c__Desulfobacteria;o__Desulfobacterales;f__BuS5;g__;s__ there are ~1000 ASV tags that correspond to that taxa string. 😒 

Working solution: 
Take the Fasta sequence from each of the ASVs that we can identify with the same string. Using the Illumina libraries, map the cleaned library reads to the 16S ASV sequences using a high identity threshold. Determine which ASV tag is located in what habitat to try to narrow down the number of sequences needed for the 16S tree(s).

To do: 

1. Match all taxonomy strings of meadow bins to ASV tags
2. Get fasta sequences of ASVs of interest
3. Map library reads to new Fasta file
4. Plot results  