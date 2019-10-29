Anciennes commandes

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
