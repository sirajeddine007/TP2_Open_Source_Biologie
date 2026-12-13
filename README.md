# TP2 - Outils open source en biologie

Master 1 Biochimie appliquée - Logiciels libres et open source.
Ce dépôt regroupe le notebook et les fichiers du TP2. Les données sont fictives.

## Contenu

- `Analyse_TP2.ipynb` : séquences FASTA, arbre phylogénétique, modèle d'expression d'un gène, A -> B -> C, CTCF, Lotka-Volterra, cartographie
- `genes.fasta` : deux séquences d'exemple
- `arbre.nwk` : arbre au format Newick
- `modele_ABC.xml` : modèle A -> B -> C au format SBML
- `observations.csv` et `station.csv` : données fictives pour QGIS
- `figures/` : graphiques et carte générés par le notebook

## Relancer le notebook

1. Installer Python 3 et VS Code avec l'extension Jupyter
2. Ouvrir le dossier du dépôt dans VS Code
3. Ouvrir `Analyse_TP2.ipynb` et choisir le noyau Python
4. Exécuter toutes les cellules dans l'ordre

La première cellule installe `biopython numpy scipy matplotlib pandas`.

## Licence

Code : licence MIT (voir `LICENSE`).
