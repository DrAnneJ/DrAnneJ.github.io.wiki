# NGS et génomes bactériens

## Ressources pour le TP NGS du master 2 IMVI

### Objectifs du TP: 
A partir des données brutes issues d'un séquenceur haut débit, être capable d'évaluer la qualité des séquences, d'assembler un génome, de le comparer à d'autres génomes, de détecter des gènes d'intérêt pour le typage, la virulence et la résistance.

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
#### 2. Analyser la qualité des reads bruts
ouvrir le terminal et taper fastqc puis faire enter

file > open sélectionner les fichiers fastq du dossier Kp