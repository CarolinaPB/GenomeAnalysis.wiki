### 04/04/2019
Trimmed RNA-seq files.
Quality control DNA and RNA.
File organization.
### 05/04/2019
Genome Assembly with SOAPdenovo.
Problems with running GapCloser.
File organization.
Got results from GapCloser.
### 11/04/2019
Running genome assembly with SOAPdenovo and Spades.
There were problems with the SOAPdenovo config file so running again.
### 12/04/2019
Running genome assembly with SOAPdenovo and Spades.
Changed soapdenovo config file and the spades bash file.
Got Spades result
### 24/04/2019
Running GapCloser.
Trying to run Trinity (two different scripts - one for paired end and one for single end reads).
Trinity finished for paired end and single end reads.
### 25/04/2019
Trying to run mummer
### 02/05/2019
Used QUAST to compare the result from soapdenovo with the result from spades.
Ran mummer and mummerplot on the result soapdenovo
### 03/05/2019
Ran Nucmer and mummerplot on the result from gapcloser (from SOAPdenovo) and spades 
### 06/05/2019
Starting results/discussion
### 07/05/2019
Running Maker2 on spades and soadenovo results and with the subsetted data from the paper
First run with the paper data finished.  
Maker2 on SPAdes didn't work -> timeout 
### 08/05/2019
Working on the wiki. Fixing issues with git. Having problems with disk quota exceeded. Accidentally removed directory with output from GapCloser and scaffolds.fasta file from SPAdes results. Trying Bandage ("Bandage is a program for visualising de novo assembly graphs.)"

To do:

- [ ] ~~Re-run SOAPdenovo with the command line option -F (to fill gaps) - [script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/soapdenovo_gaps)~~

- [X] Run GapCloser   
     - [X] with the result from the first run of SOAPdenovo - [script](https://github.com/CarolinaPB/GenomeAnalysis/blob/master/code/gapcloser.sh) (10/05/2019)
     - [ ] ~~with the result of the new SOAPdenovo run~~
- [X] Re-run SPAdes (10/05/2019 - no need, found a back up of the missing file) 
- [X] Compare SOAPdenovo results before and after GapCloser (11/05/2019)
- [X] Compare reference - SPAdes - SOAPdenovo with Quast (11/05/2019)
- [ ] ~~Run Maker2 for SPAdes and SOAPdenovo (after GapCloser?)~~

### 09/05/2019
Working on the wiki.
Still having "disk quota exceeded"

### 10/05/2019
Working on the wiki.  
Still having some problems with "disk quota exceeded".    

Running soapdenovo with the filling gaps option. --> not working
Running GapCloser with my first run of SOAPdenovo

### 11/05/2019
Working on wiki.
- [X] Compare assemblies with QUAST (soapdenovo, soapdenovo-gapcloser, spades, paper)
- [X] run maker SPADES (1st round) - running 
- [X] run maker GapCloser (1st round) - running - problems with disk quota exceeded. Decided to only run Maker with SPAdes for now (12/05/2019)
- [X] run Nucmer and mummerplot on the SOAPdenovo-GapCloser
- [X] run second round of maker2 on the data from the paper (first training SNAP)
- [X] run third round of maker2 on the data from the paper (second training SNAP)  

Finished SNAP training. Working on Augustus training -> for data from paper

### 12/05/2019
Having problem with converting format from SNAP to a format that can be used by AUGUSTUS.

### 13/05/2019
Finished Augustus training -> data from paper  
Trying GeneMark 

### 14/05/2019
Wiki and looking into BWA and TopHat

### 15/05/2019
Ran bowtie and running TopHat -> bowtie ran with wrong parameters (16/05/2019)

### 16/05/2019
Running bowtie and TopHat

### 17/05/2019
Ran htseq-count for the whole RNA data
Looking into DESeq2
Running TopHat again for each limb/dev stage 

### 18/05/2019
Trying to run htseq count for each limb/dev stage combination --> only worked for cs17 + forelimb

### 19/05/2019
Looking into DESeq2

### 20/05/2019
running htseq-count for each limb/dev stage combination only with paired reads (using paired + unpaired was giving problems)

### 21/05/2019
Looking into DESeq2. Problems running
Start blast on the 129 predicted genes to find what they are

### 22/05/2019
Associating predicted genes with actual genes.  
Added README files to the main directories.
Updated structure of maker2_commands.md.
Working on the differential expression analysis with DESeq2

### 23/05/2019
Finishing DESeq2 analysis.
Biological interpretation

### 24/05/2019
Working on wiki

### 25/05/2019
Working on wiki

### 26/05/2019
Working on wiki.  
Annotation with EggNOG.

### 27/05/2019
Working on wiki.  
Preparing presentation.

### 28/05/2019
Preparing the presentation

### 29/05/2019
Presentation.  
Small wiki details

### 30/05/2019
Finalising wiki

### 31/05/2019
Finalising wiki