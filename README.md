# nn-lab

Projet de classification d'images de composants electroniques a l'aide de reseaux de neurones (PyTorch).

Le dataset provient de Kaggle : [Electronic components and devices](https://www.kaggle.com/datasets/aryaminus/electronic-components) (environ 11 000 images reparties en 36 classes).

## Structure

```
nn-lab/
├── README.md
├── Pipfile.lock                             # Dependances pipenv (verrouillees)
├── notebooks/
│   └── composants_electroniques.ipynb   # Notebook principal
├── data/                                # Dataset (non versionne)
└── models/                              # Modeles sauvegardes (non versionne)
```

## Prérequis

- Python (version declaree dans le `Pipfile.lock`)
- pipenv (gestion des dependances)
- Kaggle API (token `kaggle.json` place dans `~/.kaggle/` ou variable `KAGGLE_USERNAME` / `KAGGLE_KEY`)

Installation des dépendances :

```bash
pipenv install
```

Les dependances sont verrouillees dans le `Pipfile.lock`.

## Utilisation

1. Récupérer le token Kaggle API depuis votre compte Kaggle.
2. Installer les dependances puis ouvrir le notebook :

```bash
pipenv install
pipenv run jupyter notebook notebooks/composants_electroniques.ipynb
```

3. Exécuter les cellules de préparation des données, puis les différentes approches de modèles.

## Approches comparées

Le notebook compare plusieurs architectures sur la meme tâche :

- Baseline : perceptron multi-couches (MLP)
- CNN simple
- CNN ameliore (batch norm, dropout, augmentation de donnees)
- Transfer learning (ResNet18)

Chaque approche est evaluee avec les memes metriques afin de permettre une comparaison directe.
