Week|Done|Step|Software|Run time|N cores|Status
----|----|-------|----|----|-----|-
W14|-|Poject planning|-|-|-|In progress
W14|W14|Trimming DNA|Trimmomatic|1-10min/ file|2|Provided
W14|W14|Trimming RNA|Trimmomatic|1-10min|2|Provided
W14|W14|Trimming RNA|Trimmomatic|1-10min|2|Complete
W14|W14|Quality control DNA|FastQC|1-10min|-|Complete
W14|W14|Quality control RNA|FastQC|1-10min|-|Complete
W14|-|Merge bp reads|FLASH|~120sec for one million 100-bp long reads|-|-
W14|-|Error correction| Corrector_HA (SOAPdenovo)|-|-|-
W14|-|Removal of duplicate reads|FastUniq|-|-|-
W15|W15|Genome Assembly|SOAPdenovo|1.5h|2|Complete
W15|W15|Genome Assembly|Spades|3h|6|Complete
W15|W17|Fill Gaps|GapCloser (SOAPdenovo)|-|-|Complete
W15|-|Estimate heterozygosity|Burrows-Wheeler Aligner and SAMtools|-|-|-
W15|W18|Assembly evaluation|nucmer + MUMerplot|< 5min|1|Complete
-|W19|Assembly evaluation|QUAST|< 5min|-|Complete
W15|-|Assembly evaluation|BCFtools|~1h|1|-
W16|W17|Transcriptome assembly|Trinity|1.5h|2|Complete
W17|W20|Annotation|Maker2|1st round:3.5h, following rounds:30-60min|4|Complete
W18|-|Alignment|BLAST|-|-|-
W18|-|Mapping (GWS)|BWA|1.5h|2|-
W18|-|Mapping (ChIP-seq)|BWA|~2 min|2|-
W18|-|Mapping|TopHat|5-30min|2|-
W18|-|Read count|HTSeq|< 5min|1|-
W19|-|Tests for differential expression|DESeq2 (R)|-|-|-
W19|-|Clustering for similarly expressed genes|hclust (r)|-|-|-