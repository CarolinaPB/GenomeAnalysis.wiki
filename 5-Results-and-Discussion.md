# Initial quality assessment
## Looking at the results from FastQC (DNA)
FastQC gives us a quick and simple way to check the quality of our reads.

It generates a report that contains the results for several analysis.
### Per base sequence quality 
> Shows the aggregated quality score statistics at each position along all reads in the file

> The blue line is the median quality score at that position/window

> The red line within each yellow box represents the median quality score at that position/window

The per base quality graph for each sequence looks to be within what would be expected. The median quality score starts lower, rises and then drops over the length of the read. The distribution of the read quality mostly stays in the green area of the graph.

### Per base sequence content
> Shows the percent of bases called for each of the four nucleotides at each position across all the reads in the file.

> The proportion of the four bases should stay constant along the length of the read with each base ~25% or at least %A = %T and %C = %G

> Warning - if the difference between A and T or C and G is greater than 10% at any position

> Failure - if the difference between A and T or C and G is greater than 20% at any position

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

Most reads showed some degree of overrepresented kmers.