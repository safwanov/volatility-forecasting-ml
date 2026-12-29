# Prévision de la volatilité financière par Machine Learning

[![Licence : MIT](https://img.shields.io/badge/Licence-MIT-yellow.svg)](LICENSE)
![Python](https://img.shields.io/badge/Python-language-blue.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-notebook-orange.svg)

**Projet de fin d'études** · Licence Mathématiques et Informatique · Faculté des Sciences et Techniques d'Al Hoceima, Université Abdelmalek Essaâdi · 2025-2026

> *Forecasting the volatility of two assets (TSLA and SPY) with several machine learning models, then using those forecasts to allocate a portfolio between them.*

Le projet prévoit la volatilité de deux actifs, TSLA et SPY, avec plusieurs modèles de Machine Learning, puis se sert de ces prévisions pour répartir un portefeuille entre les deux actifs.

## Ce que ce projet montre

- **Une démarche complète**, de la donnée brute à la décision : collecte des prix, construction des variables, comparaison des modèles, puis allocation du portefeuille.
- **Une comparaison honnête** : régression linéaire, Ridge, Random Forest et modèle d'ensemble, évalués sur la même base.
- **Des variables construites à la main** : rendements, volatilité historique, RSI et MACD.
- **Une évaluation financière, pas seulement statistique** : ratios de Sharpe, Sortino et Calmar, pour juger la stratégie et pas uniquement l'erreur du modèle.

## Suite du projet

Ce travail a ensuite été repris dans une version orientée ingénierie de données, où le même cas d'usage tourne sous forme de pipeline complet : [market-volatility-lakehouse](https://github.com/safwanov/market-volatility-lakehouse). Sa fiche détaillée est aussi sur mon portfolio : [safwanelhabnouni.com](https://safwanelhabnouni.com/project.html?id=lakehouse-volatilite).

## Méthode

- **Données** : historiques de prix téléchargés avec `yfinance`
- **Variables** : rendements, volatilité historique, indicateurs RSI et MACD
- **Modèles comparés** : régression linéaire, Ridge, Random Forest, modèle d'ensemble (Voting Regressor)
- **Évaluation** : erreur quadratique moyenne (MSE)
- **Allocation** : pondération inverse de la volatilité, plus un actif est volatil, moins il pèse dans le portefeuille
- **Performance de la stratégie** : ratios de Sharpe, Sortino et Calmar

## Résultats

Comparaison des modèles :

![Comparaison des modèles](figures/graphique1_comparaison.png)

Évolution du capital avec le modèle Random Forest :

![Évolution du capital](figures/graphique5_capital_rf.png)

Les trois autres graphiques, la régression linéaire, le Ridge et le Random Forest, sont dans le dossier `figures`.

## Contenu du dépôt

| Fichier | Contenu |
|---|---|
| `projet_pfe_V2.ipynb` | Le projet complet : collecte, variables, modèles, évaluation et allocation |
| `figures/` | Les cinq graphiques produits par le notebook |

## Comment l'ouvrir

Le projet tient dans un seul notebook. Il faut Python avec `pandas`, `numpy`, `scikit-learn`, `matplotlib` et `yfinance` :

```bash
pip install pandas numpy scikit-learn matplotlib yfinance jupyter
jupyter notebook projet_pfe_V2.ipynb
```

Le notebook télécharge lui-même les données de marché, il n'y a donc rien à préparer avant.

## Technologies

Python · pandas · NumPy · scikit-learn · matplotlib · yfinance · Jupyter

## Auteur

**Safwan El Habnouni** (safwanov)

- Portfolio : [safwanelhabnouni.com](https://safwanelhabnouni.com)
- LinkedIn : [safwan-el-habnouni](https://www.linkedin.com/in/safwan-el-habnouni-1a015243a/)
- GitHub : [safwanov](https://github.com/safwanov)

## Licence

MIT, voir le fichier [LICENSE](LICENSE).
