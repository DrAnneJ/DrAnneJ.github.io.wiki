## 1. Rappel pour l'utilisation du terminal
* **Jamais d'espace ni de signes spéciaux (accents, ponctuations) dans les noms de dossiers ou de fichiers !!!!!**

* **date en format ISO uniquement (2018-11-19)**

* pour copier/coller dans le terminal: ctrl+shift+c/v

* glisser déposer les dossiers ou les fichiers directement dans le terminal pour que leurs "chemins" s'affichent

* pour arrêter un processus en cours dans le terminal: ctrl+c

* **n'oubliez pas de copier toutes vos commandes dans votre cahier de manip électronique**

## 2. Analyser la qualité des reads bruts
**Première étape préalable à toutes les analyses**

* On ne dézippe jamais les fichiers bruts .fastq.gz si on veut en voir le contenu on tape dans le terminal:

`zless path/to/fichier.fq.gz`


* Utilisation de fastqc: ouvrir le terminal et taper 

`fastqc` 

puis faire "enter"

file > open 

sélectionner les 2 fichiers fastq R1 et R2 du dossier `fastq_sub` correspondant à votre souche

Rq: pour voir tous les fichiers (.fastq et .fq) changez le filtre en fastq files.

**Vous aller comparer les fichiers R1 et R2.**

Examinez les différents graphiques et métriques qui sont générés. Dans quelle mesure sont-ils semblables ?
Notez que le nombre de reads rapportés dans les deux fichiers est toujours identique. 
C'est parce que si un read R1 ou R2 ne réussit pas à passer le "filtre de chasteté" Illumina, son partenaire est automatiquement exclu lui aussi.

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


**Reporter les valeurs importantes pour la qualité de vos reads dans votre cahier de manip.**


## 3. Quelles espèces ont été séquencées ?
**Deuxième étape préalable à toutes les analyses**

Il est très fréquent soit de n'avoir pas séquencé ce que l'on pensait, soit d'avoir un mélange de souches !!

Il faut donc faire **systématiquement** ce test de vérification des reads.

Nous allons vérifier les reads avec Kraken.

**Pour se mettre dans le dossier de travail qui est sur le bureau:**

* ouvrir le terminal et taper 'cd' puis glisser-deposer le dossier et faire "enter"

**copier/coller dans le terminal les commandes: ctrl+shift+c/v** 

(n'oubliez pas de les copier aussi dans votre cahier de manip électronique)

`cd '/home/anne/Desktop/fastq_sub'`

**Copiez seulement la ligne correspondant à votre souche /!\\** puis "enter"

`kraken2 --db /home/anne/minikraken2_v2_8GB_201904_UPDATE --quick --memory-mapping --report kraken-report_BJ-CH1.tsv fastq_sub/BJ-CH1_ERR562356_sub_1.fastq.gz`

`kraken2 --db /home/anne/minikraken2_v2_8GB_201904_UPDATE --quick --memory-mapping --report kraken-report_KpS13.tsv KpS13_ERR560502_sub_1.fastq.gz`

`kraken2 --db /home/anne/minikraken2_v2_8GB_201904_UPDATE --quick --memory-mapping --report kraken-report_SA17.tsv SA17_ERR560507_sub_1.fastq.gz`

pour comprendre la ligne de commande de kraken2 tapez juste "kraken2" (= kraken2 -h) dans le terminal
Rq: to obtain optimum speeds, Kraken's database should be loaded into RAM first (--memory-mapping)

La sortie --report est délimitée par des tabulations, avec une ligne par taxon (le choix de l'extension .tsv au lieu de .txt permet au fichier d'être ouvert par défaut par libroffice calc). Les items, de gauche à droite, sont les suivants :

* Percentage of reads covered by the clade rooted at this taxon
* Number of reads covered by the clade rooted at this taxon
* Number of reads assigned directly to this taxon
* A rank code, indicating (U)nclassified, (D)omain, (K)ingdom, (P)hylum, (C)lass, (O)rder, (F)amily, (G)enus, or (S)pecies. All other ranks are simply “-“.
* NCBI Taxonomy ID
* The indented scientific name

**analyser le résultat de Kraken** -> Notez dans votre rapport le % de reads classés en Klebsiella ?

## 4. Nettoyer les reads avec Trimmomatic

**Trimmomatic est un des logiciels de nettoyage les plus utilisés.**

Allez dans le folder où se trouvent les reads à nettoyer:

`cd '/home/anne/Desktop/fastq_sub'`

**Copiez seulement la ligne correspondant à votre souche /!\\** puis "enter"

`trimmomatic PE -phred33 BJ-CH1_ERR562356_sub_1.fastq.gz BJ-CH1_ERR562356_sub_2.fastq.gz BJ-CH1_trim_R1.fq.gz /dev/null BJ-CH1_trim_R2.fq.gz /dev/null ILLUMINACLIP:trimmomatic.fa:1:30:11 LEADING:10 TRAILING:10 MINLEN:30`

`trimmomatic PE -phred33 KpS13_ERR560502_sub_1.fastq.gz KpS13_ERR560502_sub_2.fastq.gz KpS13_trim_R1.fq.gz /dev/null KpS13_trim_R2.fq.gz /dev/null ILLUMINACLIP:trimmomatic.fa:1:30:11 LEADING:10 TRAILING:10 MINLEN:30`

`trimmomatic PE -phred33 SA17_ERR560507_sub_1.fastq.gz SA17_ERR560507_sub_2.fastq.gz SA17_trim_R1.fq.gz /dev/null SA17_trim_R2.fq.gz /dev/null ILLUMINACLIP:trimmomatic.fa:1:30:11 LEADING:10 TRAILING:10 MINLEN:30`


**This will perform the following:**

* Remove adapters (ILLUMINACLIP:fichier)
* Remove leading low quality or N bases (below quality 10) (LEADING:10)
* Remove trailing low quality or N bases (below quality 10) (TRAILING:10)
* Drop reads below the 30 bases long (MINLEN:30)

**Explanation:**

* phred33 : Version of Illumina quality encoding (vs. phred64)
* ILLUMINACLIP:adapters.fasta:2:30:10 - Cut illumina-specific adapter sequences from the read.
  - Adapter sequences are given in the file trimmomatic.fa
  - 2 is the maximum number of mismatches to allow when searching for the adapters in the sequences (w/out affecting the match score).
  - 30 is the palindrome clip threshold, which specifies the minimum match score for paired end adapters.
  - 10 is the minimum match score for adapters in single end reads.
* TRAILING:20 : Removes bases starting at the end of the sequence if they fall below a certain quality threshold (in this case, we set the threshold at 20).
* MINLEN:30 : After removing low quality bases, discard all reads that fall below a certain length (in this case 30 bp).
* AVGQUAL:30 : Remove reads falling below an average quality threshold (in this case 30)
* /dev/null récupère les orphan reads de la poubelle

## 5. Vérifiez avec fastqc les statistiques et le graph de qualité pour R1 et R2 avant et après trimming

Ouvrez fastqc en tapant "fastqc" puis "enter" dans votre terminal

Sélectionnez les fichiers fastq de départ et ceux après trimming

Rq: pour voir tous les fichiers (.fastq et .fq) changez le filtre en fastq files.

Reportez vos résultats dans votre compte-rendu.
Nombre de reads restants, longueur, qualité...

En général:

Vous pouvez voir que le nettoyage été plus dur sur les reads R2 que sur celles de R1 - car **les reads R2 sont généralement de moins bonne qualité**. Par conséquent, le fichier filtré R2 est souvent de plus petite taille que le fichier filtré R1. Par contre, le nombre de lectures dans les fichiers filtrés R1 et R2 doit rester identique. Ceci est requis pour tous les outils que nous utiliserons pour analyser les fichiers "paired-ends".

Remarque : **Généralement, lorsque vous soumettez des données brutes Illumina à NCBI ou EBI, vous soumettez des données non filtrées, alors ne supprimez pas vos fichiers fastq originaux !**
