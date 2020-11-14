## 1. Assembler avec Spades

Vous pouvez lancer un assemblage avec les reads R1 et R2 bruts
puis lancer un autre assemblage avec les reads R1 et R2 trimmés

![](https://github.com/DrAnneJ/Articles_upload/blob/master/Patric_assembly.png)

votre assemblage se nomme xxxx_contigs.fasta

## 2. Evaluer la qualité des assemblages
### a. Quast sur l'assemblage spades

Aller voir xxxx_assembly_report.html

QUAST: QUality ASsessment Tool for Genome Assemblies

**quast permet de comparer des assemblages différents pour choisir le meilleur**


### b. Comparer les résultats des assemblages avec et sans trimming

**Regarder le nombre de contigs et la longueur totale**
**Quels sont les meilleurs assemblages ?**


## 3. Mapping et analyse de SNPs

### a. L'identification des SNPs ("SNPs Calling")


**Les différents types de variants sont:**

Type | Name | Example
-----|------|-------------
snp  | Single Nucleotide Polymorphism |  A => T
mnp  | Multiple Nuclotide Polymorphism | GC => AT
ins  | Insertion | ATT => AGTT
del  | Deletion | ACGG => ACG
complex | Combination of snp/mnp | ATTC => GTTA


* on peut aussi chercher les snps sur des contigs, dans ce cas on ne peut pas évaluer leur qualité -> à votre avis pourquoi ?


--------------

## 4. Utiliser TABLET pour visualiser un mapping

Exercice: trouvez un SNP de qualité et reporter sa position et le gène dans lequel il se trouve

* Identify errors: Note that sequencing errors in Illumina data are quite common. We rely on depth of sequencing to average out these errors. This is why people often mention that a minimum median coverage of 20-30x across the genome is required for accurate SNP-calling with Illumina data.

Exercice: trouvez un faux SNP (erreur de séquençage) et reporter sa position et le gène dans lequel il se trouve

**Recap: SNP/Indel identification**

1. Genuine SNPs/Indels should be present on both read 1 and read 2 (see pairs)

2. Genuine SNPs/Indels should be present on both strands (arrows in two different directions)

3. Genuine SNPs/Indels should be supported by a good (i.e. 20-30x)

depth of coverage (at least 90% concordant)

5. Very important mutations (i.e. ones relied upon in a paper) should be
confirmed via PCR/Sanger sequencing.