## 1.  Pourquoi utiliser des génomes de référence ?
Un génome de référence est un génome qui a déjà été séquencé et qui est génétiquement très proche des isolats que nous aimerions analyser. La sélection d'un génome de référence très proche n'est pas triviale !

Intérêts des génomes de référence: 
* connaitre les caractéristiques de l'espèce (taille génome, GC%, nombre de plasmides)
* utiliser la séquence des génomes de référence complètement séquencés
* utiliser la séquence des génomes de référence incomplets ("drafts")

## 2.  Utilisation de la database NCBI
**Presque tous les génomes séquencés sont disponibles sur cette database mais ils sont à la fois difficile à trouver (si on ne possède pas leur numéro d'accession exact) et difficile à télécharger**

Aller sur (faite un clic droit et ouvrez une nouvelle fenêtre):

[https://www.ncbi.nlm.nih.gov/genome](https://www.ncbi.nlm.nih.gov/genome)

Rechercher l'espèce _K. pneumoniae_ en tapant ce qui suit dans la barre de recherche:

`Klebsiella pneumoniae [organism]`

Cette recherche vous amène sur une page résumant les caractéristiques de l'espèce:

[https://www.ncbi.nlm.nih.gov/genome/815](https://www.ncbi.nlm.nih.gov/genome/815)

A noter+++ pour la suite du TP: 
**un génome type de Kp fait 5.6 Mb avec un GC% de 57.2%**

Cliquer sur: 

`"Genome Assembly and Annotation report"`

**"Levels" possibles en terme de finition des assemblages :**

**Complete > Chromosome > Scaffold > Contig**

Toujours privilégier un génome "complete" pour référence

**/!\ Une souche de Kp comprend un chromosome et plusieurs plasmides (gènes de résistance+++) avec des fichiers de séquence indépendants !!**

cliquer sur l'"assembly":

`GCA_000009885.1`

Cette recherche vous amène sur cette page:

[https://www.ncbi.nlm.nih.gov/assembly/GCA_000009885.1](https://www.ncbi.nlm.nih.gov/assembly/GCA_000009885.1)

puis cliquez sur (à droite de la page):

`download the genbank assembly`

puis choisir le fichier avec l'extension .gbff.gz

#### MAGE (très bonnes annotations)
www.genoscope.cns.fr/agc/microscope/home/index.php

choisir une Kp "load into genome browser" > "search/export" > "donwload data" > "organism" (et non "replicon"!!)

Klebsiella pneumoniae subsp. pneumoniae MGH 78578

Klebsiella pneumoniae subsp. pneumoniae NTUH-K2044

Obtention d'un fichier genbank "concaténé" avec chromosome et plasmides

#### EMBL-EBI (interface la plus claire)
European Molecular Biology Laboratory (EMBL)
The European Nucleotide Archive ENA

https://www.ebi.ac.uk/ena

#### PATRIC (les meilleures metadonnées)

https://www.patricbrc.org/search/

-------------------
-------------------
* On se focalise sur 3 souches de Kp dont on a les fichiers bruts **.fastq.gz**, les étudiants se divisent en 3 groupes et chacun choisi une souche:
**BJ-CH1 ou KpS13 ou SA17**
* Pour info les fichiers bruts **.fastq.gz** ont été downloadé à partir du site **EBI ENA**
-------------------
-------------------

On ne dézippe jamais les fichiers bruts .fastq.gz si on veut en voir le contenu on tape dans le terminal:

`zcat path/to/fichier.fq.gz | head`

ou

`gunzip -c path/to/fichier.fq.gz | head`