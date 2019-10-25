# Ouvrez le terminal

## Vérifiez quel shell vous utilisez
`echo $SHELL`

## Tapez votre première commande "pwd" puis faite "enter"
`pwd`

Maintenant essayez `Pwd`
## Tapez votre deuxième commande "man"
`man pwd`

dans ce cas "man" est la commande et "pwd" l'argument !

Essayez
`man man`

dans ce cas "man" est la commande et "man" l'argument !

## La meilleure façon d'avoir de l'aide

cela dépend des commandes, en général c'est l'option -h ou --help

`man -h`

`pwd --help` (pour voir essayez `pwd -h`)

## Savoir où se trouve le programme de la commande
`which pwd`

`which man`

`which ls`

## Les chemins absolus ou relatifs
le chemin absolu c'est depuis la racine (/) et le chemin relatif depuis l'endroit où l'on se trouve quand on fait `pwd`

## Se déplacer avec la commande cd ("change directory")

`cd /chemin/vers/répertoire`

le plus simple est de glisser-déposer votre folder (=directory=dossier=répertoire) dans le terminal

Avec `pwd` vous pouvez vérifier votre nouvelle localisation dans la racine 
## La commande ls pour connaitre le contenu d'un répertoire

`ls`

en général on utilise ls avec des options

`man ls`

`ls --help`

`cd /chemin/vers/répertoire`

`ls -1aSh`