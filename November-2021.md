# 11.02.2021

## Using mm9 RefSeq for TSS analysis

**Purpose:** Redoing analysis using actual TSS

**Process/Notes:** 
* Using the RefSeq GTF files downloaded from UCSC browser, find TSS
   * Simply took the first index of all the transcripts in the file, depending on the strand/orientation
* Repeating scatter-plot and mapping by index method from last time, looks like a tighter relationship/much less outliers
   * Also noticed that using bioframe to find closest overlap between transcripts and TSS, >90% of them had a distance of 0 (makes sense)

[[images/20211102_TSS_v_CTCF_scatter_redo.png]]

* TSS binning with pybbi
   * Should be able to just use the TSS windows build from 
   * If they're from the same genome, then the stackup should filter according to the windows (I think this means we don't need to match / filter back from TSS)
   * ISSUE: Still received error `ValueError: Start exceeds the chromosome length, 15902555.` 

# 11.03.2021

## Explorations of sleuth-Kalliso

### Notes from reading
[(Bray 2016) Near-Optimal probabilistic RNA-seq Quantification](https://www.nature.com/articles/nbt.3519)

