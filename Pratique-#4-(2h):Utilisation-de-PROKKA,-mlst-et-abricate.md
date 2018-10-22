## 1. Annoter avec PROKKA

**Annoter votre assemblage en modifiant comme il faut la commande suivante:**

`prokka nom_de_votre_assemblage.fa --locustag abbreviation_du_nom_de_votre_souche --prefix nom_de_votre_souche --outdir nom_de_votre_souche_prokka`

Exemples:

`prokka BJ-CH1_megahit_contigs.fa --locustag BJ-CH1 --prefix BJ-CH1 --outdir PROKKA_BJ-CH1_megahit`

`prokka KpS13_megahit_contigs.fa --locustag KpS13 --prefix KpS13 --outdir PROKKA_KpS13_megahit`

`prokka SA17_megahit_contigs.fa --locustag SA17 --prefix SA17 --outdir PROKKA_SA17_megahit`

## 2. Visualiser un génome annoté avec ARTEMIS

`bash '/home/anne/artemis/art'`

File > Open file manager

uploader le fichier .gff généré par PROKKA

## 3. Déterminer le mlst sur les assemblages

`mlst --scheme kpneumoniae nom_de_votre_assemblage.fa`

## 4. Identifier les gènes de résistance sur les assemblages

Updating the database

The mlst software comes bundled with the traditional MLST databases; namely those schemes with less than 10 genes. I strive to make regular releases with updated databases, but if this is not frequent enough you can update the databases yourself using some tools included in the scripts folder as follows:

# Figure out where mlst is installed
% which mlst
/home/user/sw/mlst

# Go into the scripts folder (you need to have write access!)
% cd /home/user/sw/mlst/scripts

# Run the downloader script (you need 'wget' installed)
% ./mlst-download_pub_mlst | bash

# Check it downloaded everything ok
% find pubmlst | less

# Save the old database folder
% mv ../db/pubmlst ../db/pubmlst.old

# Put the new folder there
% mv ./pubmlst ../db/

# Regenerate the BLAST database
% ./mlst-make_blast_db

# Check schemes are installed
% ../bin/mlst --list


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

