#### 2. Analyser la qualité des reads bruts
ouvrir le terminal et taper fastqc puis faire enter

copier/coller dans le terminal: ctrl+shift+c/v

file > open sélectionner les fichiers fastq du dossier Kp
##### Basic stats
    Assume a genome size of 6MB. Calculate the coverage based on this formula: C = LN / G

    C: Coverage
    G: is the haploid genome length in bp
    L: is the read length in bp (e.g. 2x100 paired-end = 200)
    N: is the number of reads sequenced

##### Per Base Sequence Quality
Shows the ranges of quality values across the length of all sequences in the Fastq file. X-axis is position within a sequence/read, y-axis is the Phred scale quality score. It is common to see lower quality values towards the ends of reads. Looking at this plot will give you a good idea of how much trimming you will need
##### Per Sequence Quality Score
This check calculates the average quality for each read (over all bases), and then reports the frequency distribution for the mean qualities in your sample. The x-axis is the range of possible Phred scale quality scores (1-40), and the y-axis is the number of sequences with that mean quality score.
##### Per Base Sequence Content
A plot of the percentage of each of the 4 bases (A,C,G,T) found at every position across all of the reads in your sample. The x-axis is position within a read; the y-axis is the percentage of reads with a particular base at that position; the colors indicate each different base.
The purpose of this test is to check the randomness of your library (FastQC expects that the percentage of each base should be roughly equal across all positions). If you have non-random data, this is one of those tests that will fail, even though your data are fine. Note that exome or RNA-seq would have elevated GC content, which would affect this test.

#### 3. Quelles espèces ont été séquencées
vérifier les reads avec Kraken

**Pour se mettre dans le dossier de travail qui est sur le bureau:**
* ouvrir le terminal et taper 'cd' puis glisser-deposer le dossier et faire enter
**copier/coller dans le terminal les commandes: ctrl+shift+c/v**

`kraken --preload --paired BJ-CH1_ERR562356_sub_1.fastq.gz BJ-CH1_ERR562356_sub_2.fastq.gz | kraken-report > kraken-report_BJ-CH1.txt`

`kraken --preload --paired KpS13_ERR560502_sub_1.fastq.gz KpS13_ERR560502_sub_2.fastq.gz | kraken-report > kraken-report_KpS13.txt`

`kraken --preload --paired  | kraken-report > kraken-report_.txt`

kraken-report --db minikraken_20141208 example.fa > example.kraken

However, we may have fastq-files, so we need to use --fastq-input which tells Kraken that it is dealing with fastq-formated files. Here, we are investigating one of the unmapped paired-end read files of the evolved line.

kraken-report ---db minikraken_20141208 --fastq-input ../mappings/evolved-6.sorted.unmapped.R1.fastq > evolved-6-R1.kraken

The output of kraken-report is tab-delimited, with one line per taxon. The fields of the output, from left-to-right, are as follows:

    Percentage of reads covered by the clade rooted at this taxon
    Number of reads covered by the clade rooted at this taxon
    Number of reads assigned directly to this taxon
    A rank code, indicating (U)nclassified, (D)omain, (K)ingdom, (P)hylum, (C)lass, (O)rder, (F)amily, (G)enus, or (S)pecies. All other ranks are simply “-“.
    NCBI Taxonomy ID
    The indented scientific name

We can cerate such a report using the option --show-zeros which will print out all taxa (instead of only those found). We then sort the taxa according to taxa-ids (column 5), e.g. sort -n -k5.

kraken-report *--show-zeros* --db minikraken_20141208 evolved-6-R1.kraken | **sort -n -k5** > evolved-6-R1.kraken.report.sorted




**analyser le rapport** -> plus de 80% classé en Klebsiella = ok !

vérifier avec mash screen
http://mash.readthedocs.io/en/latest/tutorials.html

#### 4. Nettoyer les reads

trimmomatic

`trimmomatic PE -phred33 BJ-CH1_ERR562356_sub_1.fastq.gz BJ-CH1_ERR562356_sub_2.fastq.gz BJ-CH1_trim_R1.fq.gz /dev/null BJ-CH1_trim_R2.fq.gz /dev/null ILLUMINACLIP:trimmomatic.fa:1:30:11 LEADING:10 TRAILING:10 MINLEN:30`

`trimmomatic PE -phred33  `

`trimmomatic PE -phred33 `


This will perform the following:

* Remove adapters (ILLUMINACLIP:fichier)
* Remove leading low quality or N bases (below quality 10) (LEADING:10)
* Remove trailing low quality or N bases (below quality 10) (TRAILING:10)
* Drop reads below the 30 bases long (MINLEN:30)

phred33 : Version of Illumina quality encoding (vs. phred64)
ILLUMINACLIP:adapters.fasta:2:30:10 - Cut illumina-specific adapter sequences from the read.

    Adapter sequences are given in the file adapters.fasta.
    2 is the maximum number of mismatches to allow when searching for the adapters in the sequences (w/out affecting the match score).
    30 is the palindrome clip threshold, which specifies the minimum match score for paired end adapters.
    10 is the minimum match score for adapters in single end reads.

TRAILING:20 : Removes bases starting at the end of the sequence if they fall below a certain quality threshold (in this case, we set the threshold at 20).
MINLEN:30 : After removing low quality bases, discard all reads that fall below a certain length (in this case 30 bp).
AVGQUAL:30 : Remove reads falling below an average quality threshold (in this case 30)

* /dev/null récupère les orphan reads de la poubelle

vérifier avec fastqc les statistiques et le graph de qualité pour R1 et R2