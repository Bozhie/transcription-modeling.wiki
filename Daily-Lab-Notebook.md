# September 2021

TODO: Transfer notes from Sept. Most notes were re: Orienting with CARC, reading material relevant to 3D genome folding and experimental methods, and getting familiar with software/packages useful for analysis.

## CARC Resources/Command-line Notes

**CARC Nodes**

transfer node: user@hpc-transfer1.usc.edu


# [[October 2021]]

## 10.21.2021

### Jupyter notebook Commit: Relationship between Expression and CTCF binding to TSS

**Questions:**
I am working on re-creating the relationship between differential expression and the CTCF binding TSS (Elphege Fig. 6 b), but I'm a little stuck. I built bedframes and did some intersections for finding the closest TSS for both RNA-seq and ChiP-seq data, so that I can compare the differential expression to the binding location of CTCF. I'm having trouble figuring out how to connect these two datasets. 
- Notes for two approaches in notebook

**Next Steps:**
Geoff Suggested the following:

> For the Nora 2017 Fig. 6b, I think the easiest approach may involve pybbi: https://github.com/nvictus/pybbi. Sorry I forgot to mention that package!

> This can extract the signal from a bigwig around a set of locations (here, the positions of TSS you parsed into RNA_seq_bf), either with BBIFile.stackup or bbi.stackup syntax. 

> So this could involve:
> 0. Figuring out which bigWig they used for this figure.
> 1. expanding the TSS positions to be +/- 1kb 
> 2. feeding this to bbi stackup to extract a  #TSS  x #bins matrix of CTCF signal from the bigWig. 
> 3. sort the resulting matrix by RNA log-fold change (the other column) to get something that looks like 6b.  
> 4. visualize with matshow() or similar

> The left part of (c) just looks like an average over all rows in that above matrix that are downregulated. 
> For the right part of (c) we'd need to look up which set of motifs they were using. 

### Paper/Resources

[CTCF as a multifunctional protein in genome regulation and gene expression](https://www.nature.com/articles/emm201533) 
* Describes different functions of CTCF, might be useful to reference to see how these different transcriptional regulation functions display in the data
* Knowing where CTCF binds vs the impact it has on transcription when binding there (or, binding that has unknown impact on gene regulation and vice-versa) will help when trying to track down new trends

[Collection: The 3D genome](https://www.nature.com/collections/rsxlmsyslk)
* A bunch of relevant papers here
* Looking at this one for inspiration: [Long-range enhancer–promoter contacts in gene expression control](https://www.nature.com/articles/s41576-019-0128-0)

## 10.25.2021

**Todo&Goals for this week**
- Download pybbi https://github.com/nvictus/pybbi 
- Finally recreate Elphege 6 b-e
- Write other questions we could ask with this data
- What can we look at with Liu, Rao, Karissa's data?
- Read / find sources for inspo with quantifying changes in expression
- Go through this tutorial https://colab.research.google.com/drive/17E4h5aAOioh5DiTo7MZg4hpL6Z_0FyWr#scrollTo=WNT_Au-dAP8a 

### Recreating Fig 6b & Using pybbi

**Purpose:** Following geoff's suggestions for trying to create aggregate data for sorting CTCF

**Notes:**
* It looks like 


## 10.26.2021

### Recreating Fig 6b (still)

**Notes/Questions:**
* How do I choose number of bins for stackup? 
`BBIFile.stackup(chroms, starts, ends, [bins [, missing [, oob, [, summary]]]]) -> 2D numpy array`
* * My understanding: stackup searches the BBIFile, and collects the values from the rows of the BBIFile that fit between the regions specified by `chroms, starts, ends`. So, if I do not specify number of bins, bins=length of [chroms,starts,ends] ?
* * Would I want these bins to be different for any reason?
* * from README: "Summary querying is supported by specifying the number of bins for coarsening. The summary statistic can be one of: 'mean', 'min', 'max', 'cov', 'std', 'or 'sum'. (default = 'mean')"
* * Maybe should choose 'sum'? 


**Issues**
* Trying to run BBIFile.stackup appears to crash the jupyter kernel
* * I was using the length of `closest_RNAseq_TSS_window` as the number of bins when it crashed instantly. Also tried with bins=10, but CARC moving slow in general. I had Kernel Crashed error when trying to read another file, but I think Geoff said it's because it's binary
`f = '/scratch/pokorny/Dixon_2012/GSE35156_GSM862723_hESC_HindIII_HiC.nodup.summary.txt'`

`boundary_regions = pd.read_table(f)`
`boundary_regions[0:10]`

### Recreating Fig 6c-e / searching for signal across other parameters

### Tutorial: 

https://colab.research.google.com/drive/17E4h5aAOioh5DiTo7MZg4hpL6Z_0FyWr#scrollTo=qVh9frJDgVQ-

## 10.27.21

**Todo**
* Read https://www.nature.com/articles/s41588-018-0295-5
* Maybe read https://www.nature.com/articles/s41576-019-0128-0 