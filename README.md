# 🎮 Steam — Big Data Analysis avec PySpark & Databricks

Analyse de l'écosystème Steam pour **Ubisoft** afin de mieux comprendre les tendances du marché et les facteurs de popularité des jeux vidéo.

## 🔗 Notebook

👉 **[Voir le notebook complet](./Steam_Databricks_V2.ipynb)** https://dbc-0ab4f476-1b3d.cloud.databricks.com/editor/notebooks/1115823009784286?o=7474647282546137


> ⚠️ Le notebook a été développé sur **Databricks** avec PySpark.  
> Pour le relancer : importer le fichier `.ipynb` dans Databricks et connecter au dataset S3 :  
> `s3://full-stack-bigdata-datasets/Big_Data/Project_Steam/steam_game_output.json`

## 🎯 Objectifs

Analyser 55 591 jeux Steam à travers 3 niveaux :
- **Macro** : tendances du marché, prix, langues, restrictions d'âge, remises
- **Genres** : genres dominants, ratio reviews, genres lucratifs, publishers
- **Plateformes** : disponibilité Windows/Mac/Linux, genres par plateforme

## 📊 Résultats clés

| Dimension | Résultat |
|---|---|
| Dataset | 55 591 jeux analysés |
| Prix médian | 4.99€ — 75% des jeux < 9.99€ |
| Jeux gratuits | 14% (7 710 jeux) |
| Jeu le plus populaire | Dota 2 — 350M owners (Valve) |
| Genre le plus lucratif | Action — 58.46 Md$ revenue total |
| Facteur popularité n°1 | Localisation (34.2% feature importance) |
| Multi-plateforme | x3 owners en moyenne vs 1 plateforme |

## 💡 Recommandations Ubisoft

| Dimension | Recommandation |
|---|---|
| Prix | Cibler **15-30€** — premium accessible au-dessus de la médiane (4.99€) |
| Langues | Minimum **8-12 langues** dès le lancement — impact x15 sur les owners |
| Genre | **Action-RPG** — fort CA, audience large, cohérent avec l'ADN Ubisoft |
| Plateforme | **Windows prioritaire + Mac Day 1** — multi-plateforme = x3 owners |
| Qualité | Viser **>79% reviews positives** — 2ème facteur prédictif de popularité |
| Remises | **Steam Sales agressives (>50%)** après 6-12 mois de vie du jeu |

## 🤖 Modélisation

- **KMeans (5 clusters)** : segmentation des jeux en 5 profils
- **Random Forest** : R²=0.27 — feature importance : nb_languages (34.2%) > positive_ratio (29.8%) > price_euros (23.2%)

## 🛠️ Stack technique

- **PySpark** — traitement Big Data distribué
- **Databricks** — environnement d'exécution + visualisations natives :https://dbc-0ab4f476-1b3d.cloud.databricks.com/editor/notebooks/1115823009784286?o=7474647282546137

- **Dataset** : `s3://full-stack-bigdata-datasets/Big_Data/Project_Steam/steam_game_output.json`

