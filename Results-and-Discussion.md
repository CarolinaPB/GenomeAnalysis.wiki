# _De novo_ Genome Assembly
In Genome assembly a large number of DNA sequence fragments is used to reconstruct the target genome. When talking about _de novo_ genome assembly, it is assumed there is no prior knowledge about that genome. There's no knowledge about the sequence length, layout or composition.

Eckalbar et. al (2016) performed whole genome sequencing (WGS), RNA-seq and ChIP-seq on developing bat forelimbs and hindlimb at three developmental stages (CS15, CS16 and CS17). See [data](https://github.com/CarolinaPB/GenomeAnalysis/wiki/Data).
Because of time constraints, only WGS and RNA-seq will be used in the following analysis.

The first step is to collect the DNA, break it up into small fragments and sequence it.
For this assembly, whole genome assembly was performed
# Initial quality assessment
## Looking at the results from FastQC
FastQC gives us a quick and simple way to check the quality of our reads.
It generates a report that contains the results for several analysis.
### Per base sequence quality
This section shows the aggregated quality score statistics at each position along all reads in the file.   
The blue line is the median quality score at that position/window.  
The red line within each yellow box represents the median quality score at that position/window

| ![Per base quality of sel2_SRR1719266.2 before (left) and after trimming (right)](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/results/1_QC_rna/sel2_SRR1719266_2_vs_sel2_SRR1719266_2P_trimming.png) |
|:--:|
|Figure 1. Per base quality of sel2_SRR1719266.2 (RNA-seq data) before (left) and after trimming (right) with Trimmomatic|

Figure 1 shows that trimming our data can have a large impact on the quality of our reads.  
With trimmint we are removing the low quality portions of our reads, while preserving the longer, high quality parts.

| ![Per base quality of sel2_SRR5819795.trim_2P](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/results/1_QC_dna/fastqc_results/sel2_SRR5819795.trim_2P_per_base_quality.png) |
|:--:|
| Figure 2. *Example of a per base quality graph for the trimmed DNA data (sel2_SRR5819795.trim_2P)* |


The per base quality graph for each sequence looks to be within what would be expected. The median quality score starts lower, rises and then drops over the length of the read. The distribution of the read quality mostly stays in the green area of the graph.

### Per base sequence content
This section shows the percent of bases called for each of the four nucleotides at each position across all the reads in the file.  
The proportion of the four bases should stay constant along the length of the read with each base ~25% or at least %A = %T and %C = %G.

* Warning - if the difference between A and T or C and G is greater than 10% at any position.
* Failure - if the difference between A and T or C and G is greater than 20% at any position.

Most of the reads show a good per base sequence content. There are a few reads with differences greater than 10% and 20%.

### Per base N content
Shows the percentage of bases at each position/window with no call.  
In all reads all bases were called.

### Overrepresented sequences

List of sequences that appear more than expected in the file

Only sel2_SRR5819796.trim_1U.fastq.gz showed one overrepresented sequence:
“TATCTATCTATCTATCTATCTATCTATCTATCTATCTATCTATCTATCTA“.
 This could represent a repetitive region.

### Adapter content
No significant adapter content found, as expected from Illumina reads.

### Kmer content

This section measures the count of each short nucleotide of length k (7 by default) starting at each position along the read. Kmers should be evenly represented across the length of the read.  

Most reads showed some degree of overrepresented kmers.

# Assembly Evaluation
After the preprocessing of the reads, **SOAPdenovo** and **SPAdes** were used to create two separate genome assemblies. GapCloser was used to try to improve the assembly made with SOAPdenovo. I'll be comparing the assembly ran with SOAPdenovo (before and after using GapCloser) and SPAdes with the reference genome (assembly obtained by Eckalbar et al (2016) in *Transcriptomic and epigenomic characterization of the developing bat wing*) - I'll be using a subset provided by the course organizers.  
The assembly done with SOAPdenovo after using GapCloser will be referenced as SOAPdenovo-GapCloser.

After going through the methods again, it seems like the SPAdes assembly was done incorrectly since I used the flag "--mp<#>-s" in the mate-pair libraries and the manual shows no option for using mate-pair libraries with the option "-s". Although SPAdes raised no errors, I believe this assembly should be re-done if time allowed.   
For the sake of learning and comparing assemblers, I won't discard these results and will discuss them in this section as if the assembly had been done correcly.

#### SOAPdenovo Statistics summary:

| Num |Size w/ gaps| Size w/o gaps | Mean size | Avg length of gap |
--|--|--|--|--|--|
Scaffolds| 104456 | 28345253| 23980503| 271| 41
Contigs| 118342 | 24658637| 24658637 | 208| NA

* Number of contigs in scaffolds: 25477
* Number of contigs not in scaffolds(Singleton): 92865
* Average number of contigs per scaffold: 2.2  

[Full statistics](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/results/3_Assembly_soapdenovo_dna/output49.scafStatistics)

Contigs are continuous segments containing only A, C, G, or T bases without gaps.
Scaffolds are composed of contigs and gaps (by chaining contigs together using additional information about the relative position and orientation of the contigs in the genome). Contigs in a scaffold are separated by gaps (usually represented by "N").  
It makes sense to have less scaffolds than contigs, since scaffolds are composed of contigs and gaps. It's not surprising that the size of the scaffolds is larger than the size of the contigs.


A K-mer is all the possible substrings of length k that are contained in a string.
Small k-mers result in shorter contigs with a large number of connections (useful when the reads are short and/or there is a lower read depth.), while large k-mers can result in longer contigs with fewer connections (useful in resolving complex areas of the graph).
The ideal k-mer size depends on the read length and depth and sequence complexity.  
In the SOAPdenovo assembly, a K-mer size of 49 was used, since that's the value that is used in Eckalbar et al (2016).  
SPAdes doesn't use a single k-mer size, it uses a range of k-mer sizes, where each subsequent graph is built on the previous one.





**[QUAST](http://quast.bioinf.spbau.ru)** was used to evaluate and compare the assemblies by computing several metrics.

Metrics like N50 (sequence length of the shortest contig at 50% of the total genome length. It means that half of the genome sequence is in contigs larger than or equal the N50 contig size) can be useful to evaluate the quality of an assembly. It's usually considered better to have fewer and longer contigs - larger N50.
When comparing an assembly with the reference genome, QUAST used NGA50, which counts the length of the aligned blocks, instead of contig lengths.


##### SOAPdenovo vs SOAPdenovo-GapCloser
I will start by comparing SOAPdenovo and SOAPdenovo-GapCloser. GapCloser closes some of the gaps that appear during assembly.

By analysing Figure 3, it seems that using GapCloser slightly improves the SOAPdenovo assembly regarding the *genome fraction(%)* (total number of aligned bases aligned in the reference divided by the genome size), the *duplication ratio* (number of aligned bases in the assembly divided by number of aligned bases in the reference), the *largest alignment*, the *total aligned length* and the *number of uncalled bases* (Ns). NGA50 is also slightly better after using GapCloser.  
Some of the metrics seem to be worse after using GapCloser, like the *mismatches per 100kbp* and the *indels per 100 kbp*.    
As expected, by using GapCloser the *largest alignment* and the *total alignment length* improved, and the *number of Ns per 100 kbp* decreased. It can also be observed that the *number of contigs* was reduced, which means that some contigs were joined by GapCloser.
By doing a brief visual comparison between the assembly file from SOAPdenovo and the SOAPdenovo-GapCloser, it can be observed that the file corresponding to SOAPdenovo-GapCloser shows less and smaller gaps.  
Because SOAPdenovo-GapCloser seems like an improvement from SOAPdenovo, I'll use it for the rest of the comparisons.


##### SOAPdenovo-GapCloser vs SPAdes
As can be seen in Figure 3, SPAdes seems to have the best results in almost all metrics. It has fewer but longer contigs than SOAPdenovo-GapCloser (2706 contigs vs 9665 in SOAPdenovo-GapCloser and the length of the largest contig is 91776 vs 16922 - Figure 3 and Figure 4).  
SPAdes also shows a larger N50 (5771 in SPAdes vs 834 in SOAPdenovo-GapCloser)(Figure 4 and [full report](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/results/5_Quast/report.txt)).  
The assembly done using SOAPdenovo-GapCloser resulted in a very high number of uncalled bases (N's) (21472 N's per 100kbp vs 210.7 in SPAdes - Figure 3).

| ![Quast comparison](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/results/5_Quast/quast_reference_spades_soapdenovo_gapcloser.png) |
|:--:|
| Figure 3. *Comparison statistics between the reference assembly and the assembly done with SOAPdenovo (with and without using gapcloser) and with SPAdes. SOAPdenovo_broken, SOAPdenovo_gapcloser_broken and SPAdes_broken are split versions of assemblies added by QUAST (split by continuous fragments of N's of length ≥ 10).* |

| ![Nx graph](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/results/5_Quast/Nx_plot.png) |
|:--:|
| Figure 4. *Nx graph for SOAPdenovo, GapCloser (SOAPdenovo) and SPAdes. SPAdes has a much higher N50 than SOAPdenovo and GapCloser.* |


**MUMmer** was used to compare the genome I assembled with SOAPdenovo and SPAdes with the reference genome.

The following figures show plots comparing the assemblies with the reference (Figure 5, Figure 6 and Figure 7).  
When compared assemblies agree, a line or dot is plotted. The forward matches are displayed in red, while the reverse matches are displayed in blue.   According to the [MUMmer manual](http://mummer.sourceforge.net/manual/), a single red line represents perfectly identical sequences.  

Figure 5 doesn't show major differences between the assembly done by SOAPdenovo before (A) and after using GapCloser (B). Both graphs seem almost identical, with (B) showing fewer dots.


| ![soap vs gapcloser](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/results/5_Result_nucmer/mummerplot_gaplocser_soapdenovo_new.png)|
|:--:|
| Figure 5. *Plot comparing A) SOAPdenovo assembly with B) the same assembly after using GapCloser (using NUCmer and mummerplot). The reference is on the x-axis and the query (assemblies) is on the y-axis* |

Figure 7 shows a fairly straight line and fewer dots than Figure 6.

| ![nucmer from gapcloser](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/results/5_Result_nucmer/gapcloser_mummer.png) |
|:--:|
| Figure 6. *Plot comparing the SOAPdenovo-GapCloser assembly with the reference (using NUCmer and mummerplot). The reference is on the x-axis and the query (SOAPdenovo-Gapcloser result) is on the y-axis* |

| ![nucmer from SPAdes](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/results/5_Result_nucmer/spades_mummer.png) |
|:--:|
| Figure 7. *Plot comparing SPAdes assembly with the reference (using NUCmer and mummerplot). The reference is on the x-axis and the query (SPAdes result) is on the y-axis* |

----
Looking at the results from QUAST and MUMmer, it seems like SPAdes produced a better alignment, which is corroborated by the results from Gurevich et al (2013).


Because of time constraints, the annotation was done on the reference genome.


Annotation was done following the **Maker2** pipeline (described [here](https://reslp.github.io/blog/My-MAKER-Pipeline/) with some modifications that solve some issues I had and that make the pipeline work with UPPMAX/Rackham - the whole process is documented [here](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/maker2_commands.md) and explained in the [Methods](https://github.com/CarolinaPB/GenomeAnalysis/wiki/Methods#genome-annotation) section).  
Looking at the final \* *.gff* file the main features identified are: genes, mRNA, exons, CDS, three prime UTR and five prime UTR.


Eukaryotic genomes are typically larger and more complex than prokaryote genomes. Despite this, genome size is not equivalent to genetic complexity.   There are several cases where less complex organisms have larger genomes.  
Opposite to prokaryote cells, eukaryotic cells contain not only functional genes, but also large amounts of non-coding DNA.  
Another factor that makes eukaryotic genomes more complex is alternative splicing, where one gene may code for different proteins, depending on how it is spliced. Genes in eukaryotes are usually made up of introns (non-coding sequences) and exons (coding sequences). After splicing, the mRNA consists only of exons. It's estimated that in higher eukaryotes' genes introns account for about 10 times more DNA than exons (Cooper, G.M., 2000).  
Eukaryotic genomes are also known for being in large part made of highly repeated non-coding DNA sequences. These repeated sequences create ambiguities in an alignment and in an assembly, which can produce biases and errors when intterpreting the results (Treangen and Salzberg, 2012).  
In *de novo* assemblies, repeats longer than the read length create gaps. Since the read lengths are short the assemblies are very fragmented.   
Both SPAdes and SOAPdenovo are de Bruijn graph assemblers. The assemblers produce graphs in order to reconstruct the genome.  The repeats will create branches in these graphs and the assemblers will have to "guess" which one is correct (Treangen and Salzberg, 2012).  Since the assembler can't distinguish repeats, these can be easily misasembled.  Tandem repeats are also a common problem in assemblies.

TopHat was used to align the RNA-seq reads to the genome assembly.  
This alignment gave the following results:

Tissue/Stage|Overall read mapping rate (%)| Concordant pair alignment rate (%)|
:-|:-:|:-:|
CS15 forelimb|70.2|66.1
CS15 hindlimb|66.0|62.1
CS16 forelimb|70.7|66.2
CS16 hindlimb|68.3|64.6
CS17 forelimb|72.7|67.9
CS17 hindlimb|69.0|63.3

XXXX

The BAM file generated by TopHat will be used for the next step. A SAM file is a tab-delimited text file that contains sequence alignment data. A BAM file is the binary version of this file.  
To study gene expression and to find out how many reads map to a gene, htseq-count was used.

The majority of the genes are being expressed in all tissue/stage considered - around 76% of the genes found were expressed (98 out of 129 genes).
