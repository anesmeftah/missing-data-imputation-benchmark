# Données manquantes et qualité prédictive d'un réseau de neurones

Comparaison de 5 méthodes de traitement des données manquantes (suppression, moyenne, médiane,
KNN, MICE) selon 3 mécanismes (MCAR, MAR, MNAR) et 5 taux (10 à 70 %), avec un réseau de
neurones Keras sur California Housing. Bonus : optimisation Optuna sur le scénario MNAR 70 %.

## Fichiers

- `projet_donnees_manquantes.ipynb` : le notebook
- `resultats.csv` : les 75 résultats (MAE, MSE, RMSE, R² par scénario)
- `figures/` : les graphiques

## Exécution

```bash
conda activate ml
pip install mdatagen tensorflow scikit-learn pandas numpy matplotlib optuna "setuptools<81"
jupyter lab projet_donnees_manquantes.ipynb
```

Durée : environ 15 à 20 minutes sur CPU.

## Remarques

- `setuptools<81` est requis par `mdatagen` 0.2.0.
- Échantillon de 5 000 lignes pour limiter le temps de calcul.
- Résultats reproductibles (`SEED = 42`).
- Testé avec Python 3.14, TensorFlow 2.22, scikit-learn 1.9, Optuna 5.1 et mdatagen 0.2.0.
