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

#### Mapping avec snippy

-> les unmapped reads à regarder avec kraken/mash screen

#### utiliser tablet pour visualier un mapping

ouvrir tablet
"open assembly"
primary assembly= fichier snps.bam généré par snippy
reference= MGH78578 (ref.fa)

rechercher des endroits non couverts -> probleme on n'a pas d'annotation dan sla seq de ref donc on ne sait pas ce que c'est !