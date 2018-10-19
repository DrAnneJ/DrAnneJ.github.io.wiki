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

Databases

ABRicate comes with some pre-downloaded databases:

    Resfinder
    ARG-ANNOT
    CARD
    NCBI Bacterial Antimicrobial Resistance Reference Gene Database
    EcOH
    PlasmidFinder
    VFDB
    Ecoli_VF

You can check what you have installed with the --list command. This lists the available databases in TSV (or CSV with --csv)

Updating the databases

# force download of latest version
% abricate-get_db --db resfinder --force

# re-use existing download and just regenerate the database
% abricate-get_db --db resfinder

