# Methods

The first step was checking the quality of the reads and trimming the RNA-seq reads that had not been trimmed beforehand.
## Quality Assessment
In order to look at the quality of the reads, FastQC (Andrews S., 2010) was used. It gives a quick and simple way to check the read quality.  
The scripts used can be found here: [dna](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/fastqc.sh) and [rna](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/fastqc_rna.sh).  
I only specified the file and the output directory:
```
fastqc filename.fastq.gz -o output/directory
```
FastQC gives a report with several metrics. In the [Results and Discussion](https://github.com/CarolinaPB/GenomeAnalysis/wiki/Results-and-Discussion) I will go through per base sequence quality, per base sequence content, per sequence GC content, per base N content, sequence duplication levels, overrepresented sequences, adapter content and Kmer content and give a brief explanation on what they mean.


## Trimming

The tool used for trimming the reads was Trimmomatic (Bolger et al, 2014). I ran a sbatch [script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/rna_trimmomatic.sh).  
This is what the command to run Trimmomatic looks like:
```
Trimmomatic PE -phred33 forward.fastq.gz reverse.fastq.gz trim_forward_P.fastq.gz trim_forward_U.fastq.gz trim_reverse_P.fastq.gz trim_reverse_U.fastq.gz \
ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
```

Input files for paired end reads:
* 2 files: forward and reverse reads

Output files:
* 4 files: forward paired, forward unpaired, reverse paired and reverse unpaired.

There are several parameters specified:
* PE: specifies paired end data
* -phred33: sets the base quality encoding
* ILLUMINACLIP: cuts adapters and other ilumina specific sequences;
* LEADING: cuts the bases off the start of the read if they are below 3;
* TRAILING: cuts the bases off the end of the read if they are below 3;
* SLIDINGWINDOW: scan the read with a 4 base window and cut when the average quality per base falls below 15;
* MINLEN: drops the read if it's smaller than 36bp after the previous steps have been done;

## DNA Assembly

In order to get the best assembly possible/ test different assemblers, two _de novo_ assemblies were done. One using [SOAPdenovo](https://github.com/aquaskyline/SOAPdenovo2)(Luo et al, 2012) and the second using SPAdes (Nurk et al, 2013).  

**SOAPdenovo** is a novel short-read assembly method that can build a _de novo_ draft assembly for human-sized genomes. The program is specially designed to assemble Illumina GA short reads.  
**SPAdes** is a new assembler for both single-cell and standard (multicell) assembly.

### SOAPdenovo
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
* avg_ins: the average insert size of the library;
* reverse_seq: 0 (forward-reverse) or 1 (reverse-forward). Tells the assembler if the sequences need to be complementarily reversed;
* asm_flags: which parts of the reads are used. 1 (only contig assembly), 2 (only scaffold assembly), 3 (both contig and scaffold assembly) and 4 (only gap closure);
* rank: order in which the reads will be used for the scaffold assembly. Libraries with the same rank will be used at the same time;
* pair_num_cutoff: cutoff value of pair number for a reliable connection betweent two contigs or pre-scaffolds. The minimum number for paired-end is 3 and for mate-pair is 5;
* map_len: minimun alignment length between a read and a contig required for a reliable read location
* q1 and q2: paired reads in two fastq sequence files;
* q: fastq for single reads;

[Configuration file](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/soapdenovo_assembly_config.txt) parameters explanation:

Read| Library size (bp)| reverse_seq | asm_flags| rank | pair_num_cutoff | map_len|
--|--|--|--|--|--|--
sel2_SRR5819797|175| 0 | 2 | 1 | 3 | 32|
sel2_SRR5819794|400| 0 | 2 | 1 | 3 | 32|
sel2_SRR5819795|800| 0 | 2 | 1 | 3 | 32|
sel2_SRR5819798|3000| 1 | 2 | 1 | 5 | 32|
sel2_SRR5819799|5500| 1 | 2 | 1 | 5 | 32|
sel2_SRR5819796|9000| 1 | 2 | 1 | 5 | 32|



* avg_ins: depends on the library used to produce that read. Each read's library size was checked on [NCBI](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=SRP111692&fbclid=IwAR0OvxtwT1ortoZ7S8W2HRwF9C7LQl9k2_p4YQlHfEwAqVER6Fix1_BHcm0), as seen in the following image:

| ![NCBI read size](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/others/NCBI_librarysize.png) |
|:--:|
| Figure 1. *Library size for each read can be found in the Library name. For example, SRR5819799 having library name Bat_5to6kb gave an average library size of 5500.* |


* reverse_seq: 0 for insert sizes < 500 bp; 1 for insert sizes > 2000 bp
* asm_flags: used only for scaffold assembly
* pair_num_cutoff: 3 for the paired-end reads, 5 for the mate-pair reads
* map_len: 32 the minimum alignment length for a read and a contig. Used the minimum that can be used for both pair ended and mate-pair reads