#### 5. Assembler avec megahit
Utiliser les reads nettoyés _trim_R1.fq.gz et _trim_R2.fq.gz

avec default settings (k list: 21,41,61,81,99)

`megahit -1 BJ-CH1_trim_R1.fq.gz -2 BJ-CH1_trim_R2.fq.gz --out-dir BJ-CH1_megahit --min-contig-len 500`


#### 6. Evaluer l'assemblage
Quast
QUAST: QUality ASsessment Tool for Genome Assemblies
Version: 4.6.3, 1f2766b

Usage: python /home/anne/Bureau/quast-4.6.3/quast.py [options] <files_with_contigs>

`/home/anne/Bureau/quast-4.6.3/quast.py -o quast_results_BJ-CH1_megahit '/home/anne/Bureau/FASTQ_ref_Kp/BJ-CH1_megahit/final.contigs.fa'`

#### Mapping avec snippy

-> les unmapped reads à regarder avec kraken/mash screen

General comments for identifying variants-of-interest

Things to consider when looking for variants-of-interest:

    The quality score of the variant call.
        Do we call the variant with a higher then normal score?
    The mapping quality score.
        How confident are we that the reads were mapped at the position correctly?
    The location of the SNP.
        SNPs in larger contigs are probably more interesting than in tiny contigs.
        Does the SNP overlap a coding region in the genome annotation?
    The type of SNP.
        substitutions vs. indels


#### utiliser tablet pour visualier un mapping

ouvrir tablet
"open assembly"
primary assembly= fichier snps.bam généré par snippy
reference= MGH78578 (ref.fa)

rechercher des endroits non couverts -> probleme on n'a pas d'annotation dan sla seq de ref donc on ne sait pas ce que c'est !

#### utiliser IGV pour visualier un mapping
cd '/home/anne/Bureau/IGV_2.4.10'
bash igv.sh
(attendre un peu)

bam - (*.bam) - Display individual reads.  Bam files need to be sorted, and they need to have an index file along with the bam file to help the genome browser efficiently find reads in the bam file.  It's best to use a local browser like IGV when visualizing bam files.

# NOMMER les 2 files .sorted.bam et .sorted.bai pour IGV dans le même folder

# visualisation
launch IGV

1-import reference: Click on 'Genomes ->Create .genome file...'
importer le fichier fasta (FASTA file) et le fichier gff (Gene file), donner un nom (Descriptive name)

OU++++++: If you have the .FASTA file for your reference genome sequence, it can be loaded by clicking on Genomes > Load Genome from File or Genomes > Load Genome from URL. In this case, the gene annotations will not be loaded automatically, but if you have the gene annotation file, it can be loaded like any other data file via the Files > Load from menus. An alternative is to package all the genome information into a single .genome file, as described above. 

2-Load the alignment file. Note that IGV requires the .bai index file to also be in the directory of the .bam with the same name.
NOMMER les 2 files .sorted.bam et .sorted.bai
File > Load From File (et non pas Genome > load from file !!!!!!!!!!)

on peut directement utiliser le .bam et le .bai de snippy !!
