# NGS et génomes bactériens

## Ressources pour le TP NGS du master 2 IMVI

### Objectifs du TP: 
A partir des données brutes issues d'un séquenceur haut débit, être capable d'évaluer la qualité des séquences, d'assembler un génome, de le comparer à d'autres génomes, de détecter des gènes d'intérêt pour le typage, la virulence et la résistance.

* **Jamais d'espace ni de signes spéciaux (accents, ponctuations) dans les noms de dossiers ou de fichiers !!!!!**
* **date en format ISO uniquement (2018-11-19)**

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

#### 3. Quelles espèces ont été séquencées
vérifier les reads avec Kraken

**Pour se mettre dans le dossier de travail qui est sur le bureau:**
* ouvrir le terminal et taper 'cd' puis glisser-deposer le dossier et faire enter
**copier/coller dans le terminal les commandes: ctrl+shift+c/v**

kraken --preload --paired BJ-CH1_ERR562356_sub_1.fastq.gz BJ-CH1_ERR562356_sub_2.fastq.gz | kraken-report > kraken-report_BJ-CH1.txt

kraken --preload --paired KpS13_ERR560502_sub_1.fastq.gz KpS13_ERR560502_sub_2.fastq.gz | kraken-report > kraken-report_KpS13.txt

kraken --preload --paired  | kraken-report > kraken-report_.txt

**analyser le rapport** -> plus de 80% classé en Klebsiella = ok !

#### 4. Nettoyer les reads

trimmomatic

trimmomatic PE -phred33 BJ-CH1_ERR562356_sub_1.fastq.gz BJ-CH1_ERR562356_sub_2.fastq.gz BJ-CH1_trim_R1.fq.gz /dev/null BJ-CH1_trim_R2.fq.gz /dev/null ILLUMINACLIP:trimmomatic.fa:1:30:11 LEADING:10 TRAILING:10 MINLEN:30

trimmomatic PE -phred33  

trimmomatic PE -phred33 


This will perform the following:

    Remove adapters (ILLUMINACLIP:fichier)
    Remove leading low quality or N bases (below quality 10) (LEADING:10)
    Remove trailing low quality or N bases (below quality 10) (TRAILING:10)
    Drop reads below the 30 bases long (MINLEN:30)
    /dev/null récupère les orphan reads de la poubelle

vérifier avec fastqc les statistiques et le graph de qualité pour R1 et R2

#### 5. Assembler avec megahit
Utiliser les reads nettoyés _trim_R1.fq.gz et _trim_R2.fq.gz

avec default settings (k list: 21,41,61,81,99)
megahit -1 BJ-CH1_trim_R1.fq.gz -2 BJ-CH1_trim_R2.fq.gz --out-dir BJ-CH1_megahit --min-contig-len 500

megahit --min-count 3 --k-list 21,31,41,53,75,97,111,127 --memory 0.5 -1 BJ-CH1_trim_R1.fq.gz -2 BJ-CH1_trim_R2.fq.gz --out-dir BJ-CH1_megahit --min-contig-len 500
je ne sais pas ce que veut dire cette option:
--min-count              <int>          minimum multiplicity for filtering (k_min+1)-mers [2]

#### 6. Evaluer l'assemblage
Quast
QUAST: QUality ASsessment Tool for Genome Assemblies
Version: 4.6.3, 1f2766b
Usage: python /home/anne/Bureau/quast-4.6.3/quast.py [options] <files_with_contigs>

/home/anne/Bureau/quast-4.6.3/quast.py -o quast_results_BJ-CH1_megahit '/home/anne/Bureau/FASTQ_ref_Kp/BJ-CH1_megahit/final.contigs.fa'

#### 7. Déterminer le mlst sur les assemblages

mlst --scheme kpneumoniae $^ > $@

prokka --centre X --compliant --force --fast --locustag BJ-CH1 --prefix BJ-CH1 --outdir BJ-CH1/prokka --cpus $(CPUS) $^

$(SNIPPY) --cpus $(CPUS) --force --outdir KpS13/KpS13 --ref /home/anne/Bureau/FASTQ_ref_Kp/MAGE_plasm_MGH78578.gbk --R1 KpS13/R1.fq.gz --R2 KpS13/R2.fq.gz
 
