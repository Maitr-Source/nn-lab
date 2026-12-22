# nn-lab

Projet de classification d'images de composants electroniques a l'aide de reseaux de neurones (PyTorch).

Le dataset provient de Kaggle : [Electronic components and devices](https://www.kaggle.com/datasets/aryaminus/electronic-components) (environ 11 000 images reparties en 36 classes).

## Structure

```
nn-lab/
├── README.md
├── notebooks/
│   └── composants_electroniques.ipynb   # Notebook principal
├── data/                                # Dataset (non versionne)
└── models/                              # Modeles sauvegardes (non versionne)
```

## Prérequis

- Python 3.10+
- PyTorch et torchvision
- Kaggle API (token `kaggle.json` place dans `~/.kaggle/` ou variable `KAGGLE_USERNAME` / `KAGGLE_KEY`)

Installation des dépendances :

```bash
pip install torch torchvision kaggle matplotlib scikit-learn
```

## Utilisation

1. Récupérer le token Kaggle API depuis votre compte Kaggle.
2. Ouvrir le notebook :

```bash
jupyter notebook notebooks/composants_electroniques.ipynb
```

3. Exécuter les cellules de préparation des données, puis les différentes approches de modèles.

## Approches comparées

Le notebook compare plusieurs architectures sur la meme tâche :

- Baseline : perceptron multi-couches (MLP)
- CNN simple
- CNN ameliore (batch norm, dropout, augmentation de donnees)
- Transfer learning (ResNet18)

Chaque approche est evaluee avec les memes metriques afin de permettre une comparaison directe.
