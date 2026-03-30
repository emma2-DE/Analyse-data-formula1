# Analyse F1 - Las Vegas 2025 (FastF1)

Projet d'analyse de donnees Formula 1 avec FastF1 pour la session 2025 du Las Vegas Grand Prix.

## Objectif

Construire une analyse reproductible, orientee data science, pour etudier:
- le rythme des equipes et des pilotes
- la regularite en course
- les strategies pneus et stints
- l'evolution des positions
- le contexte de course (track status)

## Notebook principal

- Analyse experte: Analyse_FastF1_LasVegas_2025.ipynb
- Notebook initial: Analyse_data.ipynb

## Prerequis

- Python 3.10 ou plus recent (recommande: 3.11)
- Connexion internet au premier chargement FastF1 (si cache vide)

## Installation

Depuis le dossier Analyse_Data_F1:

```bash
pip install -r requirements.txt
```

## Lancer le notebook

```bash
jupyter lab
```

Ensuite ouvrir:
- Analyse_FastF1_LasVegas_2025.ipynb

## Structure utile

- requirements.txt: dependances Python
- Analyse_FastF1_LasVegas_2025.ipynb: workflow complet d'analyse
- Analyse_data.ipynb: version precedente

## Notes techniques

- Le notebook active le cache FastF1 via le dossier ../cache
- Si vous executez depuis un autre repertoire, ajuster le chemin du cache

## Publication GitHub

Pour publier proprement:
1. ajouter un commit avec README.md, requirements.txt et notebook
2. verifier que le dossier cache/ n'est pas versionne
3. ajouter eventuellement des captures graphiques dans un dossier images/

## Auteur

Imane
