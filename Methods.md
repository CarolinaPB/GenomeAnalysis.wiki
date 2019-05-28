In this section I will reffer to several scripts.  If you're using UPPMAX/Rackham it's important you load the relevant modules before running a script. If running on the command line run ```module load MODULE``` before you run the actual command. If you're running a sbatch job, add ```module load MODULE``` before the code you want to run. All the scripts I show contain the relevant modules to load. If you don't know which module to load, check the script linked in that section.

----

| ![workflow](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/others/updated_workflow.png) |
|:--:|
|*Project workflow* |

The first step was checking the quality of the DNA and RNA-seq reads and trimming the RNA-seq reads that had not been trimmed beforehand.


# Quality Assessment
In order to look at the quality of the reads, FastQC (Andrews S., 2010) was used. It gives a quick and simple way to check the read quality.  
The scripts used can be found here: [dna](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/1_FastQC/fastqc.sh) and [rna](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/1_FastQC/fastqc_rna.sh).  
I only specified the file and the output directory:

```sh
fastqc filename.fastq.gz -o output/directory
```
FastQC gives a report with several metrics. In the [Results and Discussion](https://github.com/CarolinaPB/GenomeAnalysis/wiki/Results-and-Discussion) I will go through per base sequence quality, per base sequence content, per base N content, overrepresented sequences, adapter content and Kmer content and give a brief explanation on what they mean.


# Trimming

The tool used for trimming the reads was Trimmomatic (Bolger et al., 2014). I ran a sbatch [script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/1_Trimmomatic/rna_trimmomatic.sh).  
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

In order to get the best assembly possible/ test different assemblers, two _de novo_ assemblies were done. One using [SOAPdenovo](https://github.com/aquaskyline/SOAPdenovo2)(Luo et al., 2012) and the second using SPAdes (Nurk et al., 2013).  

**SOAPdenovo** is a novel short-read assembly method that can build a _de novo_ draft assembly for human-sized genomes. The program is specially designed to assemble Illumina GA short reads.  
**SPAdes** is a new assembler for both single-cell and standard (multicell) assembly.

## SOAPdenovo
In order to run **SOAPdenovo** I used this [script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/2_SOAPdenovo/soapdenovo_assembly.sh) and this [configuration file](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/2_SOAPdenovo/soapdenovo_assembly_config.txt).  
The first step is to prepare the configuration file. This has a global information section, which only contains the max_rd_len (any read longer than the specified here will be cut to this length) and several "blocks", one for each library.

Example configuration file (part of my [configuration file](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/2_SOAPdenovo/soapdenovo_assembly_config.txt)):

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

[Configuration file](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/2_SOAPdenovo/soapdenovo_assembly_config.txt) parameters explanation:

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

After creating the configuration file, I ran this [script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/2_SOAPdenovo/soapdenovo_assembly.sh) to run SOAPdenovo.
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
**GapCloser** was used to try to improve the assembly made with SOAPdenovo by filling gaps. This [script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/2_SOAPdenovo/gapcloser.sh) was used to run GapCloser.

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
This [script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/2_SPAdes/spades_assembly.sh) was used to run SPAdes.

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
I compared the assembly done with SOAPdenovo before and after using Gapcloser, (reffered from now as SOAPdenovo assembly and SOAPdenovo-GapCloser, respectively) and the assembly done with SPAdes with the reference genome (assembly obtained by Eckalbar et al. (2016) in Transcriptomic and epigenomic characterization of the developing bat wing).


----
Some of the programs showed errors when using the zipped genome file so I unzipped it and from now I'll be using the unziped version.
For example, you can try:

```sh
tar zxvf reference.gz
```


------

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
In order to compare the different assemblies, I used NUCmer and mummerplot, you can find the commands [here](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/4_Assembly_Evaluation/mummer.sh).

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

# Transcriptome Assembly

In order to study the differential expression of the genes that could be involved in the morphological divergence in bat limb development, it's important to look at the transcriptome. In this study, the transcriptome from bat forelimb and hindlimb at three sequential developmental stages (CS15, CS16 and CS17) was used.  
Due to miscommunication between students and TA's, all RNA-seq reads except sel2_SRR1719266 were used for the transcriptome assembly.

[Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki) was used to assembly the transcriptome.  
Trinity combines three independent software modules: Inchworm, Chrysalis, and Butterfly, applied sequentially to process large volumes of RNA-seq reads.
I ran Trinity two times, one for [unpaired reads](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/3_Trinity/trinity_sbatch_single.sh) and one for [pair ended reads](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/3_Trinity/trinity_sbatch.sh).

Unpaired:

```sh
Trinity --seqType fq --max_memory 2G \
--single file1_1U.fastq.gz,file2_1U.fastq.gz,\
--output output/directory
```


Paired:
```sh
Trinity --seqType fq --max_memory 2G \
--left file1_1P.fastq.gz,file2_1P.fastq.gz, \
--right file1_2P.fastq.gz,file2_2P.fastq.gz \
--output output/directory
```

* **--seqType** type of reads, in my case they are fq
* **--max_memory** suggested max memory to be used (in Gb of RAM)
* **--single** single reads (one or more files separated by comma)
* **--left** left reads (one or more files separated by comma)
* **--rigth** rigth reads (one or more files separated by comma)
* **--output** output directory

Trinity outputs several files but *Trinity.fasta* is the one that will be used for further analysis.  Because I ran unpaired and paired reads in different runs, after getting a *Trinity.fasta* for each I concatenated them into one file.

Trinity groups transcripts into clusters based on shared sequence content (can be loosely reffered as a "gene").   

Example of the content of one *Trinity.fasta* entry:

```
TRINITY_DN66_c2_g1_i1 len=231 path=[0:0-230]
TGTACATGGATGGTTTAAAAAAGCCAACTGTTCCCTGGCCAGGCGTGGCTCAGTGGTTGAGCATTGACCTAGGATTTAGGAGATCTCCGTTGGATTCCCGGTCAGGGCACACGTCCGGGTTGTGGGCTCGATCCCCAGTCGGGGGCGTGCAGGAGGCAGCCGATCAATGACTCTCATCATTGACGTTTCAATCTCTCCCCCTCCCCCTTCCTCTCTCTGAAATCAATAAAG
```
TRINITY_DN66_c2_g1_i1 means Trinity cluster "TRINITY_DN66_c2", gene "g1" and isoform "i1". "TRINITY_DN66_c2_g1" is considered a gene ID and TRINITY_DN66_c2_g1_i1 the isoform ID.

The Path information stored in the header ("path=[0:0-230]") indicates the path traversed in the Trinity compacted de Bruijn graph to construct that transcript.


# Genome Annotation

Having the *de novo* genome and transcriptome assembly, we can now do genome annotation.  
For this, I used **Maker2**, following the pipeline described [here](https://reslp.github.io/blog/My-MAKER-Pipeline/), with some modifications. [This file](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/5_Annotation/maker2_commands.md) shows all the steps I took.  
Maker identifies repeats, aligns ESTs and proteins to a genome, produces ab-initio gene predictions and automatically synthesizes this data into gene annotations having evidence-based quality values. It is also easily trainable, since the outputs of the first runs can be used to automatically retrain the gene prediction algorithm.
Maker can use several gene predictors, I used SNAP and AUGUSTUS.
The genome I use from now is the subset of the reference genome the students were given.


My pipeline, with some modifications to the original pipeline described in the page linked above:
1. Run MAKER with EST evidence
2. Train SNAP based on results from Step 1
3. Run MAKER with the training results from Step 2
4. Train SNAP a second time with results from Step 3
5. Run MAKER with the training results from Step 4
6. Train AUGUSTUS
7. Run again like 5 but include AUGUSTUS training file and set keep_preds=1

#### Setting up

The first step is to create control files for MAKER. They will tell MAKER how to run and where to find additional software.  
In the directory you want to run maker in:
```sh
maker -CTL
```

This command creates three files, but in this pipeline we'll only be changing the *maker_opts.ctl* file.

Open *maker_opts.ctl* and change the following lines:
```sh
genome=reference.fasta

organism_type=eukaryotic

est=trinity_concat.fasta

est2genome=1
```
* **est2genome=1** enables gene prediction based only on RNA evidence

Run the following command in the same directory as the control files
```sh
maker
```

A \**.maker.output* directory will be created

#### Training SNAP
In this step we're going to train the first gene predictor, SNAP with the results from the previous step.  
In order to do this, we need to extract the results from the first maker run.
Move to the \**.maker.output* directory and run:

```sh
gff3_merge -d reference_master_datastore_index.log
```

This command creates a GFF3 file containing all the preliminary gene preditions created in the first run.

##### Generating the necessary files for training SNAP
```sh
maker2zff reference.all.gff
```

This script (which comes with MAKER) will create two files:
* **genome.ann** and **genome.dna** which contain information about the gene sequences (such as exons and introns) as well as the actual DNA sequences.

Look for errors

```sh
fathom genome.ann genome.dna -validate > snap_validate_output.txt
```
------
###### If there are errors:

```sh
cat snap_validate_output.txt | grep "error"
```
should give something like this:
```sh
scaff40651: MODEL6064 16223 17246 5 + errors(1): cds:internal_stop warnings(2): split-start exon-1:short(1)
```

Do this:
```sh
grep -vwE "MODEL6064" genome.ann > genome.ann2
```

Rerunning fathom should now show no errors:
```sh
fathom genome.ann2 genome.dna -validate
```
----------

Create the remaining input files for training SNAP
```sh
fathom genome.ann genome.dna -categorize 1000
fathom uni.ann uni.dna -export 1000 -plus
forge export.ann export.dna
```
##### Train SNAP
Now we have everything ready to train SNAP with hmm-assembler (which comes with SNAP):

```sh
hmm-assembler.pl reference.fasta . > reference.hmm
```

#### Second Run

To base the predictions in the second MAKER run only on SNAP remove the filepaths to est evidence or set the flags for est2genome=0.

Open *maker_opts.ctl* (in the directory where the control files are) and change the following lines:
```sh
snaphmm=reference.maker.output/reference.hmm

est2genome=0
```

In the control files directory run
```sh
maker
```
----

#### Repeat *Training SNAP* and *Second Run*

I trained SNAP twice. It's important that we don't overtrain it.

-----
#### Train AUGUSTUS
First you need to convert the SNAP ZFF files to GBK files.
Use this [script](https://github.com/hyphaltip/genome-scripts/blob/master/gene_prediction/zff2augustus_gbk.pl) to do the conversion.

The script needs to be run in the directory containing the export.ann and export.dna files. The easiest way is to download it into this same directory and run:

```sh
chmod +x ./zff2augustus_gbk.pl # if needed

cpan Bio::DB::Fasta

./zff2augustus_gbk.pl > augustus.gbk
```

You'll need to split the now created *augustus.gbk* file into a training and a test set.

First, count the number of genes:
```sh
grep "LOCUS" augustus.gbk| wc -l
```

I used half of my genes for training and half for testing. The script will use the number of genes you add in the following script for training AUGUSTUS and the rest for testing it.

```sh
perl randomSplit.pl augustus.gbk 14
```
----

The original pipeline has a step where it creates a new species for AUGUSTUS training:
```sh
new_species.pl --species=my_species
```
This command was not working when I first tried, so I used human as species.

-----

Train AUGUSTUS with the training set file, evaluate the training and save the output of this testto a file for later reference:
```sh
etraining --species=human augustus.gbk.train
augustus --species=human augustus.gbk.test | tee first_training.out
```


Improve prediction parameters of the models using the optimize_augustus.pl:

This step was needed for UPPMAX/Rackham. In your \**.maker.output* directory, create a new folder:

```sh
mkdir config
```

Copy the directory with all the species (or just "human" and "generic" ) and change the permissions of *species/human/*:
```sh
cp -r /sw/apps/bioinfo/augustus/3.2.3/rackham/config/* config/
chmod -R 0777 species/human/
```

Export the new AUGUSTUS config path (Or add to the batch script (before the maker command) if you're running a sbatch script):

```sh
export AUGUSTUS_CONFIG_PATH="Path/to/*.maker.output/config"
```

Run:
```sh
optimize_augustus.pl --species=human augustus.gbk.train
```


After this is done (this will take some time!) we can retrain and test AUGUSTUS with the optimized parameters and compare the results to the first run:

```sh
etraining --species=human augustus.gbk.train
augustus --species=human augustus.gbk.test | tee second_training.out
```
#### Last MAKER run

Open *maker_opts.ctl* (in the directory where the control files are) and change the following lines:

```sh
augustus_species=human

keep_preds=1
```

Run maker for the last time:
```sh
maker   
```
After it's done check if there are any errors:

```sh
less reference_master_datastore_index.log
```

It should show:
```
NW_015504334.1  sel2_NW_015504334_unziped_datastore/88/48/NW_015504334.1/       STARTED
NW_015504334.1  sel2_NW_015504334_unziped_datastore/88/48/NW_015504334.1/       FINISHED
```

MAKER outputs several files:
* **\*.gff** contains all annotations and evidence alignments in GFF3 format.
* **\*.transcripts.fasta**  contains the transcript sequences for MAKER produced gene annotations.
* **\*.proteins.fasta**  contains the protein sequences for MAKER produced gene annotations.
* **\*run.log**  If you change settings and rerun MAKER on the same dataset, or if you are running a job on an entire genome and the system fails, this file lets MAKER know what analyses need to be deleted, rerun, or can be carried over from a previous run. One advantage of this is that rerunning MAKER is extremely fast, and your runs are virtually immune to all system failures.
* **theVoid.reference** is a directory that contains raw output files from all the programs MAKER runs

The most relevant file and the one that will be used further on is the \**.gff* file

# Differential Expression Analysis
In order better understand bat wing development and to identify gene expression differences that could be involved in this, the transcriptome from forelimb and hindlimb at three developmental stages (CS15, CS16 and CS17) was studied.  
The differential expression analysis was comprised of three main steps: **genome alignment** (using **TopHat**; Kim et al., 2013), **counting reads** (using **HTSeq**; Anders et al., 2015) and the actual tests for **differential expression** (using the R package **DESeq2**; Love et al., 2014)

## Genome Alignment
**TopHat** is a read-mapping algorithm designed to align reads from RNA-seq to a reference genome without relying on known splice sites in order to identify exon-exon splice junctions.

I ran TopHat several times, one using all the reads (paired and unpaired) at the same time ([script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/6_Differential_Expression/tophat.sh)) and then once for each limb/ developmental stage combination using only the pair ended reads(cs15 + forelimb, cs15 + hindlimb, cs16 + forelimb, cs16 + hindlimb, cs17 + forelimb, cs17 + hindlimb)([script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/6_Differential_Expression/tophat_paired_devstage.sh)).

In order to use TopHat, first you need to get Bowtie index files:

```sh
bowtie2-build -f reference.fa prefix
```
* **-f** reference files are Fasta

We'll be using TopHat with paired reads, which means that the left and righ reads (\_1 and \_2) should be in comma separated lists and the order of the files should be the same in both lists. If we also want to add unpaired reads, these can be added at the end of one of the lists.

Example for running TopHat with paired and unpaired reads:

```sh
tophat -o output/directory output/bowtie/ref file1_1P.fastq.gz,file2_1P.fastq.gz, file1_2P,file2_2P,file1_1U,file2_1U,file1_2U,file2_2U
```

Example for running TopHat with paired reads:
```sh
tophat -o output/directory output/bowtie/ref file1_1P.fastq.gz,file2.fastq.gz, file1_2P.fastq.gz,file2_2P.fastq.gz
```

TopHat outputs several files. I'll only use *accepted_hits.bam* - a list of read alignments.
I also looked at *align_summary.txt* for a brief overview and to confirm the program had ran successfuly.

## Reads Count

In order to count how many reads map to a gene, **htseq-count** was used. It takes a GTF file with gene models and a SAM file.  
I ran htseq-count for the total alignment and once for each tissue/ developmental stage combination  ([script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/6_Differential_Expression/htseq_paired.sh))

---
If the \**.gff* has a fasta sequence appended at the end you need to remove it before passing to the next step.

Since my \**.gff* file had a fasta sequence appended at the end, the first step was to remove it.  
You can check your \**.gff* file by opening it or by searching for ">":
```sh
grep ">" file.gff
```

Checking my file, the fasta sequence started at line 24077, so to remove it:

```sh
head -24077 file.gff > no_fasta.gff
```

---

Htseq-count example:
```sh
htseq-count -f bam -s no -t gene -i ID accepted_hits.bam no_fasta.gff > htseq_results.txt
```
* **-f** format of the input data - **BAM**
* **-s** the data is not in a strand specific assay - **no**
* **-t** feature type to be used - **gene** (all others will be ignored)
* **-i** GFF attribute to be used as feature ID. Several lines with the same feature ID will be considered as parts of the same feature - **ID**

Htseq-count will output a table with counts for each feature, followed by the special counters, which count reads that were not counted for any feature.
This table will be the basis for the next step - differential expression analysis

## Differential Expression Analysis
The R package DESeq2 was used to look at differential expression.

In order to identify and check if my predicted genes correspond to any already known gene, I did a **BLAST** search for each predicted gene. I used BLASTN, which searches a nucleotide database using a nucleotide query.  
To automate this process I created several scripts:
* [R script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/5_Annotation/automate_gene_coordinates.R) that creates a table with bp start, end and length of a gene;
* [python script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/5_Annotation/one_line.py) to create a new file with the genome in only one line, instead of being in several lines;
* [python script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/5_Annotation/py_create_bash_blast.py) that creates a [bash script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/5_Annotation/blast.sh) to run BLAST on each of the predicted;  

> In order to make assigning a gene to a predicted gene easier, the predicted genes were ordered by name and given an ID (gene<i\>, i =[1:129])

Example of a command line BLAST search:
```sh
cat genome_oneline.txt | awk '{print substr($0,bp_start,bp_length)}' > temp.txt
blastn -db nt -query temp.txt -out gene<i>.out
```
* **genome_oneline.txt** is the genome sequence without the FASTA header and in one line;
* **bp_start** is the bp number where the gene starts (can be found in the \**.gff* file)
* **bp_lenght** is the length of the gene (calculated from the information frmo the \**.gff* file - calculation done in the R script)
* **temp.txt** is an intermediate file created for each run that contains the query sequence
* **-db** defines which database to use - **nt** = nucleotide
* **-query** file with query sequence - **temp.txt**
* **-out** file with output from blast

The first line will create a temporary file with the gene sequence to be searched. It takes a segment from the genome sequence that starts at bp_start and with length bp_length.  
The second line performs the BLAST search with the sequence created in the previous step and writes the output to a new file.

Each blast run created a file containing its results. Each corresponds to a predicted gene and is named after its ID.   
For example:

ID| Predicted gene| Blast output file
-|-|-
Gene1|augustus_masked-NW_015504334.1-processed-gene-10.88|gene1.out

This makes it easier to assign a gene to a predicted gene, as seen in [this table](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/6_Differential_Expression/Genes_index.csv).

To name my predicted genes I looked at each output file from BLAST and searched for the top result that was related to *Miniopterus natalensis*. If no direct matches were available, I looked at results for another bat species and if these were not available looked at the closest related species.  
After getting the XM_* code (ex: XM_016203089.1, corresponds to the mRNA - model transcripts/proteins)), I searched [NCBI's gene database](https://www.ncbi.nlm.nih.gov/gene/?term=) using that code. That search brought me to a page describing the gene. From this page I took the gene identifier.  
With these results I created a [table](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/6_Differential_Expression/Genes_index.csv) with my gene ID, the gene name given by the gene predictors (Maker2 pipeline), the gene identifier (NCBI) and the E-value from the BLAST search (Expect value (E) is a parameter that describes the number of hits one can "expect" to see by chance when searching a database of a particular size. The lower the E-value, or the closer it is to zero, the more "significant" the match is).


After having the gene identifiers, **DESeq2** was used to look at differential expression.

All the analysis performed can be found [here](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/6_Differential_Expression/diff_expression_deseq2.Rmd).

The htseq-count results for each tissue/developmental stage were used in this step.
Here I'll give an overview of the process and go through the most important commands. For more details check the [R notebook](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/6_Differential_Expression/diff_expression_deseq2.Rmd).

1. **Load necessary packages**
2. **Load the data and "clean" it**
    * Join the results from the htseq-count for each tissue/developmental stage into one table
    * Rename the genes/rows from the name given during the Maker2 pipeline to the gene identifier found during the BLAST step  
-> The final product from this step will be **countData** - a matrix with one row per gene (in case there are repeated genes, they are shown like this "CAMKK2" and "CAMKK2.1") and one column per tissue /developmental stage combination.

| ![countData](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/others/countData.png) |
|:--:|
| Figure 2. *Fragment of countData to show its structure* |

3. **Load metadata file for DESeq2 comparison**  
[Example file](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/results/10_deseq2/metadata_FL_HL.csv)  
--> resulting table: coldata
4. **Create DESeq dataset**
    ```R
    cts = countData
    dds <- DESeqDataSetFromMatrix(countData = cts,
                              colData = coldata,
                              design = ~ condition + type)
    ```
5. **Run DESeq on the dataset created on step 4**
    ```R
    dds <- DESeq(dds)
    ```
6. **Extract a result table from a DESeq analysis**
    * Base means across samples, log2 fold changes, standard errors, test statistics, p-values and adjusted p-values  

    ```R
    res <- results(dds)
    ```
7. **Order the results by p-value**  
This way the genes are ordered by statistical significance.
    ```R
    resOrdered <- res[order(res$pvalue),]
    ```
8. If you want to save this results to a file:
    ```R
    write.csv(as.data.frame(resOrdered), file="deseq2_results.csv")
    ```
9. **Subset the results so you only get the ones where adjusted p-value < 0.01**
    ```R
    sub_res <- subset(resOrdered, padj <0.01)
    ```
10. If you want to save this results to a file:
    ```R
    write.csv(as.data.frame(sub_res), file="deseq2_results_pval0.01.csv")
    ```
11. **Plot the results**
    ```R
    plotMA(res)
    ```
    PlotMA shows the log2 fold changes attributable to a given variable over the mean of normalized counts for all the samples in the DESeqDataSet.  
    Red points have adjusted p-value < 0.1.

    It is more useful visualize the MA-plot for the shrunken log2 fold changes, which removes the noise associated with log2 fold changes from low count genes.

    Shrinkage of effect size (LFC estimates) is useful for visualization and ranking of genes:

    `resultsNames(dds)` shows the coefficients.

    I'll be looking at the comparison between hindlimb and forelimb so the coefficient I want to shrink is "type_HL_vs_FL":

    ```
    reslfcHL_FL = lfcShrink(dds, coef = "type_HL_vs_FL", type = "apeglm")
    ```

    ```
    plotMA(reslfcHL_FL)
    ```
12. **Examine the read count for the gene with the smalled adjusted p-value**  
    Find the gene with the lowest adjusted p-value:
    ```
    gene2=which.min(res$padj)
    ```
    Plot:
    ```
    p<- plotCounts(dds, gene2, intgroup="condition", returnData = TRUE)

    ggplot(p, aes(x=condition, y=count)) +
      geom_point(position=position_jitter(w=0.1,h=0)) +
      scale_y_log10(breaks=c(100, 1000, 5000))+
      ggtitle(rownames(res)[gene2])+
      theme(plot.title = element_text(hjust = 0.5))
    ```
13. **PCA**
    ```
    vsd = varianceStabilizingTransformation(dds)
    ```

    This calculates a variance stabilizing transformation (VST) from the fitted dispersion-mean relation(s) and then transforms the count data (normalized by division by the size factors or normalization factors), yielding a matrix of values which are now approximately homoskedastic.

    Plot:
    ```
    pcaData <- plotPCA(vsd, intgroup=c("condition", "type"), returnData=TRUE)
    percentVar <- round(100 * attr(pcaData, "percentVar"))

    ggplot(pcaData, aes(PC1, PC2, color=condition, shape=type)) +
      geom_point(size=3) +
      xlab(paste0("PC1: ",percentVar[1],"% variance")) +
      ylab(paste0("PC2: ",percentVar[2],"% variance")) +
      coord_fixed()
    ```
14. **Create a global heatmap**
    1. Create a Z-score matrix:  
    The z-score scale represents a sample of the mean-subtracted average of the regularized log-transformed read counts in each sample.
    ```
    zScoreMatrix <- (cts-rowMeans(cts))/(rowSds(as.matrix(cts)))[row(cts)]
    ```
    2. Remove NaN (what were zeros):
    ```
    zScoreMatrix <- na.omit(zScoreMatrix)
    ```
    3. Plot heatmap:
    ```
    pheatmap(zScoreMatrix, cluster_rows=TRUE, show_rownames=TRUE,
         cluster_cols=FALSE, fontsize_row = 5)
    ```

15. **Create a heatmap that contains genes with adjusted p-value <0.01**
    1. Get the name of the genes with adjusted p-value < 0.01:
    ```
    genes_pval <- rownames(sub_res)
    ```
    2. Subset the htseq-count data to only show those genes:
    ```
    htseq_genes_pval0.01 <- cts[is.element(rownames(cts), genes_pval),]
    ```
    3. Create a Z-score matrix:
    ```
    zScoreMatrix_pval <- (htseq_genes_pval0.01-rowMeans(htseq_genes_pval0.01))/(rowSds(as.matrix(htseq_genes_pval0.01)))[row(htseq_genes_pval0.01)]
    ```
    4. Remove NaN (what were zeros):
    ```
    zScoreMatrix_pval <- na.omit(zScoreMatrix_pval)
    ```
    5. Plot heatmap:
    ```
    pheatmap(zScoreMatrix_pval, cluster_rows=TRUE, show_rownames=TRUE,
         cluster_cols=FALSE)
    ```