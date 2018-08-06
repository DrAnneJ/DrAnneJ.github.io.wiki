#### 5. Assembler avec megahit
Utiliser les reads nettoyés _trim_R1.fq.gz et _trim_R2.fq.gz

avec default settings (k list: 21,41,61,81,99)

`megahit -1 BJ-CH1_trim_R1.fq.gz -2 BJ-CH1_trim_R2.fq.gz --out-dir BJ-CH1_megahit --min-contig-len 500`

`megahit -1 KpS13_trim_R1.fq.gz -2 KpS13_trim_R2.fq.gz --out-dir KpS13_megahit --min-contig-len 500`

`megahit -1 SA17_trim_R1.fq.gz -2 SA17_trim_R2.fq.gz --out-dir SA17_megahit --min-contig-len 500`

**Rq: assemblage avec spades 3.9.0: ne pas le faire car prends du temps...les résultats se trouvent dans le dossier Spades_assemblies**

`for file1 in *R1*fq.gz`
`do`
`file2=${file1/R1/R2}`
`out=${file1%%.fq.gz}_output`
`spades.py --careful -1 $file1 -2 $file2 -o $out &`
`done`


#### 6. Evaluer l'assemblage
**Quast sur l'assemblage megahit**

QUAST: QUality ASsessment Tool for Genome Assemblies
Version: 4.6.3, 1f2766b

Usage: python /home/anne/Bureau/quast-4.6.3/quast.py [options] <files_with_contigs>

`/home/anne/Bureau/quast-4.6.3/quast.py -o quast_results_BJ-CH1_megahit '/home/anne/Bureau/FASTQ_ref_Kp/BJ-CH1_megahit/final.contigs.fa'`

`/home/anne/Bureau/quast-4.6.3/quast.py -o quast_results_KpS13_megahit '/home/anne/Bureau/FASTQ_ref_Kp/KpS13_megahit/final.contigs.fa'`

`/home/anne/Bureau/quast-4.6.3/quast.py -o quast_results_SA17_megahit '/home/anne/Bureau/FASTQ_ref_Kp/SA17_megahit/final.contigs.fa'`

**Quast sur l'assemblage publié**

Total DNA was extracted by the phenol-chloroform method. Libraries were constructed using Nextera technology and sequenced on an Illumina’s HiSeq-2000 using a 2 x 100 nucleotides (nt) paired-end strategy. All reads were processed to remove low quality or artefactual nucleotides, using sequentially sickle (github.com/najoshi/sickle), AlienTrimmer (1), and fqDuplicate (ftp.pasteur.fr/pub/gensoft/projects/fqtools). Read pairs were assembled using clc_novo_assemble (www.clcbio.com/products/clc-genomics-workbench) with a minimum contig size of 500 nt.

`cd '/home/anne/Bureau/FASTQ_ref_Kp/bigsdb_assemblies'`

`/home/anne/Bureau/quast-4.6.3/quast.py -o quast_results_bigsdb *.fas`

**Quast sur l'assemblage spades**

`cd '/home/anne/Bureau/FASTQ_ref_Kp/spades_assemblies'`

`/home/anne/Bureau/quast-4.6.3/quast.py -o quast_results_spades *.fasta`

**Comparer dans un tableau les résultats**

Regarder le nombre de contigs et la longueur totale
Quels sont les meilleurs assemblages ?

Rq: on a fait les assemblages Megahit et Spades sur une partie des reads ('subsampling' pour gagner du temps et on a trimmé différement on ne peut donc pas obtenir les exactement les mêmes assemblages)


#### Mapping avec snippy

`cd '/home/anne/Bureau/FASTQ_trim'`

**On va mapper nos reads trimmés contre un génome de ref annoté (fichier .gbk) avec snippy**

* ref:

MAGE_plasm_MGH78578.gbk

MAGE_plasm_NTUHK2044.gbk

* reads trimmés

BJ-CH1_trim_R1.fq.gz

BJ-CH1_trim_R2.fq.gz

KpS13_trim_R1.fq.gz

KpS13_trim_R2.fq.gz

SA17_trim_R1.fq.gz

SA17_trim_R2.fq.gz

* contre ref MAGE_plasm_MGH78578.gbk

`snippy --outdir snippy_SA17vsMGH --unmapped --ref MAGE_plasm_MGH78578.gbk --pe1 SA17_trim_R1.fq.gz --pe2 SA17_trim_R2.fq.gz`

`snippy --outdir snippy_KpS13vsMGH --unmapped --ref MAGE_plasm_MGH78578.gbk --pe1 KpS13_trim_R1.fq.gz --pe2 KpS13_trim_R2.fq.gz`

`snippy --outdir snippy_BJ-CH1vsMGH --unmapped --ref MAGE_plasm_MGH78578.gbk --pe1 BJ-CH1_trim_R1.fq.gz --pe2 BJ-CH1_trim_R2.fq.gz`

Rq:
`snippy-core --prefix core_vsMGH snippy_SA17vsMGH snippy_KpS13vsMGH snippy_BJ-CH1vsMGH`

* contre ref MAGE_plasm_NTUHK2044.gbk

`snippy --outdir snippy_SA17vsNTUHK --unmapped --ref MAGE_plasm_NTUHK2044.gbk --pe1 SA17_trim_R1.fq.gz --pe2 SA17_trim_R2.fq.gz`

`snippy --outdir snippy_KpS13vsNTUHK --unmapped --ref MAGE_plasm_NTUHK2044.gbk --pe1 KpS13_trim_R1.fq.gz --pe2 KpS13_trim_R2.fq.gz`

`snippy --outdir snippy_BJ-CH1vsNTUHK --unmapped --ref MAGE_plasm_NTUHK2044.gbk --pe1 BJ-CH1_trim_R1.fq.gz --pe2 BJ-CH1_trim_R2.fq.gz`

Rq:
`snippy-core --prefix core_vsNTUHK snippy_SA17vsNTUHK snippy_KpS13vsNTUHK snippy_BJ-CH1vsNTUHK`



-> les unmapped reads à regarder avec kraken
Rq: on peut assembler ces unmapped reads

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

on peut directement utiliser le .bam et le .bai de snippy !!

1- fasta file
If you have the .FASTA file for your reference genome sequence, it can be loaded by clicking on 
Genomes > Load Genome from File or Genomes > Load Genome from URL. 

2- gff file
In this case, the gene annotations will not be loaded automatically, but if you have the gene annotation file, 
it can be loaded like any other data file via the Files > Load from menus. 

(An alternative is to package all the genome information into a single .genome file, as described above.) 

3- bam file
Load the alignment file. Note that IGV requires the .bai index file to also be in the directory of the .bam with the same name.
(les 2 files .sorted.bam et .sorted.bai doivent etre ds le meme folder !)

File > Load From File

Right click on the main area and select view as pairs

Plus interessant: utiliser IGV pour voir le coverage global et identifier les gaps 2017_Workshop_on_Genomics.pdf

you’ll need to create a TDF file which contains a coverage information across windows of X number of bases across the genome. You can do this within IGV:
Select Tools->Run igvtools:
command: count
Now load the BAM alignment file in the Input field and click Run:

Once completed, you can load this TDF file as by:
Select File -> Load from file...

You should then see the extra coverage track which remains visible even after you zoom out.

Tasks
* Manually identify a region without any reads mapping
To obtain the sequence you can right click and select ‘Copy consensus sequence’
blast
* Identify SNPs and Indels manually
Can you find any SNPs? Which genes (if any) are they in? How reliable do they look? (Hint – look at the number of reads mapping, their orientation - which strand they are on and how bright the base- calls are).
Zoom in to maximum magnification at the site of the SNP. Can you determine whether a SNP results in a synonymous (i.e. silent) or non-synonymous change in the amino acid?
Well it is pretty conclusive we have coverage of about 60X either side of the deletion and nothing at all within. There are nice clean edges to the start and end of the deletion. We also have paired reads which span the deletion. This is exactly what you would expect if the two regions of coverage were actually joined together.
* Identify errors: Note that sequencing errors in Illumina data are quite common (look at the odd bases showing up in the screen above. We rely on depth of sequencing to average out these errors. This is why people often mention that a minimum median coverage of 20-30x across the genome is required for accurate SNP-calling with Illumina data.

Recap: SNP/Indel identification
1. Only changes from the reference sequence are displayed in IGV
2. Genuine SNPs/Indels should be present on both read 1 and read 2 (see pairs)
3. Genuine SNPs/Indels should be present on both strands (arrows in two different directions)
4. Genuine SNPs/Indels should be supported by a good (i.e. 20-30x)
depth of coverage (at least 90% concordant)
4. Very important mutations (i.e. ones relied upon in a paper) should be
confirmed via PCR/Sanger sequencing.