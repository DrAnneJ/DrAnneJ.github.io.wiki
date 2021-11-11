-------------------
-------------------
### Objectifs du TP: 
**A partir des données brutes issues d'un séquenceur haut débit, être capable d'évaluer la qualité des séquences, d'assembler un génome, de le comparer à d'autres génomes, de détecter des gènes d'intérêt pour le typage, la virulence et la résistance.**
-------------------
-------------------

**Rappel pour l'utilisation du terminal**

* **Jamais d'espace ni de signes spéciaux (accents, ponctuations) dans les noms de dossiers ou de fichiers !!!!!**

* **date en format ISO uniquement (2018-11-19)**

* pour copier/coller dans le terminal: ctrl+shift+c/v

* glisser déposer les dossiers ou les fichiers directement dans le terminal pour que leurs "chemins" s'affichent

* pour arrêter un processus en cours dans le terminal: ctrl+c

* Créez votre cahier de manip éléctronique c. à d. un simple fichier texte

allez sur le bureau en tapant ce qui suit dans le terminal puis "enter":

`cd '/home/anne/Desktop'`

tapez ensuite ce qui suit mais avec votre nom (!) puis "enter":

`touch votrenom_notebook.txt`

**votre fichier texte se trouve maintenant sur le bureau, ouvrez le et copier/coller toutes vos commandes ainsi que vos résultats.**

**Nous allons visiter différentes databases permettant de récupérer des génomes et des séquences brutes (.fastq.gz).**
**Ne téléchargez rien car les séquences sont déjà prêtes.**

## 1.  Pourquoi utiliser des génomes de référence ?
Un génome de référence est un génome qui a déjà été séquencé et qui est génétiquement très proche des isolats que nous aimerions analyser. La sélection d'un génome de référence très proche n'est pas triviale !

Intérêts des génomes de référence: 
* connaitre les caractéristiques de l'espèce (taille génome, GC%, nombre de plasmides)
* utiliser la séquence des génomes de référence complètement séquencés
* utiliser la séquence des génomes de référence incomplets ("drafts")

[PPT DB](https://github.com/DrAnneJ/Articles_upload/blob/master/2-Cours_DB.pdf)

## 2.  Utilisation de la database NCBI
**Presque tous les génomes séquencés sont disponibles sur cette database mais ils sont à la fois difficile à trouver (si on ne possède pas leur numéro d'accession exact) et difficile à télécharger**

a. Aller sur (faite un clic droit et ouvrez une nouvelle fenêtre):

[https://www.ncbi.nlm.nih.gov/genome](https://www.ncbi.nlm.nih.gov/genome)

b. Rechercher l'espèce _K. pneumoniae_ en tapant ce qui suit dans la barre de recherche:

`Klebsiella pneumoniae [organism]`

Cette recherche vous amène sur une page résumant les caractéristiques de l'espèce:

[https://www.ncbi.nlm.nih.gov/genome/815](https://www.ncbi.nlm.nih.gov/genome/815)

A noter+++ pour la suite du TP: 
**un génome type de Kp fait 5.6 Mb avec un GC% de 57.2%**

c. Cliquer sur: 

`"Genome Assembly and Annotation report"`

**"Levels" possibles en terme de finition des assemblages :**

**Complete > Chromosome > Scaffold > Contig**

Toujours privilégier un génome "complete" pour référence

**/!\ Une souche de Kp comprend un chromosome et plusieurs plasmides (gènes de résistance+++) avec des fichiers de séquence indépendants !!**

d. cliquer sur l'"assembly":

`GCA_000240185.2`

Cette recherche vous amène sur cette page:

[https://www.ncbi.nlm.nih.gov/assembly/GCA_000240185.2](https://www.ncbi.nlm.nih.gov/assembly/GCA_000240185.2)

e. puis cliquez sur (à droite de la page):

`FTP directory for GenBank assembly`

Cette recherche vous amène sur cette page:

[ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/240/185/GCA_000240185.2_ASM24018v2](ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/240/185/GCA_000240185.2_ASM24018v2)

f. choisir le fichier avec l'extension .gbff.gz

Cette recherche vous amène sur cette page:

[ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/240/185/GCA_000240185.2_ASM24018v2/GCA_000240185.2_ASM24018v2_genomic.gbff.gz](ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/240/185/GCA_000240185.2_ASM24018v2/GCA_000240185.2_ASM24018v2_genomic.gbff.gz)

Pas la peine de le télécharger, il est déjà sur le bureau. Ouvrez, c'est un texte en format gbk. Regardez le nombre d' "ACCESSION", le chromosome et les plasmides sont "concaténés" dans un fichier unique.

Tapez `art` dans votre terminal pour lancer le programme Artemis qui permet la visualisation des génomes annotés.
Allez dans "File" puis "Open file manager", permettez la recherche dans "All files" et non pas seulement les "Artemis files" puis ouvrez le fichier .gbff qui est dans "anne>Desktop"


## 3.  Utilisation de la database MAGE
**Les annotations sont corrigées et de très bonne qualité. Il y a beaucoup moins de génomes que dans NCBI mais la plupart des génomes de référence sont dans cette database.**

a. Aller sur (faite un clic droit et ouvrez une nouvelle fenêtre):

[https://mage.genoscope.cns.fr/microscope/mage/viewer.php](https://mage.genoscope.cns.fr/microscope/mage/viewer.php)

b. choisir la souche de Kp que l'on veut télécharger dans la "loupe"

Klebsiella pneumoniae subsp. pneumoniae MGH 78578

Klebsiella pneumoniae subsp. pneumoniae NTUH-K2044

"load into genome browser"

Dans le menu choisir:

"search/export" > "donwload data" > "organism" (et non "replicon"!!)

ce qui vous mène à cette adresse:

[http://www.genoscope.cns.fr/agc/microscope/search/exportForm.php?mode=ORG](http://www.genoscope.cns.fr/agc/microscope/search/exportForm.php?mode=ORG)

Obtention d'un fichier genbank unique "concaténé" avec chromosome et plasmides

Rq: pour les génomes complets pseudomolecule = contigs

Rq: les fichiers gbk et gff de MAGE sont toujours complets c'est à dire qu'ils contiennent les annotations et les séquences alors que ceux de NCBI sont souvent incomplets

## 4.  Utilisation de la database EMBL-EBI 
**Database aussi complète que celle de NCBI mais interface plus claire pour le téléchargement notamment pour les fichiers bruts de type fastq.**

European Molecular Biology Laboratory (EMBL)
The European Nucleotide Archive ENA

[https://www.ebi.ac.uk/ena](https://www.ebi.ac.uk/ena)

Taper directement le nom de la bactérie qui vous intéresse dans la barre de recherche:

ex: MGH 78578

ce qui vous mène à cette adresse:

[https://www.ebi.ac.uk/ena/data/search?query=MGH+78578](https://www.ebi.ac.uk/ena/data/search?query=MGH+78578)

Allez voir si vous trouvez des fichiers bruts (.fastq.gz)

## 5.  Utilisation de la database PATRIC
**Database très complète notamment pour les metadonnées cliniques associées aux souches+++.**

[https://www.patricbrc.org/search/](https://www.patricbrc.org/search/)

Taper directement le nom de la bactérie qui vous intéresse dans la barre de recherche:

ex: MGH 78578

ce qui vous mène à cette adresse:

[https://www.patricbrc.org/view/Genome/272620.9](https://www.patricbrc.org/view/Genome/272620.9)

L'intérêt de Patric ce sont les "SERVICES" gratuits (Assemblage, annotation, métagénomique...).

-------------------
-------------------
# Pour la suite du TP:

* On se focalise sur 3 souches de Kp dont on a les fichiers bruts **.fastq.gz**
* les étudiants se divisent en 3 groupes et chacun choisi une souche:
  * **BJ-CH1**
  
  * **ou KpS13**

  * **ou SA17**


* Pour info les fichiers bruts **.fastq.gz** ont été downloadé à partir du site **EBI ENA**
* Afin d'en réduire la taille de 1 Go à 50 Mo une partie des reads a été retirée

-------------------
-------------------
# BONUS

Problème classique et souvent insoluble : les nom BJ-CH1, KpS13 et SA17 sont tirés de la publication (Bialek-Davenet 2014) mais les souches ne sont pas déposées sous ces noms dans les DB !!!!!! 

BJ-CH1 = SB4450
  
KpS13 = SB3434

SA17 = SB3434

* Essayer de trouver les fichiers bruts **.fastq.gz** à partir du site **EBI ENA**