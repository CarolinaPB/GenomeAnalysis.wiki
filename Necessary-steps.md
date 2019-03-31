Step|Data|Process|Tool|Time|Cores
----|----|-------|----|----|-----
**Reads preprocessing**|Results of Ilumina - 175bp, 300bp, others|Trimming|**Trimmomatic**|1-10min per file|2
**Reads preprocessing**|Results of trimming - 175bp|Merge bp reads|**FLASH**|~120 secs for one million 100-bp long pairs
**Reads preprocessing**|All reads after trimming|Error correction|**Corrector_HA (SOAPdenovo)**|
**Reads preprocessing**|All reads after error correction|Removal of duplicate reads|**FastUniq**|
**Assembly**|Processed reads|Assembly|**SOAPdenovo**|1.5h|2
**Assembly post-processing**|Result from assembly|Fill gaps|**GapCloser**|
**Assembly post-processing**|Result from filling gaps|Estimate heterozygosity|**Burrows-Wheeler Aligner (BWA) and SAMtools**
**Assembly evaluation**|Result from assembly post-processing|Assembly evaluation (visualisation)|**MUMmerplot**|<5min|1
**Assembly evaluation**|Result from assembly post-processing|Assembly evaluation|**BCFtools**|~1h|1
-|-|-|-|-|-|
**Transcriptome preprocessing**|Raw RNA reads|Quality trimming + removal of adaptor seqs|**Trimmomatic**|
**Transcriptome assembly 1**|Preprocessed reads from all 3 replicates of each tissue/stage combination|Assembly|**Trinity**|1.5h|2
**Transcriptome assembly 2**|Preprocessed reads for all stages and tissues|Digital downsampling + assembly|**Trinity pipeline**|
-|-|-|-|-|-|
**Genome annotation**|Results from genome + transcriptome assembly|Annotation|**Maker2 pipeline**|1st round: 3.5h, next 30-60min|4
**Genome annotation**|Results from genome + transcriptome assembly|Align to genome|**Blast**
-|Result from alignment|Clear up intron/exon boundaries|Exonerate
**Differential expression analysis**| Raw seq reads + draft genome| Mapping|**TopHat**|5-30min/ file|2
**Differential expression analysis**|Raw reads|Read count|**HTSeq**|<5min|1
**Differential expression analysis**|Result from read count| Test for diff expression|DESeq2 (R)
**Differential expression analysis**|Results from diff expression tests (genes with p-vals adjusted for multiple testing(FDR)<0.01 in any of the analysis)|Clustering for similarly expressed genes|hclust (R)|




