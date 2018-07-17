# NGS et génomes bactériens

## Ressources pour le TP NGS du master 2 IMVI
-------------------
-------------------
### Objectifs du TP: 
A partir des données brutes issues d'un séquenceur haut débit, être capable d'évaluer la qualité des séquences, d'assembler un génome, de le comparer à d'autres génomes, de détecter des gènes d'intérêt pour le typage, la virulence et la résistance.
-------------------
-------------------
* **Jamais d'espace ni de signes spéciaux (accents, ponctuations) dans les noms de dossiers ou de fichiers !!!!!**
* **date en format ISO uniquement (2018-11-19)**
-------------------
-------------------
INTRO UNIX
https://clemsonciti.github.io/genomics-workshop/aio/
------

#### 1. Récupérer des génomes de référence
Intérêts: 
* connaitre les caractéristiques de l'espèce (taille génome, GC%, nombre de plasmides)
* récupérer plusieurs génomes de référence complètement séquencés
* récupérer des "drafts"
##### NCBI
https://www.ncbi.nlm.nih.gov/genome/
rechercher Klebsiella pneumoniae [organism]
https://www.ncbi.nlm.nih.gov/genome/815

A noter+++: un génome type de Kp fait 5.6 Mb avec un GC% de 57.2%

Cliquer sur Genome Assembly and Annotation report

Levels: Complete Chromosome Scaffold Contig

Privilégier un génome "complete" pour réference

/!\ Une souche de Kp comprend un chromosome et plusieurs plasmides (gènes de résistance+++) avec des fichiers de séquence indépendants !!

cliquer sur l'"assembly" GCA_000009885.1 puis download the genbank assembly puis choisir le fichier .gbff.gz

##### MAGE
www.genoscope.cns.fr/agc/microscope/home/index.php

choisir une Kp "load into genome browser" > "search/export" > "donwload data" > "organism" (et non "replicon"!!)

Klebsiella pneumoniae subsp. pneumoniae MGH 78578

Klebsiella pneumoniae subsp. pneumoniae NTUH-K2044

Obtention d'un fichier genbank "concaténé" avec chromosome et plasmides

-------------------
-------------------
* On se focalise sur 3 souches de Kp dont on a les fichiers bruts **.fastq.gz**, les étudiants se divisent en 3 groupes et chacun choisi une souche:
**BJ-CH1 ou KpS13 ou SA17**
* Pour info les fichiers bruts **.fastq.gz** ont été downloadé à partir du site **EBI ENA**
-------------------
-------------------
#### 2. Analyser la qualité des reads bruts
ouvrir le terminal et taper fastqc puis faire enter

copier/coller dans le terminal: ctrl+shift+c/v

file > open sélectionner les fichiers fastq du dossier Kp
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

**analyser le rapport** -> plus de 80% classé en Klebsiella = ok !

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

#### 7. Déterminer le mlst sur les assemblages

`mlst --scheme kpneumoniae $^ > $@`

`prokka --centre X --compliant --force --fast --locustag BJ-CH1 --prefix BJ-CH1 --outdir BJ-CH1/prokka --cpus $(CPUS) $^`

`$(SNIPPY) --cpus $(CPUS) --force --outdir KpS13/KpS13 --ref /home/anne/Bureau/FASTQ_ref_Kp/MAGE_plasm_MGH78578.gbk --R1 KpS13/R1.fq.gz --R2 KpS13/R2.fq.gz`
 
