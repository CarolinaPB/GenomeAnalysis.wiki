The first step was checking the quality of the reads and trimming the RNA-seq reads that had not been trimmed beforehand.
# Quality Assessment
In order to look at the quality of the reads, FastQC (Andrews S., 2010) was used. It gives a quick and simple way to check the read quality.  
The scripts used can be found here: [dna](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/fastqc.sh) and [rna](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/fastqc_rna.sh).  
I only specified the file and the output directory:

```sh
fastqc filename.fastq.gz -o output/directory
```
FastQC gives a report with several metrics. In the [Results and Discussion](https://github.com/CarolinaPB/GenomeAnalysis/wiki/Results-and-Discussion) I will go through per base sequence quality, per base sequence content, per sequence GC content, per base N content, sequence duplication levels, overrepresented sequences, adapter content and Kmer content and give a brief explanation on what they mean.


# Trimming

The tool used for trimming the reads was Trimmomatic (Bolger et al, 2014). I ran a sbatch [script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/rna_trimmomatic.sh).  
This is what the command to run Trimmomatic looks like:
```sh
Trimmomatic PE -phred33 forward.fastq.gz reverse.fastq.gz trim_forward_P.fastq.gz trim_forward_U.fastq.gz trim_reverse_P.fastq.gz trim_reverse_U.fastq.gz \
ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
```

Input files for paired end reads:
* 2 files: forward and reverse reads

Output files:
* 4 files: forward paired, forward unpaired, reverse paired and reverse unpaired.

There are several parameters specified:
* **PE**: specifies paired end data
* **-phred33**: sets the base quality encoding
* **ILLUMINACLIP**: cuts adapters and other ilumina specific sequences;
* **LEADING**: cuts the bases off the start of the read if they are below 3;
* **TRAILING**: cuts the bases off the end of the read if they are below 3;
* **SLIDINGWINDOW**: scan the read with a 4 base window and cut when the average quality per base falls below 15;
* **MINLEN**: drops the read if it's smaller than 36bp after the previous steps have been done;

# DNA Assembly

In order to get the best assembly possible/ test different assemblers, two _de novo_ assemblies were done. One using [SOAPdenovo](https://github.com/aquaskyline/SOAPdenovo2)(Luo et al, 2012) and the second using SPAdes (Nurk et al, 2013).  

**SOAPdenovo** is a novel short-read assembly method that can build a _de novo_ draft assembly for human-sized genomes. The program is specially designed to assemble Illumina GA short reads.  
**SPAdes** is a new assembler for both single-cell and standard (multicell) assembly.

## SOAPdenovo
In order to run **SOAPdenovo** I used this [script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/soapdenovo_assembly_bash.sh) and this [configuration file](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/soapdenovo_assembly_config.txt).  
The first step is to prepare the configuration file. This has a global information section, which only contains the max_rd_len (any read longer than the specified here will be cut to this length) and several "blocks", one for each library.

Example configuration file (part of my [configuration file](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/soapdenovo_assembly_config.txt)):

```
max_rd_len=100

[LIB]
avg_ins=800
asm_flags=3
rank=1
pair_num_cutoff=3
map_len=32
reverse_seq=0
q1=file_1P.fastq.gz
q2=file_2P.fastq.gz
q=file_1U.fastq.gz
q=file_2U.fastq.gz

[LIB]
avg_ins=3000
asm_flags=2
rank=1
pair_num_cutoff=5
map_len=32
reverse_seq=1
q1=file2_1P.fastq.gz
q2=file2_2P.fastq.gz
q=file2_1U.fastq.gz
q=file2_2U.fastq.gz
```


Each library block starts with the tag [LIB] and includes several parameters:
* **avg_ins**: the average insert size of the library;
* **reverse_seq**: 0 (forward-reverse) or 1 (reverse-forward). Tells the assembler if the sequences need to be complementarily reversed;
* **asm_flags**: which parts of the reads are used. 1 (only contig assembly), 2 (only scaffold assembly), 3 (both contig and scaffold assembly) and 4 (only gap closure);
* **rank**: order in which the reads will be used for the scaffold assembly. Libraries with the same rank will be used at the same time;
* **pair_num_cutoff**: cutoff value of pair number for a reliable connection betweent two contigs or pre-scaffolds. The minimum number for paired-end is 3 and for mate-pair is 5;
* **map_len**: minimun alignment length between a read and a contig required for a reliable read location
* **q1** and **q2**: paired reads in two fastq sequence files;
* **q**: fastq for single reads;

[Configuration file](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/soapdenovo_assembly_config.txt) parameters explanation:

Read| Library size (bp)| reverse_seq | asm_flags| rank | pair_num_cutoff | map_len|
--|--|--|--|--|--|--
SRR5819797|175| 0 | 2 | 1 | 3 | 32|
SRR5819794|400| 0 | 2 | 1 | 3 | 32|
SRR5819795|800| 0 | 2 | 1 | 3 | 32|
SRR5819798|3000| 1 | 2 | 1 | 5 | 32|
SRR5819799|5500| 1 | 2 | 1 | 5 | 32|
SRR5819796|9000| 1 | 2 | 1 | 5 | 32|



* **avg_ins**: depends on the library used to produce that read. Each read's library size was checked on [NCBI](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=SRP111692&fbclid=IwAR0OvxtwT1ortoZ7S8W2HRwF9C7LQl9k2_p4YQlHfEwAqVER6Fix1_BHcm0), as seen in the following image:

| ![NCBI read size](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/others/NCBI_librarysize.png) |
|:--:|
| Figure 1. *Library size for each read can be found in the Library name. For example, SRR5819799 having library name Bat_5to6kb gave an average library size of 5500.* |


* **reverse_seq**: 0 for insert sizes < 500 bp; 1 for insert sizes > 2000 bp
* **asm_flags**: used only for scaffold assembly
* **pair_num_cutoff**: 3 for the paired-end reads, 5 for the mate-pair reads
* **map_len**: 32 the minimum alignment length for a read and a contig. Used the minimum that can be used for both pair ended and mate-pair reads

After creating the configuration file, I ran this [script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/soapdenovo_assembly_bash.sh) to run SOAPdenovo.
```sh
SOAPdenovo-127mer all -s config.txt -K 49 -R -o out
```
* **-s** to specify the config file
* **-K** to specify Kmer size. I used K-mer size 49 since that's what the authors used in the paper.
* **-o** to specify the output prefix

SOAPdenovo outputs several files, but the most relevant ones are:
* **\*.contig**: contig sequences without using mate pair information. The final assembly of continuous sequence (only small gaps)
* **\*.scafSeq**: scaffold sequences (the final contig sequences can be extracted by breaking down scaffold sequences at gap regions)
* **\*.scafStatistics**: statistics information of final scaffold and contig

### GapCloser
**GapCloser** was used to try to improve the assembly made with SOAPdenovo by filling gaps. This [script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/gapcloser.sh) was used to run GapCloser.

```sh
GapCloser -b config.txt -a out.scafSeq -o gapcloser.fasta
```
* **-b** configuration file used for the SOAPdenovo assembly
* **-a** the input scaffold file. In this case, the .scafSeq resulting from SOAPdenovo
* **-o** the output file name

Output of GapCloser:
*  File containing the scaffold sequences with some gaps filled
* \*.fill file which describes the information of the gaps in the scaffolds.

## SPAdes

SPAdes takes as input paired-end reads, mate-pairs and single (unpaired) reads in FASTA or FASTQ format.
This [script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/spades_assembly.sh) was used to run SPAdes.

```sh
spades.py\
 --pe1-1 file_1P.fastq.gz\
 --pe1-2 file_2P.fastq.gz\
 --pe1-s file_1U.fastq.gz\
 --pe1-s file_2U.fastq.gz\
 --pe2-1 file2_1P.fastq.gz\
 --pe2-2 file2_2P.fastq.gz\
 --pe2-s file2_1U.fastq.gz\
 --pe2-s file2_2U.fastq.gz\
 --mp1-1 file3_1P.fastq.gz\
 --mp1-2 file3_2P.fastq.gz\
 --mp1-s file3_1U.fastq.gz\
 --mp1-s file3_2U.fastq.gz\
 -o output/directory
```
* **pe<#>-1** file with left reads for pair end library number <#> (so all the files with the same library are run together). In this example there are only two library numbers.
* **pe<#>-2** file with rigth reads for pair end library number <#>
* **pe<#>-s** file with unpaired reads for pair end library number <#>
* **mp<#>-1** file with left reads for mate-pair library number <#>
* **mp<#>-2** file with right reads for mate-pair library number <#>
* **-o** output directory


Example:
* **--pe1-1**   - library 1; left reads
* **--pe1-2**   - library 1; right reads
* **--pe2-s**   - library 2; unpaired reads
* **--mp1-1**   - library 1; mate-pair reads

SPAdes outputs several files, the most important ones are:
* **contigs.fasta**
* **scaffolds.fasta**

Contigs/scaffolds names in SPAdes output FASTA files have the following format:
```
NODE_1_length_91776_cov_60.256713
```

Where:

* **1** is the number of the contig/scaffold
* **91776** is the sequence length in nucleotides
* **60.256713** is the k-mer coverage for the last (largest) k value used.
The k-mer coverage is always lower than the read (per-base) coverage.

# Assembly Evaluation

In order to evaluate and compare both assemblies, **QUAST** and **MUMmer** were used.  
I compared the assembly done with SOAPdenovo before and after using Gapcloser, (reffered from now as SOAPdenovo assembly and SOAPdenovo-GapCloser, respectively) and the assembly done with SPAdes with the reference genome (assembly obtained by Eckalbar et al (2016) in Transcriptomic and epigenomic characterization of the developing bat wing).

## Quast

[QUAST](http://quast.bioinf.spbau.ru/) evaluates genome assemblies by computing several metrics.

To run quast I used this website:
http://quast.bioinf.spbau.ru

Parameters used:  
Assemblies:
- \*.scafSeq from SOAPdenovo
- output from SOAPdenovo-GapCloser
- scaffolds.fasta from spades

Options:
* scaffolds
* find genes
* Eukaryotic

Genome
* another genome -> reference -> choose the reference (in my case sel2_NW_015504334_unziped.fasta)

## MUMmer
**MUMmer** is a system for rapidly aligning entire genomes, whether in complete or draft form. **NUCmer** is used for the alignment of multiple closely related nucleotide sequences.   
In order to compare the different assemblies, I used NUCmer and mummerplot, you can find the commands [here](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/mummer.sh).

To run NUCmer:
```sh
nucmer --prefix=nucmer reference.fasta my_assembly.fasta
```
* **--prefix** is the output file prefix

NUCmer outputs a \*.delta file, which contains an encoded representation of all alignments generated. Because the results are encoded, it's necessary to use another tool to visualize the results. In this case, I used mummerplot.


To plot the results from NUCmer:

```sh
mummerplot -x "[0,2500000]" -y "[0,3000000]" --png --layout --filter -p mummer nucmer.delta -R reference.fasta -Q my_assembly.fasta

```
* **-x** and **-y** set the graph limits (I created the plot several times to see the result and adapt the x and y values);
* **--png** so the image is saved as a png;
* **--layout** Layout a multiplot by ordering and orienting sequences such that the largest hits cluster near the main diagonal;
* **--filter** Only display alignments which represent the "best" one-to-one mapping of reference and query subsequences;
* **-p** set the output prefix;
* **nucmer.delta** result from NUCmer;
* **-R** Generate a multiplot by using the order and length information contained in this file - the reference genome;
* **-Q** Generate a multiplot by using the order and length information contained in this file - the query (the assembly to compare);

Mummerplot outputs several files, but I'm only going to use the \*.png image. In this plot, the reference sequence is on the x-axis and the query sequence (my assembly) is on the y-axis.  
When compared assemblies agree, a line or dot is plotted. The forward matches are displayed in red, while the reverse matches are displayed in blue. According to the MUMmer manual "If the two sequences were perfectly identical, a single red line would go from the bottom left to the top right".

# Transcriptome assembly

In order to study the differential expression of the genes that could be involved in the morphological divergence in bat limb development, it's important to look at the transcriptome. In this study, the transcriptome from bat forelimb and hindlimb at three sequential developental stages (CS15, CS16 and CS17) was used.