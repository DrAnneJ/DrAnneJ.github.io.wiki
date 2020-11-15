## 1. Annoter avec RAST

[Site officiel RAST](https://rast.nmpdr.org/)

L'annotation par RAST est disponible via PATRIC

![](https://github.com/DrAnneJ/Articles_upload/blob/master/patric_annnot.png)

Regardez le `GenomeReport.html`

`Protein-Encoding Genes with Functional Assignment`

`Protein-Encoding Genes without Functional Assignment`

Combien y a t il de genes codant des protéines ?

Connaissant la taille du génome, quelle est la longueur moyenne d'un gène ?

## 2. Visualiser un génome annoté avec ARTEMIS ou UGENE

[UGENE](http://ugene.net/)

[ARTEMIS](http://sanger-pathogens.github.io/Artemis/Artemis/)

A installer en local sur son ordinateur

## 3. Déterminer le mlst sur les assemblages
Il existe des databases d'allèles et de profils avec leur correspondance en terme de ST 
(en général le profil: 1 1 1 1 1 1 1 correspond à un ST1)

![](https://github.com/DrAnneJ/Articles_upload/blob/master/Scheme-mlst.png)
credit image: Werner Ruppitsch

Aller sur le site:
[CGE MLST 2.0](https://cge.cbs.dtu.dk/services/MLST/)

![](https://github.com/DrAnneJ/Articles_upload/blob/master/cge_mlst.png)

**Renseigner correctement l'espèce et le type de data (fastq ou contigs)**

Quel est le ST de votre souche ? reportez le dans votre compte-rendu

## 4. Identifier les gènes de résistance
Les databases les plus utilisées sont resFinder et CARD

Vous pouvez utiliser le site CGE ou Patric

[CGE ResFinder](https://cge.cbs.dtu.dk/services/ResFinder/)

![](https://github.com/DrAnneJ/Articles_upload/blob/master/cge_resfinder.png)

![](https://github.com/DrAnneJ/Articles_upload/blob/master/Patric_card_mapping.png)

#### Resistance

Quels sont les gènes de résistance de votre souche ? reportez le dans votre compte-rendu en interprétant à quels antibiotiques pensez vous que la souche va résister

## Caveats
* Best for acquired genes
* Does not find unknown mutational resistance
* Sometimes two heavily overlapping genes will be reported for the same locus
* use uptodate databases !

![Liste des gènes de résistance](https://github.com/DrAnneJ/Articles_upload/blob/master/list_gene_res.png)

## 5. Identifier les gènes de virulence
Une des databases les plus utilisées est VFDB

[VFDB site](http://www.mgc.ac.cn/cgi-bin/VFs/v5/main.cgi)

![](https://github.com/DrAnneJ/Articles_upload/blob/master/patric_vfdb.png)


Quels sont les gènes de virulence de votre souche ? reportez le dans votre compte-rendu en interprétant (bibliographie)