# January Wiki


## 12.14.22

Getting familiar
 - looking into options for downloading EMSEMBL--> RefSeq
   - emsembl perl API
   - most promising (for me): access SQL db directly: https://www.biostars.org/p/106470/ 


Todo:


 - move shared files  into genome folder

 - read/reacquaint with the different sleuth options


--->  plan of action for sleuth analysis:

1. download ensembl to refseq mapping

in /scratch/pokorny/ensembl_queries_downloads/mm9_ensembl_refseq_id.csv
--> maps ensembl cdna/transcript ids to refseq transcript ids

I see two options:
   1. simply add gene name to the transcriptional mapping from kallisto (the abundance file)
   2. redo kallisto alignments using the gene set (I don't think this makes sense though)

2.  generate sleuth models for comparison of time=0 to different time points for both WT and condition 

3. how to compare WT vs dCTCF?


mySQL query to download RefSeq transcripts (used for mapping of RNAseq data) to the ensembl cDNA sequences


next steps:

 - what exactly is the info we're getting out of kallisto vs sleuth
 - do some graphing and playing with kallisto tpms
   - what did the orig. paper do? what are tpms vs rpkm? can we create a similar sort of mapping?
 - move stuff to shared folder finally!
   - probably move the sql downloaded files into shared folder too. Or, maybe since these can be pulled so easily it doesn't matter? Maybe better in scratch