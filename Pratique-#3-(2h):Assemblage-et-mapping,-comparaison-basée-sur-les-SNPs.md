## 1. Assembler avec megahit

megahit est un assembleur basé sur les graphs de Bruijn.
Il est très rapide c'est pour cela que nous allons l'utiliser dans ce TP. Il faut quelques minutes pour réaliser un assemblage alors qu'il faut environ 1h avec spades sur un ordinateur de bureau.

Utiliser les reads nettoyés `(_trim_R1.fq.gz et _trim_R2.fq.gz)`

avec default settings (k list: 21,41,61,81,99)

Allez dans le dossier des fastq trimés

`cd '/home/anne/Desktop/fastq_sub'`

**Copiez seulement la ligne correspondant à votre souche /!\\** puis "enter"

`megahit -1 BJ-CH1_trim_R1.fq.gz -2 BJ-CH1_trim_R2.fq.gz --out-dir BJ-CH1_megahit --min-contig-len 500`

`megahit -1 KpS13_trim_R1.fq.gz -2 KpS13_trim_R2.fq.gz --out-dir KpS13_megahit --min-contig-len 500`

`megahit -1 SA17_trim_R1.fq.gz -2 SA17_trim_R2.fq.gz --out-dir SA17_megahit --min-contig-len 500`

**Rq: assemblage avec spades 3.9.0: ne pas le faire car prends du temps...les résultats se trouvent dans le dossier Spades_assemblies**

Le résultat final de l'assemblage est nommé "final.contigs.fa" et doit faire la taille attendue pour un génome de Kp.


## 2. Evaluer la qualité des assemblages
### a. Quast sur l'assemblage megahit

QUAST: QUality ASsessment Tool for Genome Assemblies
Version: 5.0.2

Usage: 

`python /home/anne/miniconda2/bin/quast [options] <files_with_contigs>`

**ALLEZ DANS LE FOLDER AVEC LES ASSEMBLIES avec cd**

`cd '/home/anne/Desktop/Megahit_assemblies'`

**Copiez seulement la ligne correspondant à votre souche /!\\**

`python /home/anne/miniconda2/bin/quast -o quast_results_BJ-CH1_megahit -r MAGE_plasm_MGH78578.fa BJ-CH1_megahit_contigs.fa`

`python /home/anne/miniconda2/bin/quast -o quast_results_KpS13_megahit -r MAGE_plasm_MGH78578.fa KpS13_megahit_contigs.fa`

`python /home/anne/miniconda2/bin/quast -o uast_results_SA17_megahit -r MAGE_plasm_MGH78578.fa SA17_megahit_contigs.fa`

Allez voir le fichier icarus.html

**copiez collez le fichier report.tsv qui contient les infos importantes sur votre assemblage megahit**

### b. Quast sur l'assemblage publié

**EXPLIQUER CLAIREMENT que l'on utilise quast pour EVALUER 3 assemblages différents**

Total DNA was extracted by the phenol-chloroform method. Libraries were constructed using Nextera technology and sequenced on an Illumina’s HiSeq-2000 using a 2 x 100 nucleotides (nt) paired-end strategy. All reads were processed to remove low quality or artefactual nucleotides, using sequentially sickle (github.com/najoshi/sickle), AlienTrimmer (1), and fqDuplicate (ftp.pasteur.fr/pub/gensoft/projects/fqtools). Read pairs were assembled using clc_novo_assemble (www.clcbio.com/products/clc-genomics-workbench) with a minimum contig size of 500 nt.

`cd '/home/anne/Bureau/FASTQ_ref_Kp/bigsdb_assemblies'`

**A la place de * mettez le nom de votre souche ! ou glisser/déposer le fichier de l'assemblage**

`/home/anne/Bureau/quast-4.6.3/quast.py -o quast_results_bigsdb *.fas`

**Copier les resultats du fichier report.txt pour l'assemblage clc dans un tableur Calc.**

### c. Quast sur l'assemblage spades

`cd '/home/anne/Bureau/FASTQ_ref_Kp/spades_assemblies'`

**A la place de * mettez le nom de votre souche ! ou glisser/déposer le fichier de l'assemblage**

`/home/anne/Bureau/quast-4.6.3/quast.py -o quast_results_spades *.fasta`

**Copier les resultats du fichier report.txt pour l'assemblage spades dans un tableur Calc.**

### d. Comparer dans un tableau les résultats

**Regarder le nombre de contigs et la longueur totale**
**Quels sont les meilleurs assemblages ?**

Rq: on a fait les assemblages Megahit et Spades sur une partie des reads ('subsampling' pour gagner du temps et on a trimmé différement on ne peut donc pas obtenir les exactement les mêmes assemblages)

## 3. Mapping avec snippy

### a. L'identification des SNPs avec snippy ("SNPs Calling")

#### Pour identifier les SNPs avec snippy il faut les fichiers suivants "Input Files":

* a reference genome in FASTA or GENBANK format (can be in multiple contigs)
* sequence read file(s) in FASTQ or FASTA format (can be .gz compressed) format
* a folder to put the results in

#### Snippy va générer les fichiers suivants "Output Files":

Extension | Description
----------|--------------
.tab | A simple [tab-separated](http://en.wikipedia.org/wiki/Tab-separated_values) summary of all the variants
.vcf | The final annotated variants in [VCF](http://en.wikipedia.org/wiki/Variant_Call_Format) format
.bam | The alignments in [BAM](http://en.wikipedia.org/wiki/SAMtools) format. Includes unmapped, multimapping reads. Excludes duplicates.
.bam.bai | Index for the .bam file

**Les différents types de variants sont:**

Type | Name | Example
-----|------|-------------
snp  | Single Nucleotide Polymorphism |  A => T
mnp  | Multiple Nuclotide Polymorphism | GC => AT
ins  | Insertion | ATT => AGTT
del  | Deletion | ACGG => ACG
complex | Combination of snp/mnp | ATTC => GTTA

### b. Mise en pratique de snippy
**ça ne marche pas il faut faire une nouvelle install d'abricate avec conda2 au lieu de 3 ? A tester**
Il faut utiliser python 2.7 au lieu de 3.2:

`conda create -n py27 python=2.7 anaconda`

puis:
`source activate py27`

puis:

`cd '/home/anne/Bureau/RESULTS/FASTQ_trim'`


#### i. On va mapper nos reads trimmés contre un génome de ref annoté (fichier .gbk) avec snippy

* Nous avons 2 génomes de ref:

`MAGE_plasm_MGH78578.gbk`

`MAGE_plasm_NTUHK2044.gbk`

* reads trimmés

`BJ-CH1_trim_R1.fq.gz`

`BJ-CH1_trim_R2.fq.gz`

`KpS13_trim_R1.fq.gz`

`KpS13_trim_R2.fq.gz`

`SA17_trim_R1.fq.gz`

`SA17_trim_R2.fq.gz`

* on peut aussi chercher les snps sur des contigs, dans ce cas on ne peut pas évaluer leur qualité

`MAGE_plasm_NTUHK2044.fa`

`MAGE_plasm_MGH78578.fa`


**Pour faire la phylogénie nous aurons besoin des dossiers snippy qui ont été générés en utilisant la même référence**
* a set of Snippy folders which used the same `--ref` sequence.

#### ii. contre la référence `MAGE_plasm_MGH78578.gbk` 
**Copiez seulement la ligne correspondant à votre souche /!\\**

`snippy --outdir snippy_SA17vsMGH --unmapped --ref MAGE_plasm_MGH78578.gbk --pe1 SA17_trim_R1.fq.gz --pe2 SA17_trim_R2.fq.gz`

`snippy --outdir snippy_KpS13vsMGH --unmapped --ref MAGE_plasm_MGH78578.gbk --pe1 KpS13_trim_R1.fq.gz --pe2 KpS13_trim_R2.fq.gz`

`snippy --outdir snippy_BJ-CH1vsMGH --unmapped --ref MAGE_plasm_MGH78578.gbk --pe1 BJ-CH1_trim_R1.fq.gz --pe2 BJ-CH1_trim_R2.fq.gz`

`snippy --outdir snippy_NTUHKvsMGH --unmapped --ref MAGE_plasm_MGH78578.gbk --ctgs MAGE_plasm_NTUHK2044.fa`

#### iii. contre la référence `MAGE_plasm_NTUHK2044.gbk`
**Copiez seulement la ligne correspondant à votre souche /!\\**

`snippy --outdir snippy_SA17vsNTUHK --unmapped --ref MAGE_plasm_NTUHK2044.gbk --pe1 SA17_trim_R1.fq.gz --pe2 SA17_trim_R2.fq.gz`

`snippy --outdir snippy_KpS13vsNTUHK --unmapped --ref MAGE_plasm_NTUHK2044.gbk --pe1 KpS13_trim_R1.fq.gz --pe2 KpS13_trim_R2.fq.gz`

`snippy --outdir snippy_BJ-CH1vsNTUHK --unmapped --ref MAGE_plasm_NTUHK2044.gbk --pe1 BJ-CH1_trim_R1.fq.gz --pe2 BJ-CH1_trim_R2.fq.gz`

`snippy --outdir snippy_MGHvsNTUHK --unmapped --ref MAGE_plasm_NTUHK2044.gbk --ctgs MAGE_plasm_MGH78578.fa`


#### iv. Aller dans le folder avec les résultats pour toutes les souches:

`cd '/home/anne/Bureau/RESULTS/snippy_results'`

**The snps.txt file in the SNIPPY output contains summary information -> open it !**

**Open the snps.tab file [with gedit then ctrlA ctrlC open LibrOffice Calc and ctrlV] -> understand the output !**

## 4. Utiliser snippy pour faire une phylogénie basée sur les SNPs communs

In order to compare the identified SNPs with each other we need to know if a certain position exists in all isolates = "core sites".  A "core site" is a genomic position that is present in _all_ the samples.  A core site can
have the same nucleotide in every sample ("monomorphic") or some samples can be different ("polymorphic" or "variant").  

**If you call SNPs for multiple isolates from the same reference, you can produce an alignment of "core SNPs" which can be used to build a high-resolution phylogeny (ignoring possible recombination).**

SNIPPY will concatenate the core SNPs, i.e. ignoring sites that are identical in all isolates and in the reference.
For the phylogeny we ignore the complications of "ins", "del" variant types, and just use variant sites, these are the "core SNP genome".

### a. Lancer la recherche des core SNPs pour la ref MGH avec snippy-core:

`cd '/home/anne/Bureau/RESULTS/snippy_results'`

The ‘–aformat’ argument determines the alignment output format. We need a phylip format as input our next tool (phyml)
Rq: PHYLogeny Inference Package (PHYLIP) is a free computational phylogenetics package of programs

`snippy-core --aformat=phylip --prefix core_vsMGH snippy_SA17vsMGH snippy_KpS13vsMGH snippy_BJ-CH1vsMGH snippy_NTUHKvsMGH`

Ouvrez le fichier .aln et le fichier .full.aln -> quelle est la différence ?

### b. Lancer le calcul d'un arbre à partir de l'alignement des core SNPs avec phyml:

`cd '/home/anne/Bureau/RESULTS/snippy_results/core_vsMGH'` 

`phyml -i 'core_vsMGH.aln'`

Compute fast branch supports on the most likely tree
Printing the most likely tree in file `core_vsMGH.aln_phyml_tree.txt`
Ouvrir le fichier tree.txt: the tree is written in a bracket annotation, the Newick format. In order to make sense of it we can better view this in a tree viewer.

### c. Visualiser l'arbre 

Open Dendroscope (icon on the desktop), go to File>Open and choose `core_vsMGH.aln_phyml_tree.txt`

Il y a de nombreuses options pour modifier l'aspect de l'arbre.

### d. Lancer la recherche des core SNPs pour la ref NTUHK

`snippy-core --aformat=phylip --prefix core_vsNTUHK snippy_SA17vsNTUHK snippy_KpS13vsNTUHK snippy_BJ-CH1vsNTUHK snippy_MGHvsNTUHK`

`phyml -i 'core_vsNTUHK.aln'`

Open Dendroscope choose `core_vsNTUHK.aln_phyml_tree.txt`

**Rq1: ces souches sont très éloignées les unes des autres on peut juste dire que NTUHK, KpS13 et SA17 sont plus proches entre elles qu'elles ne le sont de BJ-CH1 et MGH. En pratique si vous recherchez une épidémie les souches seront très proches (quelques SNPs et non des milliers comme ici). La phylogénie moléculaire est une discipline à part entière...**

Rq2: les unmapped reads snps.unmapped.fastq.gz générés par le mapping de snippy peuvent aussi être assemblés et annotés (en général phages et plasmides)

---------------
**A la fin sortez de l'environnement python 2.7 en tapant la commande suivante dans le terminal:**


`source deactivate`

--------------

## 5. Utiliser TABLET pour visualiser un mapping

Snippy a généré 2 fichiers de mapping que nous allons explorer (leur nom doit être identique et ils doivent être dans le même folder): **snps.bam** et **snps.bam.bai**

**Ouvrir TABLET en cliquant sur l’icône (boule rouge)**

### 1- fasta assembly file
the .FASTA file for your reference genome sequence, it can be loaded by clicking on 
"Open Assembly" from the Ribbon Bar

The Primary assembly file refers to the main file containing your alignment data (.bam) 
The Reference/consensus file refers to reference data (.fasta)

`/home/anne/Bureau/Tablet_files/BJ1vsMGH_snps.bam`
`/home/anne/Bureau/Tablet_files/MGHref.fasta`

### 2- GFF3 file
if you have the gene annotation file, it can be loaded 

`/home/anne/Bureau/FASTQ_ref_Kp/MAGE_plasm_MGH78578.gff`

Select Import Features from the Ribbon Bar to import a GFF3 formatted file containing additional feature information that you want to associated with an assembly.

Once a feature file has been loaded, the Features Browser tab will become active whenever a contig is selected that contains features.

### 3- Faire des réglages
Faire un click droit au niveau de la fenêtre CIGAR -> select visible tracks -> décocher CIGAR et cocher CDS
Read packing -> padded (paired end)

Colour schemes -> choisir direction

Right click on the main area and select "collapsed" and "view as pairs"

This view allows you to understand how paired-reads work !!

### 4- Chercher des régions non couvertes

* Chercher des régions non couvertes (= régions variables entre les génomes)
* Quelles sont les fonctions de ces régions variables ?

To obtain the sequence you can right click and select ‘Copy reference subsequence to clipboard’ then blastn on:

`https://blast.ncbi.nlm.nih.gov/Blast.cgi`

ex: `KPN_01428`, `KPN_03404` (on peut aller directement au gène d'intérêt en allant sur le 2ème onglet)
phage, pili

Aller sur MAGE et explorer ces gènes en tapant le numero du gène dans VIEW puis enter

Exercice: trouvez un gène présent dans la référence qui est absent dans votre mapping et donner sa fonction probable

### 5- Identify SNPs manually

Passer à Colour shemes "nucleotides"
Jouer sur le Zoom et sur Variants pour mieux les visualisezr

* Can you find any interesting SNPs? Which genes (if any) are they in? How reliable do they look? 
(Hint – look at the number of reads mapping, their orientation - which strand they are on and how good the base- calls are).

Exercice: trouvez un SNP de qualité et reporter sa position et le gène dans lequel il se trouve

* Identify errors: Note that sequencing errors in Illumina data are quite common. We rely on depth of sequencing to average out these errors. This is why people often mention that a minimum median coverage of 20-30x across the genome is required for accurate SNP-calling with Illumina data.

Exercice: trouvez un faux SNP (erreur de séquençage) et reporter sa position et le gène dans lequel il se trouve

**Recap: SNP/Indel identification**

1. Genuine SNPs/Indels should be present on both read 1 and read 2 (see pairs)

2. Genuine SNPs/Indels should be present on both strands (arrows in two different directions)

3. Genuine SNPs/Indels should be supported by a good (i.e. 20-30x)

depth of coverage (at least 90% concordant)

5. Very important mutations (i.e. ones relied upon in a paper) should be
confirmed via PCR/Sanger sequencing.