Utiliser IGV pour visualiser un mapping

Snippy a généré 2 fichiers de mapping que nous allons explorer (leur nom doit être identique et ils doivent être dans le même folder): **snps.bam** et **snps.bam.bai**

`cd '/home/anne/Bureau/IGV_2.4.10'`
`bash igv.sh`
(attendre un peu)

1- fasta file
the .FASTA file for your reference genome sequence, it can be loaded by clicking on 
Genomes > Load Genome from File

/home/anne/Bureau/FASTQ_ref_Kp/MAGE_plasm_MGH78578.fa

/home/anne/Bureau/FASTQ_ref_Kp/MAGE_plasm_NTUHK2044.fa

2- gff file
if you have the gene annotation file, it can be loaded like any other data file via
Files > Load from File

/home/anne/Bureau/FASTQ_ref_Kp/MAGE_plasm_MGH78578.gff

/home/anne/Bureau/FASTQ_ref_Kp/MAGE_plasm_NTUHK2044.gff 

3- bam file
Load the alignment file. Note that IGV requires the .bai index file to also be in the directory of the .bam with the same name.

File > Load From File

Right click on the main area and select "collapsed" and "view as pairs"

This view allows you to understand how paired-reads work !!

4- chercher des régions non couvertes (= régions variables entre les génomes)

you’ll need to create a TDF file which contains a coverage information across the genome. You can do this within IGV:

Select Tools->Run igvtools:

command: count
Now load the BAM alignment file in the Input field and click Run:

Once completed, you can load this TDF file as by:
Select File -> Load from file...

You should then see the extra coverage track which remains visible even after you zoom out.

click droit: bar charts
double cliquez sur les zones non couvertes pour zoomer
