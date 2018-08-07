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

# Calling SNPs

## Input Requirements
* a reference genome in FASTA or GENBANK format (can be in multiple contigs)
* sequence read file(s) in FASTQ or FASTA format (can be .gz compressed) format
* a folder to put the results in

## Output Files

Extension | Description
----------|--------------
.tab | A simple [tab-separated](http://en.wikipedia.org/wiki/Tab-separated_values) summary of all the variants
.csv | A [comma-separated](http://en.wikipedia.org/wiki/Comma-separated_values) version of the .tab file
.vcf | The final annotated variants in [VCF](http://en.wikipedia.org/wiki/Variant_Call_Format) format
.bam | The alignments in [BAM](http://en.wikipedia.org/wiki/SAMtools) format. Includes unmapped, multimapping reads. Excludes duplicates.
.bam.bai | Index for the .bam file

## Variant Types

Type | Name | Example
-----|------|-------------
snp  | Single Nucleotide Polymorphism |  A => T
mnp  | Multiple Nuclotide Polymorphism | GC => AT
ins  | Insertion | ATT => AGTT
del  | Deletion | ACGG => ACG
complex | Combination of snp/mnp | ATTC => GTTA

# Core SNP phylogeny

If you call SNPs for multiple isolates from the same reference, you can
produce an alignment of "core SNPs" which can be used to build a
high-resolution phylogeny (ignoring possible recombination).  A "core site"
is a genomic position that is present in _all_ the samples.  A core site can
have the same nucleotide in every sample ("monomorphic") or some samples can
be different ("polymorphic" or "variant").  If we ignore the complications
of "ins", "del" variant types, and just use variant sites, these are the "core SNP genome".

## Input Requirements
* a set of Snippy folders which used the same `--ref` sequence.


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

#### utiliser IGV pour visualier un mapping

Snippy a généré 2 fichiers qui nous intéressent (leur nom doit être identique et ils doivent être dans le même folder): **snps.bam** et **snps.bam.bai**

`cd '/home/anne/Bureau/IGV_2.4.10'`
`bash igv.sh`
(attendre un peu)

1- fasta file
the .FASTA file for your reference genome sequence, it can be loaded by clicking on 
Genomes > Load Genome from File or Genomes > Load Genome from URL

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

Tasks
* Manually identify a region without any reads mapping
To obtain the sequence you can right click and select ‘Copy sequence’ then blastn on https://blast.ncbi.nlm.nih.gov/Blast.cgi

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