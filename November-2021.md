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

### Resources
[(Bray 2016) Near-Optimal probabilistic RNA-seq Quantification](https://www.nature.com/articles/nbt.3519)
[sleuth walkthrough](https://pachterlab.github.io/sleuth_walkthroughs/trapnell/analysis.html)
[Kallisto getting started](https://pachterlab.github.io/kallisto/starting.html)

### Notes

* Starting new directory in pokorny/RNAseq
* Goal: follow the kallisto tutorial, using RNA-seq data from Rao 2017
    * Added transcriptome from [NCBI GRCm38](https://www.ncbi.nlm.nih.gov/assembly/GCF_000001635.20/) choosing the following download settings: REfSeq source database, filetype: CDS from genomic fasta, saved in `scratch/pokorny/genomic_annotations/mm10/genome_assemblies_cds_fasta.tar`
   * [SRA download](https://trace.ncbi.nlm.nih.gov/Traces/sra/?run=SRR6290499#) from the cloud might be another way to download raw fastq results from individual experiments
   * Tried to download [GSE106886_RAW.tar](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE106886) from Rao_2017, seems to be a huge file and tar -xv but lost remote connection while waiting.
   * Submitting unzip as a job (id: Submitted batch job 6543562)

