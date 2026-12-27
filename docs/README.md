# Documentation du projet

Ce guide décrit la contribution CNN–LSTM multibranche du projet FNSPID, telle qu'elle est versionnée dans ce dépôt. La roadmap initiale a été affinée au fil des expériences ; les notebooks et rapports de chaque phase font foi pour leurs résultats.

## 1. Flux des données

```mermaid
flowchart TD
    A["FNSPID : titres financiers"] --> C["02 - Nettoyage et alignement"]
    B["Yahoo Finance : OHLCV et prix ajustés"] --> C
    C --> D["03 - Indicateurs, DWT, Hurst"]
    C --> E["04 - FinBERT gelé"]
    D --> F["05 - Fenêtres de 20 séances"]
    E --> F
    F --> G["06 - Références classiques"]
    F --> H["07, 08, 09 - CNN-LSTM"]
    H --> I["10 - Optimisation et ablations"]
    I --> J["Sélection 2021, confirmation 2022"]
    J -. "À effectuer une fois les choix gelés" .-> K["Test final 2023"]
```

### Données et convention temporelle

- Prix : OHLCV et prix ajustés, contrôlés au moyen de Yahoo Finance. L'historique commence en 2017 pour initialiser les indicateurs.
- Actualités : titres de [FNSPID](https://huggingface.co/datasets/Zihan1004/FNSPID), extraits via la [version Parquet communautaire](https://huggingface.co/datasets/beachside1234/FNSPID). La variante Filtered conserve les mentions explicites de l'entreprise ; Raw utilise l'ensemble des titres associés.
- Univers principal : INTC (pilote), AMD, MU et QCOM ; NVDA est traité comme extension, hors étude d'ablation principale.
- Chaque titre est rattaché à la première séance strictement postérieure à sa date de publication. L'absence de titre est représentée explicitement ; les périodes hors extraction sont exclues des fenêtres comparables.
- La cible de régression est `adj_close(t+1) / adj_close(t) - 1` (convention provisoire dans le notebook 05), exprimée en rendement décimal lors de l'évaluation.
- Les fenêtres de taille 20 sont construites par actif avant le réseau. Les partitions sont définies par la date de la cible, non aléatoirement.
- Les transformations statistiques (dont standardisation et PCA) sont ajustées sur les seules données d'entraînement de chaque phase et de chaque univers.

## 2. Environnement et exécution

Depuis la racine du dépôt, installer les dépendances de `requirements.txt` dans un environnement Python isolé. `requirements-lock.txt` conserve un instantané de dépendances ; consulter aussi les cellules d'installation propres à Colab/Kaggle. Les notebooks de deep learning versionnés utilisent PyTorch.

### A. Exécution locale (01–03, 05–06)

Créer un dossier `data/` à la racine et récupérer les fichiers d'acquisition d'origine auprès de l'équipe. Ils ne sont pas versionnés ici :

```text
data/
├── stock_prices.csv
├── financial_news.csv
└── dataset_config.json
```

Ouvrir les notebooks depuis `notebooks/` dans Jupyter ou VS Code (le notebook 01 emploie des chemins relatifs `../data/`). Exécuter 01 puis 02 et 03. Le notebook 01 utilise également Internet pour l'audit des prix et produit `stock_prices_yahoo.csv` ainsi que `trading_calendar.csv`, utilisés par 02. Conserver les fichiers sources, leur configuration et les manifestes d'origine pour comparer les résultats à l'expérience initiale.

### B. Google Colab (04)

1. Activer un accélérateur GPU et monter Google Drive.
2. Copier les sorties de 02 dans `MyDrive/FNSPID_Multimodel_Project/data/processed/` : `news_articles.parquet`, `aligned_news_links.parquet`, `news_daily.parquet`, `master_daily.parquet`, `dataset_config.json` et `manifest.json`.
3. Exécuter 04 : le modèle `ProsusAI/finbert` est téléchargé et gelé ; les embeddings CLS (768 dimensions) et les probabilités de sentiment sont agrégés quotidiennement.
4. Copier les sorties `finbert_v1/` vers `data/processed/finbert_v1/` en local.
5. Exécuter 05, puis 06. Les fichiers de sortie sont contrôlés par des manifestes et empreintes SHA-256.

### C. Kaggle (07–10E)

Attacher le dataset de travail `fnspid-model-training-v1` (privé à l'origine) ou importer une copie autorisée des sorties de 02–05 en conservant les chemins et les manifestes. L'entrée attendue est structurée ainsi :

```text
fnspid-model-training-v1/
└── processed/
    ├── market_features_v1/
    │   └── market_features.parquet
    ├── finbert_v1/
    │   └── news_daily_finbert.parquet
    └── sequences_v1/
        ├── sequence_config.json
        ├── sequence_manifest.json
        ├── sequence_quality_report.csv
        ├── single_intc/
        ├── multi_main/
        └── autres univers et fichiers générés
```

Cet arbre indique les principaux chemins, sans remplacer l'ensemble des fichiers produits par les notebooks. Activer un GPU (T4 utilisé lors des expériences), vérifier la variable `ROOT` et exécuter les cellules dans l'ordre. Les archives produites sont dans `/kaggle/working/`. Les notebooks 09, 10A et 10E exigent explicitement CUDA ; les phases 10A et 10E reconstruisent les transformations sur le sous-train pour la sélection temporelle interne.

## 3. Index des notebooks et rapports

| Étape | Notebook | Rôle / sortie principale |
| --- | --- | --- |
| 01 | [EDA](../notebooks/01_EDA.ipynb) | Audit de couverture, prix, doublons, cohérence OHLCV, calendrier |
| 02 | [Data Preprocessing](../notebooks/02_Data_Preprocessing.ipynb) | Harmonisation, déduplication, alignement temporel ; `data/processed/`, manifestes |
| 03 | [Market Features](../notebooks/03_Market_Features.ipynb) | Indicateurs techniques et caractéristiques causales DWT/Hurst ; `market_features_v1/` |
| 04 | [FinBERT Embeddings](../notebooks/04_FinBERT_Embeddings.ipynb) | Embeddings et sentiment Raw/Filtered ; `finbert_v1/` |
| 05 | [Sequence Construction](../notebooks/05_Sequence_Construction.ipynb) | Cible, index commun, PCA et scaling train-only ; `sequences_v1/` |
| 06 | [Classical Baselines](../notebooks/06_Classical_Baselines.ipynb) | Références naïves, Ridge et Random Forest ; `models/classical_baselines_v1/`, `results/classical_baselines_v1/` |
| 07 | [Market Only CNN–LSTM](../notebooks/07%20%E2%80%94%20Market%20Only%20CNN%E2%80%93LSTM.ipynb) | Réseau marché seul sur INTC ; `market_only_v1.zip` |
| 08 | [Multimodal Single-Stock](../notebooks/08%20%E2%80%94%20Multimodal%20Single-Stock.ipynb) | Fusion intermédiaire sur INTC ; `multimodal_single_v1.zip` |
| 09 | [Multimodal Multi-Stock](../notebooks/09-multimodal-multi-stock-cnn-lstm.ipynb) | Modèle partagé vs modèles individuels ; `multimodal_multi_v1.zip` |
| 10A | [Training Optimization](../notebooks/10a-training-optimization%20%282%29.ipynb) | Optimisation de la stratégie d'apprentissage ; `training_optimization_v1.zip` |
| 10B | [Rapport Asset-Aware](raports/Rapport_Asset_Aware_Multi_Stock_10B.pdf) | Expériences d'identité de l'actif (notebook non versionné) |
| 10C | [Rapport FinBERT Enhancement](raports/Rapport_FinBERT_Enhancement_10C.pdf) | Expériences d'amélioration textuelle (notebook non versionné) |
| 10D | [Rapport Fusion Optimization](raports/Rapport_Multimodal_Fusion_Optimization_10D.pdf) | Optimisation de la fusion, dont Compact Gated (notebook non versionné) |
| 10E | [Ablation Study](../notebooks/10e-ablation-study.ipynb) | 72 entraînements, contributions des composants ; `ablation_study_v1.zip` |
| 11 | Évaluation finale | Test 2023 réservé ; notebook absent du dépôt |

Les rapports PDF de ces phases sont regroupés dans [raports/](raports/). Chaque notebook expose les paramètres, tests, métriques et exports de l'expérience concernée. Les modèles `.joblib` déjà présents correspondent à Ridge et Random Forest en phase 06 (représentations last, flatten et stats, avec marché seul ou multimodal).

## 4. Architectures et protocole

Les entrées multimodales de référence sont des séquences synchronisées de dimensions **20 × 27** pour le marché et **20 × 37** pour le texte (32 composantes PCA, 3 probabilités de sentiment, volume d'actualités transformé et masque de présence).

Le modèle CNN–LSTM multibranche traite chaque modalité séparément : convolution temporelle causale (kernel 3), LSTM et projection. Les représentations par séance sont ensuite fusionnées et analysées par un troisième bloc temporel. Une couche linéaire produit un rendement scalaire. La version compacte utilise des LSTM à 32 unités ; l'architecture de référence en utilise 128. Les variantes gated ajustent le poids de la représentation textuelle avant la fusion. La variante LSTM Only de 10E retire les convolutions, mais conserve les trois LSTM, la fusion multimodale et la sortie linéaire.

| Période | Rôle |
| --- | --- |
| 2017 | Initialisation des indicateurs |
| 2018–2020 | Sous-train de 10A/10E |
| 2021 | Sélection interne de 10A/10E |
| 2018–2021 | Réentraînement à choix fixés |
| 2022 | Validation dans 06–09 ; confirmation descriptive après sélection dans 10A/10E |
| 2023 jusqu'au 15 décembre | Test final réservé |

Les expériences neuronales utilisent notamment les seeds 42, 123 et 2026. La comparaison suit les mêmes identifiants de cibles et des références naïves (dont Zero Return, rendement prédit nul). Le RMSE est le critère de sélection ; MAE, balanced accuracy directionnelle et R² hors échantillon relatif à Zero Return complètent les diagnostics de 10E. Les métriques de validation ne sont pas des résultats de test.

## 5. Résultats documentés et limites

Extrait des sorties agrégées du notebook 10E, sur les quatre actifs principaux et trois seeds :

| Modèle | RMSE 2021 | RMSE 2022 | BA 2022 |
| --- | ---: | ---: | ---: |
| Zero Return | 2,3465 % | 3,0921 % | 50,00 % |
| Compact Gated complet | 2,3431 % | 3,1068 % | 50,04 % |
| LSTM Only | 2,3408 % | 3,1186 % | 51,93 % |

La variante LSTM Only a été retenue sur le RMSE moyen de 2021 (seed 42 fixée avant la confirmation). Elle présente un léger gain sur la référence naïve en 2021, non confirmé en 2022. La balanced accuracy mesure la moyenne des rappels des classes hausse et non-hausse ; une valeur supérieure à 50 % ne prouve pas la rentabilité. Les ablations ne permettent pas d'établir un apport robuste de DWT, Hurst ou des actualités sur cette période.

Limites : petites séries, fenêtres recouvrantes, régimes de marché variables, disponibilité historique exacte des titres non certifiée, contamination temporelle possible du préentraînement FinBERT. Le jeu 2022 a été consulté dans les phases précédentes. Aucun score du test final 2023 n'est fourni par les notebooks versionnés.

Ce dépôt est un travail académique. Vérifier les licences et les droits de redistribution des données et de FinBERT avant de publier leurs fichiers dérivés.

## 6. Références internes

- [Cahier des charges V3](Cahier_des_charges_V3_FNSPID.pdf)
- [Roadmap Membre 2](Roadmap_Membre_2_FNSPID_V3.md)
- [Rapports d'expérimentation](raports/)
- [Rapport d'ablation 10E](raports/Rapport_Ablation_Study_10E.pdf)
