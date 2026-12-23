# Système de Détection d'Intrusion (IDS) Multi-classes — CIC-IDS2017

Projet de Master 1 ASR (Université Abderrahmane Mira de Béjaïa) portant sur la conception, l'évaluation orientée sécurité et l'analyse critique d'un NIDS multi-classes par apprentissage automatique sur le jeu de données CIC-IDS2017.

**Auteurs :** AINI Mohamed Samy, BOUCHAKAL Amazigh  
**Encadrement :** Dr. CHERIFI Feriel

## Structure du dépôt

- `notebooks/` : les 6 notebooks séquentiels du pipeline (`01_exploration` à `06_analyse_critique`)
- `figures/` : graphiques générés (répartition des classes, importance des variables, matrice de confusion)
- `rapport et diapo/` : rapport final (PDF) et support de soutenance

## Prérequis

Environnement Python (Anaconda) avec :
`pandas`, `numpy`, `scikit-learn`, `imbalanced-learn`, `xgboost`, `matplotlib`, `seaborn`, `joblib`.

## Exécution

1. Télécharger les fichiers CSV bruts de CIC-IDS2017 et les placer dans un dossier `data/` à la racine du projet (non inclus dans le dépôt pour des raisons de taille).
2. Exécuter les notebooks dans l'ordre numérique de `01_exploration.ipynb` à `06_analyse_critique.ipynb`.