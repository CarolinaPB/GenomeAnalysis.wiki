# _De novo_ Genome Assembly
In Genome assembly a large number of DNA sequence fragments is used to reconstruct the target genome. When talking about _de novo_ genome assembly, it is assumed there is no prior knowledge about that genome. There's no knowledge about the sequence length, layout or composition. 

Eckalbar et. al (2016) performed whole genome sequencing (WGS), RNA-seq and ChIP-seq on developing bat forelimbs and hindlimb at three developmental stages (CS15, CS16 and CS17). See [data](https://github.com/CarolinaPB/GenomeAnalysis/wiki/Data).  
Because of time constraints, only WGS and RNA-seq will be used in the following analysis.

The first step is to collect the DNA, break it up into small fragments and sequence it.  
For this assembly, whole genome assembly was performed
# Initial quality assessment
## Looking at the results from FastQC (DNA)
FastQC gives us a quick and simple way to check the quality of our reads.  
It generates a report that contains the results for several analysis.
### Per base sequence quality 
> Shows the aggregated quality score statistics at each position along all reads in the file   
The blue line is the median quality score at that position/window   
The red line within each yellow box represents the median quality score at that position/window

| ![Per base quality of sel2_SRR5819795.trim_2P](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/results/1_QC_dna/fastqc_results/sel2_SRR5819795.trim_2P_per_base_quality.png) | 
|:--:| 
| Figure 1. *Example of a per base quality graph for the trimmed DNA data (sel2_SRR5819795.trim_2P)* |



The per base quality graph for each sequence looks to be within what would be expected. The median quality score starts lower, rises and then drops over the length of the read. The distribution of the read quality mostly stays in the green area of the graph.

### Per base sequence content
> Shows the percent of bases called for each of the four nucleotides at each position across all the reads in the file.  
The proportion of the four bases should stay constant along the length of the read with each base ~25% or at least %A = %T and %C = %G.    
Warning - if the difference between A and T or C and G is greater than 10% at any position.   
Failure - if the difference between A and T or C and G is greater than 20% at any position. 

Most of the reads show a good per base sequence content. Some show a “Failure” or “Warning” 

### Per sequence GC content
Most of the sequences raised a warning or a failure.

### Per base N content
> Shows the percentage of bases at each position/window with no call

In all reads all bases were called.

### Sequence duplication levels

> Shows the degree of duplication for every sequence

Most sequences show some level of duplication.

### Overrepresented sequences

> List of sequences that appear more than expected in the file

Only sel2_SRR5819796.trim_1U.fastq.gz showed one overrepresented sequence: 
“TATCTATCTATCTATCTATCTATCTATCTATCTATCTATCTATCTATCTA“.
 This could represent a repetitive region.

### Adapter content
No significant adapter content found, as expected from Illumina reads.

### Kmer content

> Measures the count of each short nucleotide of length k (7 by default) starting at each position along the read. Kmers should be evenly represented across the length of the read.   
Shows a list of kmers that appear at a specific position more than what would be expected   
The plot shows the top most biased kmers

Most reads showed some degree of overrepresented kmers.



Adapted from:
* [FastQC tutorial and FAQ](https://rtsf.natsci.msu.edu/genomics/tech-notes/fastqc-tutorial-and-faq/)
* [FastQC analysis modules help ](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/)

# DNA Assembly  
## SOAPdenovo
SOAPdenovo is a novel short-read assembly method that can build a de novo draft assembly for the human-sized genomes. The program is specially designed to assemble Illumina GA short reads. It creates new opportunities for building reference sequences and carrying out accurate analyses of unexplored genomes in a cost effective way.
### Most relevant output files:
* .contig - contig sequences without using mate pair information. The final assembly of continuous sequence (only small gaps)
* .scafSeq - scaffold sequences (the final contig sequences can be extracted by breaking down scaffold sequences at gap regions)
* .scafStatistics - statistics information of final scaffold and contig

Adapted from [SOAPdenovo manual on Github](https://github.com/aquaskyline/SOAPdenovo2)
### Statistics summary:
-| Num |Size w/ gaps| Size w/o gaps | Mean size | Avg length of gap | 
--|--|--|--|--|--|
Scaffolds| 104456 | 28345253| 23980503| 271| 41
Contigs| 118342 | 24658637| 24658637 | 208| NA

* Number of contigs in scaffolds: 25477
* Number of contigs not in scaffolds(Singleton): 92865  
* Average number of contigs per scaffold: 2.2

[Full statistics](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/results/3_Assembly_soapdenovo_dna/output49.scafStatistics)
## Refine SOAPdenovo Assembly with GapCloser

GapCloser was used to try to improve the assembly made with SOAPdenovo by filling gaps.

[GapCloser manual](https://vcru.wisc.edu/simonlab/bioinformatics/programs/soap/GapCloser_Manual.pdf)

## SPAdes
### Most relevant output files
* .scaffolds.fasta - contains resulting scaffolds
* .contigs.fasta - contains resulting contigs

Contigs/scaffolds names in SPAdes output FASTA files have the following format:   

\>NODE_1_length_91776_cov_60.256713  

Where:
* 1 is the number of the contig/scaffold
* 91776 is the sequence length in nucleotides
* 60.256713 is the k-mer coverage for the last (largest) k value used.   
The k-mer coverage is always lower than the read (per-base) coverage.

# Assembly Evaluation
## QUAST
[QUAST](http://quast.bioinf.spbau.ru) was used to evaluate and compare the assemblies ran with SOAPdenovo (before and after using GapCloser) and SPAdes with the reference genome (assembly obtained by Eckalbar et al (2016) in *Transcriptomic and epigenomic characterization of the developing bat wing*). It's a tool that evaluates genome assemblies by computing several metrics. The assembly done with SOAPdenovo after using GapCloser will be referenced as SOAPdenovo-GapCloser.

### SOAPdenovo vs SOAPdenovo-GapCloser
I will start by comparing SOAPdenovo and SOAPdenovo-GapCloser.  
By analysing Figure B, it seems that using GapCloser slightly improves the SOAPdenovo assembly regarding the genome fraction(%) (total number of aligned bases aligned in the reference divided by the genome size), the duplication ratio (number of aligned bases in the assembly divided by number of aligned bases in the reference), the largest alignment, the total aligned length and the number of uncalled bases (Ns).  
Some of the metrics seem to be worse after using GapCloser, like the mismatches per 100kbp and the indels per 100 kbp.   
As expected, by using GapCloser (closes the gaps that appear during the assembly), the largest alignment and the total alignment length improved, and the number of Ns per 100 kbp decreased. It can also be observed that the number of contigs was reduced (some contigs were joined by GapCloser).  
By briefly visually comparing the assembly file from SOAPdenovo with the SOAPdenovo-GapCloser, it can be noted that the file corresponding to SOAPdenovo-GapCloser shows less and smaller gaps.   
Because SOAPdenovo-GapCloser seems like an improvement from SOAPdenovo, I'll use it for the rest of the analysis.

### SOAPdenovo-GapCloser vs SPAdes
As can be seen in Figure B, SPAdes seems to have the best results in almost all metrics. It has fewer but longer contigs than SOAPdenovo-GapCloser (2706 contigs vs 9665 in SOAPdenovo-GapCloser and the length of the largest contig is 91776 vs 16922 - Figure B and Figure A).  
SPAdes also shows a larger N50 (5771 in SPAdes vs 834 in SOAPdenovo-GapCloser)(Figure A and [full report](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/results/5_Quast/report.txt)). N50 is the contig length such that using longer or equal length contigs produces 50% of the assembly.  
The assembly done using SOAPdenovo-GapCloser resulted in a very high number of uncalled bases (N's) (21472 N's per 100kbp vs 210.7 in SPAdes - Figure B).

| ![Quast comparison](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/results/5_Quast/quast_reference_spades_soapdenovo_gapcloser.png) | 
|:--:| 
| Figure B. *Comparison statistics between the reference assembly and the assembly done with SOAPdenovo (with and without using gapcloser) and with SPAdes. SOAPdenovo_broken, SOAPdenovo_gapcloser_broken and SPAdes_broken are split versions of assemblies added by QUAST (split by continuous fragments of N's of length ≥ 10).* |

| ![Nx graph](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/results/5_Quast/Nx_plot.png) | 
|:--:| 
| Figure A. *Nx graph for SOAPdenovo, GapCloser (SOAPdenovo) and SPAdes. SPAdes has a much higher N50 than SOAPdenovo and GapCloser.* |

## MUMmer

NUCmer is used for the alignment of multiple closely related nucleotide sequences. In this project I used MUMmer to compare the genome I assembled with SOAPdenovo and SPAdes with the reference genome.

The following figures show plots comparing the assemblies with the reference (Figure E, Figure C and Figure D). 
When compared assemblies agree, a line or dot is plotted. The forward matches are displayed in red, while the reverse matches are displayed in blue. According to the [MUMmer manual](http://mummer.sourceforge.net/manual/) "If the two sequences were perfectly identical, a single red line would go from the bottom left to the top right".  

Figure E doesn't show major differences between the assembly done by SOAPdenovo before (A) and after using GapCloser (B). Both graphs seem almost identical, with B showing fewer dots.
 

| ![soap vs gapcloser](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/results/5_Result_nucmer/mummerplot_gaplocser_soapdenovo_new.png)| 
|:--:| 
| Figure E. *Plot comparing A) SOAPdenovo assembly with B) the same assembly after using GapCloser (using NUCmer and mummerplot). The reference is on the x-axis and the query (assemblies) is on the y-axis* |

Figure D shows a fairly straight line and fewer dots than Figure C.

| ![nucmer from gapcloser](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/results/5_Result_nucmer/gapcloser_mummer.png) | 
|:--:| 
| Figure C. *Plot comparing the SOAPdenovo-GapCloser assembly with the reference (using NUCmer and mummerplot). The reference is on the x-axis and the query (SOAPdenovo-Gapcloser result) is on the y-axis* |

| ![nucmer from SPAdes](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/results/5_Result_nucmer/spades_mummer.png) | 
|:--:| 
| Figure D. *Plot comparing SPAdes assembly with the reference (using NUCmer and mummerplot). The reference is on the x-axis and the query (SPAdes result) is on the y-axis* |

----
Looking at the results from QUAST and MUMmer, it seems like SPAdes produced a better alignment, which is corroborated by the results from Gurevich et al (2013)


# Transcriptome Assembly
## Trinity

# Genome Annotation
## Maker2
For the genome annotation I used Maker2, and used SNAP and AUGUSTUS as gene predictors.
The entire process is described in [this file](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/maker2_commands.txt).

Maker output:  

* .gff - contains all annotations and evidence alignments in GFF3 format. This is the important file for use with Apollo or GBrowse.
* .transcripts.fasta - contains the transcript sequencesfor MAKER produced gene annotations.
* .proteins.fasta files - contains the protein sequences for MAKER produced gene annotations.
* run.log - If you change settings and rerun MAKER on the same dataset, or if you are running a job on an entire genome and the system fails, this file lets MAKER know what analyses need to be deleted, rerun, or can be carried over from a previous run. One advantage of this is that rerunning MAKER is extremely fast, and your runs are virtually immune to all system failures.
* theVoid.NW_015504334.1 is a directory that contains raw output files from all the programs MAKER runs

# Genome Alignment

TopHat output:  
* accepted_hits.bam - A list of read alignments in SAM format. SAM is a compact short read alignment format that is increasingly being adopted. The formal specification is here.
* junctions.bed - A UCSC BED track of junctions reported by TopHat. Each junction consists of two connected BED blocks, where each block is as long as the maximal overhang of any read spanning the junction. The score is the number of alignments spanning the junction.
* insertions.bed and deletions.bed - UCSC BED tracks of insertions and deletions reported by TopHat. 
* Insertions.bed - chromLeft refers to the last genomic base before the insertion. 
* Deletions.bed - chromLeft refers to the first genomic base of the deletion.

# References
Gurevich, A., Saveliev, V., Vyahhi, N. & Tesler, G. 2013, "QUAST: Quality assessment tool for genome assemblies", Bioinformatics, vol. 29, no. 8, pp. 1072-1075.