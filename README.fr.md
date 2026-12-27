<p align="right"><a href="README.md"><kbd>&nbsp;🇬🇧&nbsp;English</kbd></a></p>

# textfileanalyzer

Outil bureautique Tkinter pour analyser un fichier texte : rechercher un mot, trier les lignes, les filtrer par mots-clés et comparer deux fichiers.

## Fonctionnalités

- Ouverture d'un fichier `.txt` avec le bouton **Open File** ou par glisser-déposer
- Recherche d'un mot et affichage des lignes correspondantes
- Tri alphabétique des lignes
- Filtrage des lignes contenant au moins un mot-clé parmi ceux saisis (séparés par des virgules)
- Comparaison de deux fichiers avec affichage des différences au format unified diff

## Prérequis

- Python 3 avec Tkinter
- `tkinterdnd2` pour le glisser-déposer

## Installation

```bash
pip install tkinterdnd2
```

## Utilisation

```bash
python fileanalyzer.py
```

Dépose un fichier `.txt` sur la zone de texte (ou clique sur **Open File**), puis utilise **Search Word**, **Sort Lines**, **Filter Lines** ou **Compare Files**. Chaque action remplace le contenu affiché dans la zone de texte.
