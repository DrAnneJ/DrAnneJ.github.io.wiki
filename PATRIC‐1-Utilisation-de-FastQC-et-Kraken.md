## 1. Uploader vos fichiers FastQ R1 et R2 dans PATRIC

[Patric](https://www.patricbrc.org/)

Aller dans votre WORKSPACE

Faire UPLOAD en choisissant la catégorie "reads"

![](https://github.com/DrAnneJ/Articles_upload/blob/master/Patric_myjobs.png)

## 2. Quelles espèces ont été séquencées ?
**étape préalable à toutes les analyses**

Il est très fréquent soit de n'avoir pas séquencé ce que l'on pensait, soit d'avoir un mélange de souches !!

Il faut donc faire **systématiquement** ce test de vérification des reads.

Nous allons vérifier les reads avec Kraken.

![](https://github.com/DrAnneJ/Articles_upload/blob/master/Patric_taxonomy.png)
[Kraken2 Patric](https://www.patricbrc.org/app/TaxonomicClassification)

Allez voir le resultat `report.txt`
![](https://github.com/DrAnneJ/Articles_upload/blob/master/Patric_krake_report.png)

La sortie --report est délimitée par des tabulations, avec une ligne par taxon. Les items, de gauche à droite, sont les suivants :

* Percentage of reads covered by the clade rooted at this taxon
* Number of reads covered by the clade rooted at this taxon
* Number of reads assigned directly to this taxon
* A rank code, indicating (U)nclassified, (D)omain, (K)ingdom, (P)hylum, (C)lass, (O)rder, (F)amily, (G)enus, or (S)pecies. All other ranks are simply “-“.
* NCBI Taxonomy ID
* The indented scientific name

**analyser le résultat de Kraken** -> Notez dans votre rapport le % de reads classés dans votre espèce d'intérêt

**Trouver le génome le plus proche dans les databases**

https://www.patricbrc.org/app/GenomeDistance

Noter le nom de la souche et son MLST

## 2. Analyser la qualité des reads bruts
**Première étape préalable à toutes les analyses**

* Utilisation de fastqc sur Patric:

![](https://github.com/DrAnneJ/Articles_upload/blob/master/patric_QC_TRIM.png)

`fastqc` [FastQC](https://www.patricbrc.org/app/FastqUtil)

sélectionner les 2 fichiers fastq R1 et R2 correspondant à votre souche

Vous allez faire un **pipeline**
1. Évaluez leur qualité (fichiers "bruts")
2. Les nettoyer (Trim)
3. Évaluez à nouveau leur qualité (fichiers "trimmed")

**Vous allez comparer les fichiers R1 et R2 AVANT trimming.**

**Regarder les fichiers .html générés par FastQC**

Examinez les différents graphiques et métriques qui sont générés. Dans quelle mesure sont-ils semblables ?
Notez que le nombre de reads rapportés dans les deux fichiers est toujours identique. 
C'est parce que si un read R1 ou R2 ne réussit pas à passer le "filtre de chasteté" Illumina, son partenaire est automatiquement exclu lui aussi.

En attendant les résultats regarder ceci:
[https://docs.patricbrc.org/tutorial/fastq-utilities/fastq-utilities.html](https://docs.patricbrc.org/tutorial/fastq-utilities/fastq-utilities.html)

### a. Basic stats

* Question 1: Connaissant la taille du génome de K. pneumoniae. Calculez la couverture en fonction de cette formule : C = LN / G

C : Couverture
G : est la longueur du génome en pb
L : est la longueur des reads en bp (par ex. 2x100 paired-end = 200) (utilisez FastQC)
N : est le nombre de reads (utilisez FastQC)

**Reportez ce calcul dans votre cahier de manip électronique**

* Question 2: Que pensez-vous du GC% ?

### b. Per Base Sequence Quality
Shows the ranges of quality values across the length of all sequences in the Fastq file. X-axis is position within a sequence/read, y-axis is the Phred scale quality score. It is common to see lower quality values towards the ends of reads. The background of the graph divides the y axis into very good quality calls (green), calls of reasonable quality (orange), and calls of poor quality (red). Looking at this plot will give you a good idea of how much trimming you will need

* vos reads sont ils de bonne qualité sur toute la longueur ?

### c. Per Sequence Quality Score
This check calculates the average quality for each read (over all bases), and then reports the frequency distribution for the mean qualities in your sample. The x-axis is the range of possible Phred scale quality scores (1-40), and the y-axis is the number of sequences with that mean quality score. The per sequence quality score report allows you to see if a subset of your sequences have universally low quality values. It is often the case that a subset of sequences will have universally poor quality, often because they are poorly imaged (on the edge of the field of view etc).

### d. Per Base Sequence Content
A plot of the percentage of each of the 4 bases (A,C,G,T) found at every position across all of the reads in your sample. The x-axis is position within a read; the y-axis is the percentage of reads with a particular base at that position; the colors indicate each different base.
The purpose of this test is to check the randomness of your library (FastQC expects that the percentage of each base should be roughly equal across all positions). In a random library you would expect that there would be little to no difference between the different bases of a sequence run, so the lines in this plot should run parallel with each other.If you have non-random data, this is one of those tests that will fail, even though your data are fine. 

### e. Per Base GC Content
Per Base GC Content plots out the GC content of each base position in a file.
In a random library you would expect that there would be little to no difference between the different bases of a sequence run, so the line in this plot should run horizontally across the graph. The overall GC content should reflect the GC content of the underlying genome.

### f. Per Sequence GC Content
This module measures the GC content across the whole length of each sequence in a file and compares it to a modelled normal distribution of GC content.
In a normal random library you would expect to see a roughly normal distribution of GC content where the central peak corresponds to the overall GC content of the underlying genome. 

### g. Duplicate Sequences
In a diverse library most sequences will occur only once in the final set. A low level of duplication may indicate a very high level of coverage of the target sequence, but a high level of duplication is more likely to indicate some kind of enrichment bias (eg PCR over amplification).
To cut down on the amount of information in the final plot any sequences with more than 10 duplicates are placed into the 10 duplicates category - so it's not unusual to see a small rise in this final category. If you see a big rise in this final category then it means you have a large number of sequences with very high levels of duplication.

### h. Overrepresented Sequences
A normal high-throughput library will contain a diverse set of sequences, with no individual sequence making up a tiny fraction of the whole. Finding that a single sequence is very overrepresented in the set either means that it is highly biologically significant, or indicates that the library is contaminated, or not as diverse as you expected.

## 3. Analyser la qualité des reads "trimmed"

**Reporter les valeurs importantes pour la qualité de vos reads AVANT et APRES trimming dans votre cahier de manip.**


Remarque : **Généralement, lorsque vous soumettez des données brutes Illumina à NCBI ou EBI, vous soumettez des données non filtrées, alors ne supprimez pas vos fichiers fastq originaux !**
