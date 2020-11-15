## 1. Annoter avec PROKKA

Allez dans le folder où se trouve votre assemblage:

`cd '/home/anne/Desktop/fastq_sub'`

Sinon allez dans:

cd '/home/anne/Desktop/Megahit_assemblies' 

**Annoter votre assemblage en modifiant comme il faut la commande suivante:**

`prokka nom_de_votre_assemblage.fa --locustag abbreviation_du_nom_de_votre_souche --prefix nom_de_votre_souche --outdir nom_de_votre_souche_prokka`

Exemples:

`prokka BJ-CH1_megahit_contigs.fa --locustag BJ-CH1 --prefix BJ-CH1 --outdir PROKKA_BJ-CH1_megahit`

`prokka KpS13_megahit_contigs.fa --locustag KpS13 --prefix KpS13 --outdir PROKKA_KpS13_megahit`

`prokka SA17_megahit_contigs.fa --locustag SA17 --prefix SA17 --outdir PROKKA_SA17_megahit`

## 2. Visualiser un génome annoté avec ARTEMIS

Taper `art` dans le terminal

File > Open file manager

uploader le fichier .gff généré par PROKKA

Sinon allez dans '/home/anne/Desktop/RESULTS/PROKKA' 

click droit: "show product" et "show gene name"

"Go to" > Navigator permet de chercher par nom ou séquences

## 3. Déterminer le mlst sur les assemblages
Les databases d'allèles ont été téléchargés au préalable ainsi que les profils avec leur correspondance en terme de ST 
(en général le profil: 1 1 1 1 1 1 1 correspond à un ST1)

Allez dans le folder où se trouve votre assemblage:

`cd '/home/anne/Desktop/fastq_sub'`

Sinon allez dans:

cd '/home/anne/Desktop/Megahit_assemblies' 

`mlst --scheme kpneumoniae nom_de_votre_assemblage.fa > mlst_nom_de_votre_souche.txt`

`mlst --scheme kpneumoniae BJ-CH1_megahit_contigs.fa > mlst_BJ-CH1.txt`

`mlst --scheme kpneumoniae KpS13_megahit_contigs.fa > mlst_KpS13.txt`

`mlst --scheme kpneumoniae SA17_megahit_contigs.fa > mlst_SA17.txt`


Quel est le ST de votre souche ? reportez le dans votre compte-rendu

## 4. Identifier les gènes de résistance sur les assemblages
Une des databases les plus utilisées est resFinder

#### Resistance

À lire sur Kp:
Challenges and opportunities for whole-genome sequencing–based surveillance of antibiotic resistance

`abricate nom_de_votre_assemblage.fa > abricate_resfinder_nom_de_votre_souche.txt`

`abricate BJ-CH1_megahit_contigs.fa > abricate_resfinder_BJ-CH1.txt`

`abricate KpS13_megahit_contigs.fa > abricate_resfinder_KpS13.txt`

`abricate SA17_megahit_contigs.fa > abricate_resfinder_SA17.txt`


Rq: par défaut abricate cherche dans la database resfinder

Quels sont les gènes de résistance de votre souche ? reportez le dans votre compte-rendu en interprétant à quels antibiotiques pensez vous que la souche va résister

(voir la liste)

## Output

Abricate produces a tap-separated output file with the following columns:

Column | Example | Description
-------|---------|------------
FILE | Ecoli.fna | The filename this hit came from
SEQUENCE | contig000324 | The sequence in the filename
START | 23423 | Start coordinate in the sequence
END | 24117 | End coordinate
GENE | tet(M) | AMR gene name
COVERAGE | 1-1920/1920 | What proportion of the gene is in our sequence
COVERAGE_MAP | =============== | A visual represenation
GAPS | 1/4 | Openings / gaps in subject and query - possible psuedogene?
%COVERAGE | 100.00% | Proportion of gene covered 
%IDENTITY | 99.95% | Proportion of exact nucleotide matches
DATABASE | card | The database this sequence comes from
ACCESSION | NC_009632:49744-50476 | The genomic source of the sequence
PRODUCT | aminoglycoside O-phosphotransferase APH(3')-IIIa | Gene product (if available)

## Caveats

* Does not find mutational resistance, only acquired genes.
* Sometimes two heavily overlapping genes will be reported for the same locus
* use uptodate databases !

![Liste des gènes de résistance](https://github.com/DrAnneJ/Articles_upload/blob/master/list_gene_res.png)

## 5. Identifier les gènes de virulence sur les assemblages
Une des databases les plus utilisées est VFDB

[http://www.mgc.ac.cn/cgi-bin/VFs/genus.cgi?Genus=Klebsiella](http://www.mgc.ac.cn/cgi-bin/VFs/genus.cgi?Genus=Klebsiella)

`abricate --db vfdb nom_de_votre_assemblage.fa > abricate_vfdb_nom_de_votre_souche.txt`

`abricate --db vfdb BJ-CH1_megahit_contigs.fa > abricate_vfdb_BJ-CH1.txt`

`abricate --db vfdb KpS13_megahit_contigs.fa > abricate_vfdb_KpS13.txt`

`abricate --db vfdb SA17_megahit_contigs.fa > abricate_vfdb_SA17.txt`


Quels sont les gènes de virulence de votre souche ? reportez le dans votre compte-rendu en interprétant (bibliographie)