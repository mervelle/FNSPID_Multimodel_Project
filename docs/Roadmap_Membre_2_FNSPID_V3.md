# Roadmap personnelle — Membre 2

**Projet :** Multimodal Deep Learning for Stock Return Forecasting in the Semiconductor Industry  
**Modèle :** FinBERT + DWT/Hurst + Multi-Branch CNN–LSTM  
**Dataset :** FNSPID  
**Statut au 27 novembre 2026 :** lecture scientifique et audit textuel terminés ; prix, export et alignement à valider.  
**Référence :** cahier des charges V3.0, 27 novembre 2026.

## 1. Mission et résultat attendu

Construire un modèle de prédiction boursière multimodal inspiré de Siddiqui et al. (2026), en conservant deux branches spécialisées (marché et actualités) et une troisième branche CNN–LSTM de fusion intermédiaire. Commencer sur Intel (INTC), puis entraîner un modèle partagé sur INTC, AMD, MU et QCOM. NVIDIA (NVDA) reste une expérience complémentaire de robustesse aux interruptions de collecte. Ces choix sont conditionnés à la validation des prix et de la couverture après alignement. Mesurer l'apport des actualités et comparer les résultats aux deux autres architectures du groupe avec un protocole commun.

**Méthode de travail personnelle :** comprendre chaque module, identifier ses entrées et sorties, écrire moi-même le code à partir de hints, tester, faire relire, documenter les résultats, puis passer au module suivant. Ne pas entraîner l'architecture complète avant d'avoir validé ses composants.

**Priorités :** `[x]` = étudié/terminé, `[ ]` = à faire. Les étapes de lecture cochées signifient que le contenu a été parcouru, pas que tous les acquis ont été évalués. Les tâches marquées *Commun* nécessitent une coordination avec les autres membres. Les extensions *Optionnel* ne doivent pas retarder la baseline.

## 2. Lecture scientifique — terminée

- [x] A01 — Abstract : problématique et contribution.
- [x] A02 — Introduction & Related Work : motivation, fusion multimodale.
- [x] A03 — Data Collection : données de marché, actualités et alignement.
- [x] A04 — Wavelet Transform et Hurst Exponent.
- [x] A05 — FinBERT et Sentiment Analysis.
- [x] A06 — CNN 1D : convolution, filtres, padding, stride, paramètres.
- [x] A07 — LSTM : états, portes, gradients et dimensions.
- [x] A08 — Multi-Branch Architecture et Intermediate Fusion.
- [x] A09 — Experimental Results & Critical Analysis.
- [x] A10 — Synthèse et roadmap d'implémentation.
- [ ] A11 — Finaliser les notes de lecture et les réponses de rappel actif restantes ; expliquer l'architecture sans support.

## 3. Configuration retenue après audit et validations restantes

| Décision | Configuration V3.0 | Statut |
|---|---|---|
| Source | FNSPID, version Parquet communautaire ; `nasdaq_exteral_data.parquet` pour les titres | Source textuelle retenue pour ce périmètre |
| Univers principal | INTC, AMD, MU, QCOM | Retenu après audit textuel ; contrôle conjoint à faire |
| Entreprise pilote | INTC | Retenue sous réserve des prix et de l'alignement |
| Extension | NVDA | Optionnelle, 13 mois sans observation |
| Texte | `Article_title`, titres dédupliqués, `explicit_mention` conservé | Retenu |
| Target | Rendement close-to-close à la prochaine séance : `P[t+1]/P[t]-1` | Configuration retenue, à ratifier collectivement |
| Prix de référence | FNSPID, série cohérente avec splits/dividendes ; historique dès 2017 | Schéma et ajustements à vérifier |
| Cutoff | Après clôture America/New_York ; date de publication → première séance strictement postérieure | Règle conservatrice retenue |
| Période et splits | Cibles 2018–2021 / 2022 / 2023 jusqu'au 15 décembre | Retenus sous réserve de couverture des prix |
| Métrique principale | MAE ou RMSE du rendement | À fixer avec le groupe avant test |
| Lookback | 20 séances initialement | À tester sur validation |
| Embedding | FinBERT gelé, moyenne par ticker et séance | Checkpoint/dimension à confirmer |

**Résultats vérifiés dans `Untitled1 (3).ipynb` :** 39 641 titres valides Nasdaq, 694 doublons retirés, 38 947 titres dédupliqués dont 29 034 pour le périmètre principal et 9 913 pour NVDA (2018–2023). Toutes les clés valides d'All_external sont présentes dans Nasdaq pour les cinq actifs étudiés. Sur 2018–2022, 11 694 / 27 297 titres (42,84 %) mentionnent explicitement l'entreprise ; le filtrage conserve 66,67 à 76,09 % des jours calendaires initialement couverts. INTC possède 1 165 jours après filtrage. Les heures à minuit dominent ; elles ne sont pas prises comme des heures de publication fiables. Les quatre actifs principaux ont 72 mois actifs sur 72 avant filtrage, NVDA 59. Ces résultats ne mesurent pas encore les séances boursières couvertes.

- [ ] G01 — Ratifier collectivement le dataset maître, les règles d'alignement, les dates, la target et les métriques après contrôle financier.
- [x] G02 — Sélectionner les candidats sur les critères de couverture et de qualité, avant tout score prédictif. La couverture brute 2023 a été inspectée ; la pertinence et le filtrage ont été étudiés sur 2018–2022. Aucun score test utilisé.
- [ ] G03 — Définir les versions des fichiers communs et les responsabilités (référent du dataset, extraction, revue).
- [x] G04 — Documenter les décisions de l'audit dans `FNSPID_Dataset_Configuration.md` ; compléter le registre et les écarts au paper au fil de l'implémentation.

## 4. Phase pratique 0 — Environnement et tests indépendants

**Réalisable immédiatement, sans les extraits FNSPID.**

- [x] B01a — Créer l’espace Google Colab pour l’audit.
- [ ] B01b — Créer le dépôt Git commun (branche personnelle `member2-cnn-lstm`).
- [ ] B02 — Préparer les dossiers `data`, `notebooks`, `src`, `models`, `results`, `docs`.
- [x] B03a — Utiliser DuckDB/httpfs, pandas, NumPy, matplotlib et seaborn pour l’audit Colab.
- [ ] B03b — Vérifier l’environnement d’implémentation complet : Python, scikit-learn, PyWavelets, Transformers, TensorFlow/Keras et PyArrow.
- [ ] B04 — Vérifier CPU/GPU, versions, compatibilité des bibliothèques et espace disponible ; conserver les versions dans `requirements.txt`.
- [ ] B05 — Créer un petit OHLCV synthétique avec suffisamment de séances pour tester les fenêtres ; respecter High/Low et utiliser un volume positif.
- [ ] B06 — Préparer de petits exemples financiers fictifs pour tester FinBERT et des tenseurs synthétiques pour tester les CNN/LSTM.

**Validation :** environnement reproductible, données fictives clairement identifiées, aucun score synthétique présenté comme un résultat financier réel.

## 5. Phase pratique 1 — Extraction, EDA et préparation commune

L'audit textuel a été réalisé personnellement dans Colab. Les extraits financiers et l'archive finale restent à obtenir et à partager avec le groupe.

### C. Acquisition et audit (Commun)

- [x] C01 — Interroger à distance les deux fichiers Parquet FNSPID avec DuckDB ; contrôler le schéma, les effectifs, les couvertures annuelle/mensuelle/quotidienne et le chevauchement. Retenir `nasdaq_exteral_data.parquet` pour les titres des cinq entreprises.
- [ ] C02 — Télécharger les cinq historiques de prix depuis `Stock_price/full_history/` du dépôt Parquet communautaire, en épinglant la révision. Si un fichier manque, utiliser `Stock_price/full_history.zip` du dépôt original. Conserver les prix 2017–2023.
- [x] C03 — Évaluer les dix candidats initiaux, dont FB/META et GOOG/GOOGL ; écarter les plateformes et l'électronique du périmètre principal ; conserver les quatre semi-conducteurs et NVDA en complément.
- [ ] C04 — Vérifier les colonnes, types, dates extrêmes, valeurs manquantes, doublons, anomalies OHLCV et événements sur titres (splits, dividendes). Comparer les dates au calendrier officiel des séances ; ne pas traiter une séance de prix manquante comme un jour férié.
- [x] C05 — Auditer les titres, doublons, mentions explicites, échantillon de 100 titres et timestamps suspects ; documenter les limites du filtrage.
- [ ] C06 — Calculer la couverture conjointe prix/news avant et après filtrage, après affectation à la première séance strictement postérieure ; rapporter par actif et année (développement pour les décisions).
- [x] C07a — Retenir INTC comme pilote, INTC/AMD/MU/QCOM en Multi-Stock, NVDA en complément et la période 2018–2023 sous réserve de C04/C06.
- [ ] C07b — Confirmer les choix avec le groupe après C04/C06 ; ne pas optimiser sur les scores 2023.
- [ ] C08 — Exporter `financial_news.csv` (38 947 titres attendus, `explicit_mention` inclus), `stock_prices.csv`, `dataset_config.json` et `FNSPID_Semiconductors.zip` ; consigner révisions, empreintes SHA-256, provenance et droits de redistribution. Vérifier l'équivalence avec les sources originales si nécessaire ; le contrôle exhaustif n'a pas été réalisé.

### D. Nettoyage et alignement (Commun)

- [ ] D01 — Harmoniser les identifiants d'actifs et les dates ; trier chaque historique chronologiquement.
- [x] D02a — Dédupliquer les titres par ticker, horodatage exact et titre normalisé ; conserver les associations à plusieurs actifs et le booléen `explicit_mention`.
- [ ] D02b — Créer les identifiants `article_id`, les liens article-actif et les tables traçables ; contrôler les doublons résiduels (URL, republications), sans supprimer automatiquement les liens multi-actifs.
- [ ] D03 — Normaliser les horodatages et utiliser le calendrier boursier, y compris les jours fériés et clôtures anticipées.
- [ ] D04 — Affecter chaque actualité à la première séance strictement postérieure à sa date enregistrée (date seule), puis utiliser l’information au cutoff après clôture de cette séance. Ne jamais inventer une heure de publication.
- [ ] D05 — Appliquer cette règle uniforme aux week-ends, jours fériés et toutes les dates, même si une heure est renseignée ; exclure les textes dont la disponibilité historique n’est pas établie. Conserver l’horodatage brut et documenter la date de référence.
- [ ] D06 — Construire les tables `market_daily`, `news_articles`, `news_asset_links`, `master_daily` avec un dictionnaire de données.
- [ ] D07 — Conserver les séances sans actualités ; distinguer absence d'actualité et défaut de collecte si possible.
- [ ] D08 — Contrôler l'unicité de `(asset_id, session_date)`, l'absence de multiplication des lignes et `available_at <= cutoff_at`.

**Livrables D0–D2 (communs) :** extraits bruts, EDA, tables documentées et versionnées, contrôles de qualité et d'alignement.

## 6. Phase pratique 2 — Market Feature Engineering (ma responsabilité)

**Commencer sur les données synthétiques, puis appliquer les mêmes fonctions aux vrais historiques.** Pour chaque indicateur : comprendre le sens financier, calculer un exemple simple, écrire une fonction, vérifier les résultats et documenter la période de chauffe.

### E. Indicateurs techniques du paper (p. 7)

| ID | Indicateur | Paramètres publiés | Tâche |
|---|---|---|---|
| E01 | RSI | 14 | - |
| E02 | Stochastic Oscillator | 14, 3, 3 | - |
| E03 | Williams %R | 14 | - |
| E04 | SMA | 10 | - |
| E05 | EMA | 10 | - |
| E06 | Supertrend | 10, 3 | - |
| E07 | MACD | 12, 26, 9 | - |
| E08 | Volume Price Trend (VPT) | Non précisé | - |
| E09 | Bollinger Bands | 14, 2 | - |

- [ ] E01 — Implémenter et tester RSI(14).
- [ ] E02 — Implémenter et tester Stochastic Oscillator(14,3,3).
- [ ] E03 — Implémenter et tester Williams %R(14).
- [ ] E04 — Implémenter et tester SMA(10).
- [ ] E05 — Implémenter et tester EMA(10).
- [ ] E06 — Implémenter et tester Supertrend(10,3).
- [ ] E07 — Implémenter et tester MACD(12,26,9).
- [ ] E08 — Implémenter et tester VPT.
- [ ] E09 — Implémenter et tester Bollinger Bands(14,2).
- [ ] E10 — Définir les sorties exactes retenues (certains indicateurs ont plusieurs composantes), vérifier les formules contre une référence indépendante et documenter les conventions d'initialisation et les cas de dénominateur nul.
- [ ] E11 — Calculer séparément par actif ; utiliser uniquement le passé, conserver l'ordre temporel, gérer NaN et période de chauffe sans remplissage par le futur.

### F. Hurst Exponent et DWT

- [ ] F01 — Implémenter R/S : moyenne, écarts cumulés, étendue R, écart-type S, régression log-log ; estimer H et la constante C.
- [ ] F02 — Choisir le signal utilisé et les fenêtres/échelles suffisamment longues pour Hurst ; tester sur séries synthétiques et gérer les séries constantes.
- [ ] F03 — Comprendre et vérifier une DWT Haar/db1, puis sélectionner une ondelette Daubechies et une décomposition à un niveau.
- [ ] F04 — Définir les composantes retenues, la fenêtre, le traitement des bords et la méthode de reconstruction ou de synthèse des coefficients.
- [ ] F05 — Produire des caractéristiques datées par fenêtre historique glissante et par ticker ; éviter une DWT ou une estimation Hurst globale utilisant des observations futures.
- [ ] F06 — Tester la causalité : modifier artificiellement les observations postérieures à une date et vérifier que les features disponibles à cette date ne changent pas.
- [ ] F07 — Visualiser les transformations et documenter leurs paramètres, leur coût et leurs limites ; conserver un jeu de features sans DWT/Hurst pour les ablations.

**Livrable :** `market_features.parquet`, dictionnaire des variables, fonctions réutilisables et tests. Le nombre final de variables F sera mesuré et non forcé à 19.

## 7. Phase pratique 3 — FinBERT & Financial News (partageable)

- [ ] N01 — Choisir et identifier le checkpoint FinBERT, sa révision, son tokenizer, sa licence, la dimension réelle D et la longueur maximale des tokens.
- [ ] N02 — Tester sur quelques phrases positives, négatives, neutres et ambiguës ; distinguer probabilités de sentiment et embeddings contextualisés.
- [x] N03a — Retenir les titres (`Article_title`) et les mentions explicites pour la baseline ; conserver tous les titres dédupliqués pour la comparaison Raw vs Filtered.
- [ ] N03b — Définir un nettoyage minimal préservant la négation et le contexte, contrôler les langues et la troncature ; ne pas introduire de NER obligatoire.
- [ ] N04 — Extraire une représentation par article avec un pooling documenté (par ex. CLS ou pooled output) ; utiliser le mode inférence sans entraînement de FinBERT.
- [ ] N05 — Mesurer vitesse, mémoire et troncature sur un petit lot ; ajuster le batch d'encodage et prévoir des checkpoints de reprise.
- [ ] N06 — Encoder les articles uniques par lots, sauvegarder les embeddings et leurs identifiants/version pour éviter de tout recalculer.
- [ ] N07 — Agréger les embeddings par actif et séance admissible (moyenne initialement) pour Raw et Filtered séparément ; conserver `news_count`, `has_news` et/ou `news_missing`.
- [ ] N08 — Représenter explicitement les séances sans actualité (vecteur nul + indicateur d'absence proposé) et décider comment transmettre cet indicateur au réseau.
- [ ] N09 — Vérifier les dimensions, la finitude des valeurs, la correspondance des articles et dates, et l'absence de fuite.
- [ ] N10 — *Optionnel* : comparer l'encodage individuel puis agrégation à la concaténation quotidienne du paper, avec gestion de la troncature.

**Livrable :** cache d'embeddings, `news_daily.parquet`, configuration FinBERT et journal des traitements. Partager le cache si les membres emploient exactement la même configuration.

## 8. Phase pratique 4 — Target, splits et construction des séquences (Commun)

- [ ] S01 — Fixer la target et la série de prix avec le groupe. Pour le rendement : `r(t+1) = P(t+1)/P(t) - 1`, où t+1 est la prochaine séance, pas le lendemain calendaire.
- [ ] S02 — Joindre les features financières et les embeddings sur l'actif et la séance ; conserver les clés, cutoff, target_date, indicateurs d'absence.
- [ ] S03 — Appliquer les splits par date de cible : 2018–2021, 2022, 2023 jusqu’au 15 décembre. Aucun label hors période dans un split ; autoriser les historiques de features des périodes antérieures s’ils étaient disponibles au cutoff. Exclure les premières fenêtres news incomplètes faute de préhistorique, ou récupérer explicitement ce préhistorique ; ne pas assimiler une date hors extraction à une absence réelle de news.
- [ ] S04 — Ajuster les scalers et toute transformation apprise sur le train seul ; enregistrer les objets ajustés. Privilégier des variables comparables entre actifs (rendements, ratios, volumes relatifs).
- [ ] S05 — Construire les fenêtres glissantes synchronisées de L séances, séparément par actif, sans traverser deux tickers.
- [ ] S06 — Produire les tenseurs `X_market: (N,L,F)`, `X_news: (N,L,D)` et `y: (N,1)` pour la régression ; gérer explicitement le masque de news (D peut inclure des indicateurs supplémentaires).
- [ ] S07 — Vérifier que les trois ensembles sont distincts en dates de cible, que les deux modalités d'un exemple correspondent au même actif et que toutes les entrées précèdent la target.
- [ ] S08 — Fixer les observations d'évaluation communes aux trois membres ; sauvegarder un index `asset_id, decision_date, target_date, split`.

**Livrable :** jeux de données reproductibles, scalers, index des splits et tests anti-leakage. N désigne le nombre d'exemples, B la taille d'un batch, L la longueur de fenêtre, F et D les dimensions réelles des deux entrées.

## 9. Phase pratique 5 — Construction des modèles

### M0. Baselines simples (Commun)

- [ ] M01 — Calculer une baseline naïve : rendement prédit nul (ou persistance du prix si la cible est le prix).
- [ ] M02 — Entraîner une baseline ML (Ridge, Random Forest ou autre méthode commune adaptée à la cible) sur les données passées.
- [ ] M03 — Évaluer ces références sur les mêmes observations que le futur modèle.

### M1. Market Only CNN–LSTM (ma première baseline Deep Learning)

- [ ] M04 — Construire un CNN 1D (64 filtres, kernel 3), un LSTM (128 unités) et une tête de régression.
- [ ] M05 — Vérifier `model.summary()`, les shapes et les paramètres sur un batch synthétique ; vérifier une passe avant et arrière sans NaN.
- [ ] M06 — Entraîner sur INTC (après validation conjointe) avec early stopping sur validation ; sauvegarder les meilleurs poids et l'historique d'entraînement.
- [ ] M07 — Comparer aux baselines simples sur des données identiques ; réserver le test final tant que les choix ne sont pas gelés.

### M2. Branche textuelle et modèle multimodal Single-Stock

- [ ] M08 — Construire la branche News : Conv1D(128, kernel 3), LSTM(128), projection Dense(64) par séance.
- [ ] M09 — Tester indépendamment la branche et ses sorties ; *optionnel* : entraîner un modèle News Only.
- [ ] M10 — Adapter la branche Market pour retourner L états et projeter chaque état sur 128 dimensions.
- [ ] M11 — Concaténer les sorties par séance sur le dernier axe : `(B,L,128)` + `(B,L,64)` → `(B,L,192)`.
- [ ] M12 — Construire la troisième branche : Conv1D(32, kernel 3), LSTM(128) final, Dense(1) linéaire pour le rendement.
- [ ] M13 — Tester l'assemblage complet sur des tenseurs synthétiques, vérifier les shapes, les gradients, les valeurs finies et la correspondance des entrées.
- [ ] M14 — Entraîner le modèle complet sur INTC avec News Filtered. Comparer Market Only vs Market + News avec des dates, cibles et budgets comparables.
- [ ] M15 — Documenter les écarts avec le paper ; *optionnel* : reproduction structurelle inspirée des shapes publiées, adaptée à la cible commune, pour évaluer l'intérêt du véritable axe temporel. Ne pas prétendre reproduire exactement les résultats du Nifty 50.

### Architecture temporelle proposée (V1/V2)

```mermaid
flowchart TD
    A[Market: B × L × F] --> C[Conv1D 64, kernel 3]
    B[News: B × L × D] --> D[Conv1D 128, kernel 3]
    C --> E[LSTM 128, return_sequences=True]
    D --> F[LSTM 128, return_sequences=True]
    E --> G[Dense 128 par séance]
    F --> H[Dense 64 par séance]
    G --> I[Concatenate: B × L × 192]
    H --> I
    I --> J[Conv1D 32, kernel 3]
    J --> K[LSTM 128, return_sequences=False]
    K --> L[Dense 1 linéaire]
    L --> M[Rendement J+1]
```

| Paramètre | Initialisation | Origine |
|---|---|---|
| CNN filtres 64 / 128 / 32 ; kernel 3 | Conservés | Paper |
| LSTM 128 unités | Conservé | Paper |
| Dense Market / News 128 / 64 | Conservés | Paper |
| Activation LSTM | Tanh standard initialement ; ReLU à comparer | ReLU indiqué dans le paper |
| News dropout / recurrent dropout | 0,2 / 0,2 à tester | Paper |
| Learning rate / epochs max | 0,001 / 50 | Paper |
| Optimiseur / batch | Adam / 32 | Proposition |
| Longueur L / padding | 20 / causal initialement (Same à comparer) | Proposition |
| FinBERT / agrégation | Gelé / moyenne journalière | Proposition |
| Sortie / loss | Dense(1) linéaire / MSE | Proposition pour rendement |

Le paper présente des entrées de forme (19,1) et (1,512), des branches News/Fusion de longueur 1, un embedding de 768 dans le texte contre 512 dans les tableaux et une sortie Dense(3) non suffisamment expliquée. Notre adaptation conserve les CNN–LSTM et la fusion, mais supprime le Flatten avant fusion, omet initialement le pooling temporel, projette les états par séance et adapte la sortie. La Batch Normalization est également à décider/tester. Les valeurs de F, D, L, la target et les hyperparamètres ne sont pas définitifs.

### M3. Multi-Stock

- [ ] M16 — Étendre le pipeline à INTC, AMD, MU et QCOM après validation sans changer la structure des entrées ; vérifier normalisation et dates communes.
- [ ] M17 — Constituer des batches mélangeant des fenêtres de plusieurs actifs, jamais les actifs à l'intérieur d'une fenêtre.
- [ ] M18 — Entraîner un seul modèle partagé ; mesurer le déséquilibre entre actifs et documenter toute pondération ou représentation du ticker.
- [ ] M19 — Entraîner les références Single-Stock séparément pour les actifs évalués, puis comparer sur les mêmes observations et dates.
- [ ] M20a — *Optionnel* : étudier NVDA séparément pour la robustesse aux news indisponibles, sans modifier le test principal.
- [ ] M20b — *Optionnel* : Cross-Stock Generalization, exclure entièrement un actif du train/validation et l'évaluer sur la période finale.

**Livrable D3 :** notebooks, fonctions, configs et checkpoints des modèles de référence Single-Stock et Multi-Stock.

## 10. Phase pratique 6 — Évaluation, ablations et optimisation

- [ ] R01 — Fixer métrique principale, protocole et budget d'entraînement avant le test final ; ajuster les hyperparamètres uniquement sur validation.
- [ ] R02 — Vérifier les unités : MAE et RMSE sur les rendements non standardisés ; exprimer clairement la fraction ou les points de pourcentage. Calculer MSE, R² et Directional Accuracy ; définir le traitement des rendements nuls. Éviter MAPE pour les rendements proches de zéro.
- [ ] R03 — Évaluer les baselines et modèles gelés sur le même jeu de test ; rapporter aussi les erreurs par actif, catégorie, période et séances avec/sans news.
- [ ] R04 — Comparer Market Only / Market + News (obligatoire) et Single-Stock / Multi-Stock (obligatoire), sur des observations identiques.
- [ ] R04b — Comparer News Raw (titres dédupliqués) et News Filtered (mentions explicites), à architecture, cibles et dates identiques ; figer les choix sur validation avant test.
- [ ] R05 — Tester avec/sans DWT, avec/sans Hurst et, si le budget le permet, CNN seul / LSTM seul / CNN–LSTM ; ne modifier qu'un facteur à la fois et réentraîner chaque variante.
- [ ] R06 — Répéter les expériences principales avec plusieurs seeds (3 proposées selon ressources) ; rapporter moyenne et dispersion.
- [ ] R07 — Mesurer les temps, mémoire et coût d'encodage/entraînement ; documenter l'overfitting et les erreurs en périodes volatiles.
- [ ] R08 — *Optionnel* : walk-forward validation, incertitude par blocs de dates, comparaison tanh/ReLU, fenêtres ou agrégations différentes, XAI.
- [ ] R09 — Générer les courbes train/validation, réel/prédit, distributions des erreurs, résultats par ticker et tableaux d'ablation.
- [ ] R10 — Sauvegarder `predictions.parquet` (`run_id`, `model`, `asset_id`, `date`, `target`, `prediction`, `split`), `metrics.json` ou CSV, configs, seeds et checkpoints ; préciser agrégation macro/micro.
- [ ] R11 — Participer à la comparaison finale des trois architectures sur le même dataset maître ; expliquer les gains, les résultats négatifs et les limites sans comparer directement les scores FNSPID aux scores Nifty 50.

**Livrable D4 :** dossier de résultats reproductibles et évaluation comparative commune.

## 11. Phase finale — Documentation et soutenance

- [ ] P01 — Rédiger le résumé du paper et la justification de chaque composant.
- [ ] P02 — Présenter la méthodologie, les dimensions des tenseurs et le schéma final ; distinguer paramètres publiés et décisions personnelles.
- [ ] P03 — Documenter les sources, la préparation, les règles anti-fuite, les hyperparamètres et les expériences.
- [ ] P04 — Rédiger l'analyse des résultats (y compris les résultats négatifs), les limites et perspectives.
- [ ] P05 — Préparer le README avec les étapes d'exécution et la procédure de reproduction ; vérifier un run propre à partir des fichiers versionnés.
- [ ] P06 — Préparer ma partie du rapport et des slides ; répéter la soutenance et répondre aux questions sur CNN, LSTM, FinBERT, DWT/Hurst et fusion.
- [ ] P07 — *Optionnel, après validation des modèles* : contribuer à un dashboard ou un backtest simulé avec coûts, exécution réaliste et benchmark buy-and-hold. Aucune transaction réelle.

**Livrable D5 :** rapport, présentation, documentation et démonstration si le temps le permet.

## 12. Organisation proposée des notebooks

| Notebook | Contenu | Responsabilité |
|---|---|---|
| `00_Data_Acquisition.ipynb` | DuckDB, extraction et manifeste ; reprendre `Untitled1 (3).ipynb` | Commun |
| `01_EDA.ipynb` | Couverture et qualité prix/news | Commun |
| `02_Data_Preprocessing.ipynb` | Nettoyage, identifiants, cutoff | Commun |
| `03_Market_Features.ipynb` | Indicateurs, Hurst, DWT | Membre 2 |
| `04_FinBERT_Embeddings.ipynb` | Encodage, agrégation, cache | Partageable |
| `05_Sequence_Construction.ipynb` | Target, splits, scalers, tenseurs | Commun |
| `06_Classical_Baselines.ipynb` | Naïf, Ridge/RF | Commun |
| `07_Market_Only.ipynb` | CNN–LSTM financier | Membre 2 |
| `08_Multimodal_Single_Stock.ipynb` | Trois branches et fusion | Membre 2 |
| `09_Multimodal_Multi_Stock.ipynb` | Entraînement partagé | Membre 2 |
| `10_Ablation_Study.ipynb` | Comparaison des variantes | Membre 2 |
| `11_Final_Evaluation.ipynb` | Comparaison des architectures | Commun |

Extraire les fonctions stabilisées dans `src/`. Ne pas versionner les fichiers bruts volumineux ou les poids dans Git. Partager les petits extraits, scripts et configurations ; stocker les gros artefacts dans un espace partagé autorisé.

## 13. Planning indicatif et jalons

| Semaine | Priorité personnelle | Jalon |
|---|---|---|
| S1 | Finaliser prix/export, contrôle conjoint, environnement, RSI et autres indicateurs | Données vérifiées et premiers modules testés |
| S2 | Hurst/DWT, FinBERT, dataset maître et fenêtres | Entrées validées et sans fuite |
| S3 | Baselines ML, Market Only et Multimodal Single-Stock | Modèles V1 reproductibles |
| S4 | Multi-Stock, références par actif, validation | Modèle V2 fonctionnel |
| S5 | Évaluation finale, ablations, rapport, soutenance | Dossier de résultats commun |

Planning flexible selon la disponibilité des données, du GPU et la durée d'encodage. Si les ressources sont limitées, privilégier E0–E3 du cahier des charges et réduire les expériences optionnelles avant de réduire la rigueur du protocole.

## 14. Prochaine action concrète

**Priorité immédiate : C02 → C04 → C06 → C07b → C08.** Reprendre le notebook d’audit, exporter les titres et télécharger les cinq historiques de prix, contrôler OHLCV/ajustements/calendrier, calculer la couverture après alignement sur 2018–2022 et partager l’archive. Le test 2023 reste réservé aux évaluations finales.

En parallèle, terminer B01b–B06 puis commencer E01 : RSI(14). Comprendre le calcul, écrire moi-même une fonction à partir de hints, tester sur OHLCV synthétique puis réel. Passer au Stochastic Oscillator seulement après validation. Aucun entraînement comparatif réel avant validation du dataset maître et du protocole commun.

## 15. Références et limites

- Cahier des charges V3.0 : `Cahier_des_charges_V3_FNSPID.pdf`, sections 02–14 (données, protocole, modèle 2, livrables).
- Siddiqui et al. (2026), *Integrating sentiment analysis with CNN–LSTM models for stock price forecasting*, IIMB Management Review 38, 100675. [DOI](https://doi.org/10.1016/j.iimb.2026.100675). Figure 2 et tableaux 2–7 pour l'architecture ; tableaux 8–9 pour l'évaluation.
- [FNSPID — dépôt original](https://huggingface.co/datasets/Zihan1004/FNSPID)
- [FNSPID — version Parquet communautaire](https://huggingface.co/datasets/beachside1234/FNSPID) : source utilisée pour l’audit textuel ; la correspondance exhaustive avec l’original et les révisions restent à documenter.
- [Publication FNSPID](https://arxiv.org/abs/2402.06698)

Les choix d'organisation des notebooks, de TensorFlow/Keras, de l'activation tanh initiale, du padding causal, de l'agrégation des embeddings et du planning détaillé sont des propositions de travail. La couverture textuelle a été vérifiée dans `Untitled1 (3).ipynb` ; voir `FNSPID_Dataset_Configuration.md`. Le téléchargement des prix, leurs ajustements, la couverture après alignement, l’export, la ratification collective du protocole et les performances ne sont pas attestés. La sélection textuelle a examiné la couverture brute 2023 ; aucun résultat prédictif du test n’a été consulté.
