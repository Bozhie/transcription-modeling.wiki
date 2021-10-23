# September 2021

### TODO: Transfer notes from Sept. Most notes were re: Orienting with CARC, reading material relevant to 3D genome folding and experimental methods, and getting familiar with software/packages useful for analysis.

## CARC Resources/Notes

# October 2021

## 10.21.2021

### Jupyter notebook Commit: Relationship between Expression and CTCF binding to TSS

**Questions:**
I am working on re-creating the relationship between differential expression and the CTCF binding TSS (Elphege Fig. 6 b), but I'm a little stuck. I built bedframes and did some intersections for finding the closest TSS for both RNA-seq and ChiP-seq data, so that I can compare the differential expression to the binding location of CTCF. I'm having trouble figuring out how to connect these two datasets. 
- Notes for two approaches in notebook

**Next Steps:**
Geoff Suggested the following:

For the Nora 2017 Fig. 6b, I think the easiest approach may involve pybbi: https://github.com/nvictus/pybbi. Sorry I forgot to mention that package!

This can extract the signal from a bigwig around a set of locations (here, the positions of TSS you parsed into RNA_seq_bf), either with BBIFile.stackup or bbi.stackup syntax. 

So this could involve:
0. Figuring out which bigWig they used for this figure.
1. expanding the TSS positions to be +/- 1kb 
2. feeding this to bbi stackup to extract a  #TSS  x #bins matrix of CTCF signal from the bigWig. 
3. sort the resulting matrix by RNA log-fold change (the other column) to get something that looks like 6b.  
4. visualize with matshow() or similar

The left part of (c) just looks like an average over all rows in that above matrix that are downregulated. 
For the right part of (c) we'd need to look up which set of motifs they were using. 


## 10.23.2021

**Todo:**
- Download pybbi https://github.com/nvictus/pybbi 
- Finally recreate Elphege 6 b-e
- Write other questions we could ask with this data
- What can we look at with Liu, Rao, Karissa's data?
- Read / find sources for inspo with quantifying changes in expression