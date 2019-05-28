DNA was extracted from the leg muscle tissue of a single male M. natalensis using phenol-chloroform. The 4-􏰀g protocol of the Nextera Mate-Pair Sample Preparation kit (Illumina) was used to generate libraries with insert sizes of 2 kb, 5–6 kb and 8–10-kb. For the libraries with insert sizes of 5–6 kb and 8–10 kb, multiple reactions were pooled (four and seven, respectively) before size selection.
RNA was extracted from paired forelimbs and hindlimbs from three individuals (biological replicates) at three developmental stages (CS15, CS16 and CS17).  
More details on how the data was obtained can be found in Eckalbar et al, 2016.


The students of the Genome Analysis course were provided with four subsets of the original data: sel1, sel2, sel3 and sel4 (which include WGS, ChIP-seq and RNA-seq), as well as the corresponding subset of the assembled genome.

For this project I will be using sel2.  
Most of the data has been trimmed beforehand.
I trimmed the sel2_SRR1719266 reads.

The data consists of:
* WGS data
* ChIP-seq data
* RNA-seq data


Data|Tissue|Stage|Tool
-|-|-|-
WGS|Leg muscle of a single _M. natalensis_ male|Adult|Illumina
ChIP-seq|Bat forelimb and hindlimb|CS15, CS16, CS17|Illumina
RNA-seq|Bat forelimb and hindlimb (3 biological replicates)|CS15, CS16, CS17|Illumina

WGS data, together with RNA-seq data will be used to assemble and annotate the genome.    


----
### DNA

The authors used Illumina sample preparation kits to generate the DNA libraries.

Read| Library size (bp)
--|--
SRR5819797|175
SRR5819794|400
SRR5819795|800
SRR5819798|3000
SRR5819799|5500
SRR5819796|9000

----
### RNA
ID|Tissue|Development stage|
--|--|--
SRR1719013|Forelimb|CS15
SRR1719014|Forelimb|CS15
SRR1719015|Forelimb|CS15
SRR1719016|Hindlimb|CS15
SRR1719017|Hindlimb|CS15
SRR1719018|Hindlimb|CS15
SRR1719204|Forelimb|CS16
SRR1719206|Forelimb|CS16
SRR1719207|Forelimb|CS16
SRR1719212|Hindlimb|CS16
SRR1719214|Hindlimb|CS16
SRR1719242|Hindlimb|CS16
SRR1719208|Forelimb|CS17
SRR1719209|Forelimb|CS17
SRR1719211|Forelimb|CS17
SRR1719213|Hindlimb|CS17
SRR1719241|Hindlimb|CS17
SRR1719266|Hindlimb|CS17
-----

The reads are in FastQ format.  
There are different ways to structure a FastQ file, but they all include four lines per read. The first line starts with '@' plus the sequence identifier; the second has the raw sequence; the third line starts with '+' and the last line contains the quality (Phred score) of each base in the sequence.

Paired reads are identified by "/1" or "/2". In my case, the files themselves are separated into forward and reverse read.  
Looking at one of the files, the information corresponding to one of the sequences is:

```
@DJB775P1:392:D1R59ACXX:5:1101:14320:2112/2
CCTCTCCCCAAAACTCACTGAAGACCAGCACGGTAGTACAGCCCCACATTTCTGCACAATGGCTTAGGAAGCGGTTACTCCAGTATCGCTGAAAAGGAAA
+
CCCFFFFFHHHHHJJJJJJJJJJJJJIIJJJJJCGHDHGJIIJJJEHEGIHHIIJJIJGIJJIHHHHHFFFFDD>BBDCCDDDACDDDDDDBDDDDDBDD

```
In the sequence identifier (first line), we can see the "/2", showing that it's a paired read.