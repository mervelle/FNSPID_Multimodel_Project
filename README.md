# FNSPID — Multimodal Stock Return Forecasting

Projet académique de deep learning appliqué à la prévision des rendements boursiers dans le secteur des semi-conducteurs.

**Problématique :** les actualités financières permettent-elles d'améliorer la prévision des rendements par rapport aux seules données de marché ?

## Démonstration vidéo

[![Voir la présentation vidéo du projet FNSPID — 56 secondes](docs/media/FNSPID_Projet_preview.jpg)](docs/media/FNSPID_Projet_56s.mp4)

**[Regarder la vidéo (56 s, MP4)](docs/media/FNSPID_Projet_56s.mp4)** · [Télécharger](https://raw.githubusercontent.com/mervelle/FNSPID_Multimodel_Project/main/docs/media/FNSPID_Projet_56s.mp4)

La vidéo présente la problématique, les données, les représentations DWT/Hurst et FinBERT, le CNN–LSTM multibranche ainsi que les résultats de l’étude d’ablation.

## Approche

- **Données :** prix historiques Yahoo Finance et titres d'actualité FNSPID ; INTC, AMD, MU et QCOM (NVDA en analyse exploratoire).
- **Marché :** indicateurs techniques, transformée en ondelettes discrète (DWT) et exposant de Hurst.
- **Texte :** embeddings FinBERT et scores de sentiment agrégés par séance.
- **Modélisation :** références naïves, Ridge, Random Forest et réseaux multibranches CNN–LSTM, avec fusion des modalités et étude d'ablation.
- **Cible :** rendement de la prochaine séance à partir des 20 dernières séances.

## Organisation du dépôt

| Dossier / fichier | Contenu |
| --- | --- |
| [notebooks/](notebooks/) | Analyse, préparation, entraînement et expérimentations |
| [docs/](docs/) | Documentation, cahier des charges et rapports |
| [models/](models/) | Modèles classiques sauvegardés |
| [requirements.txt](requirements.txt) | Dépendances Python |

## Reproduction

```bash
git clone https://github.com/mervelle/FNSPID_Multimodel_Project.git
cd FNSPID_Multimodel_Project
python -m pip install -r requirements.txt
jupyter notebook
```

Commencer par les notebooks 01–03 en local, utiliser Colab pour FinBERT (04), puis construire les séquences (05) et entraîner les modèles (06–10E, GPU Kaggle pour les réseaux). Les données et les checkpoints deep learning ne sont pas inclus dans ce dépôt.

[**Guide de reproduction et index des expériences**](docs/README.md) · [**Rapport d'ablation**](docs/raports/Rapport_Ablation_Study_10E.pdf)

## État des résultats

La sélection de 10E retient une variante LSTM multimodale sur 2021. En 2022, elle ne dépasse pas la référence Zero Return en RMSE. Le test final 2023 n'est pas évalué dans les notebooks présents.

Projet réalisé à l'ENSA Béni Mellal — contribution CNN–LSTM multibranche.
