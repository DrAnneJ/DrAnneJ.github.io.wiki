#### Annoter

`prokka --centre X --compliant --force --fast --locustag BJ-CH1 --prefix BJ-CH1 --outdir BJ-CH1/prokka --cpus $(CPUS) $^`


#### visualiser un génome annoté avec ARTEMIS
artemis/art

#### 7. Déterminer le mlst sur les assemblages

`mlst --scheme kpneumoniae $^ > $@`


`$(SNIPPY) --cpus $(CPUS) --force --outdir KpS13/KpS13 --ref /home/anne/Bureau/FASTQ_ref_Kp/MAGE_plasm_MGH78578.gbk --R1 KpS13/R1.fq.gz --R2 KpS13/R2.fq.gz`

#### Resistance
À lire sur Kp
Challenges and opportunities for whole-genome sequencing–based surveillance of antibiotic resistance
