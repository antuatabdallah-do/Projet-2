# Analyse des Facteurs de Performances Commerciales

> **Projet Data Science** — Identifier les leviers de performance d'une entreprise retail  
> via l'analyse bivariée descriptive (quali-quali, quali-quanti, quanti-quanti)

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?style=flat-square&logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12-4EABE6?style=flat-square)
![SciPy](https://img.shields.io/badge/SciPy-1.11-8CAAE6?style=flat-square&logo=scipy)
![Status](https://img.shields.io/badge/Status-Complet-3fb950?style=flat-square)

---

##  Problématique métier

Une entreprise retail souhaite comprendre **quels facteurs influencent réellement ses marges et son profit**. Elle dispose de 4 ans de données transactionnelles (produits, régions, remises, clients) et cherche à répondre à :

- Les **catégories de produits** ont-elles un impact significatif sur la rentabilité ?
- Les **régions** présentent-elles des disparités de performance ?
- La **politique de remises** détruit-elle de la valeur ?
- Quelles **combinaisons Région × Catégorie** sont les plus profitables ?

---

##  Structure du projet

```
 analyse-performances-commerciales/
├──  README.md
├──  analyse_commerciale.py          ← Script principal (toutes les étapes)
├──  data/
│       └── Sample - Superstore.csv        ← Dataset source (9 994 transactions)
├──  outputs/
│   ├── etape1_exploration.png
│   ├── etape2_quali_quali.png
│   ├── etape3_quali_quanti.png
│   ├── etape4_quanti_quanti.png
│   └── etape5_dashboard.png
└──  requirements.txt
```

---

##  Dataset

**Source :** [Sample Superstore — Tableau Public](https://public.tableau.com/app/learn/sample-data)

| Caractéristique | Valeur |
|---|---|
| Nombre de lignes | 9 994 transactions |
| Nombre de colonnes | 21 variables |
| Période couverte | 2014 – 2017 |
| Marché | États-Unis (4 régions) |

**Variables clés utilisées :**

| Variable | Type | Description |
|---|---|---|
| `Region` | Qualitative | Zone géographique (West, East, Central, South) |
| `Category` | Qualitative | Catégorie produit (Furniture, Office Supplies, Technology) |
| `Sub-Category` | Qualitative | 17 sous-catégories |
| `Segment` | Qualitative | Type de client (Consumer, Corporate, Home Office) |
| `Sales` | Quantitative | Chiffre d'affaires par transaction ($) |
| `Profit` | Quantitative | Profit par transaction ($) |
| `Discount` | Quantitative | Taux de remise appliqué (0 à 0.8) |
| `Profit_Margin`* | Quantitative | Taux de marge calculé (Profit / Sales) |

*Variable créée lors de la phase de feature engineering.*

---

##  Plan d'analyse

```
ÉTAPE 0 → Chargement & feature engineering
ÉTAPE 1 → Exploration initiale (statistiques descriptives)
ÉTAPE 2 → Analyse QUALI-QUALI   (Chi², V de Cramér, tableaux croisés)
ÉTAPE 3 → Analyse QUALI-QUANTI  (ANOVA, boxplots, comparaison de moyennes)
ÉTAPE 4 → Analyse QUANTI-QUANTI (Pearson, Spearman, scatter plots, heatmap)
ÉTAPE 5 → Dashboard de synthèse stratégique
```

---

##  Installation & Lancement

### Prérequis
```bash
Python >= 3.10
```

### Installation des dépendances
```bash
pip install -r requirements.txt
```

### Lancement
```bash
python analyse_commerciale.py
```

Les 5 figures sont générées automatiquement dans le dossier `/outputs/`.

### `requirements.txt`
```
numpy>=1.24
pandas>=2.0
matplotlib>=3.7
seaborn>=0.12
scipy>=1.11
```

---

##  Résultats par étape

### Étape 1 — Exploration initiale

![Exploration](outputs/etape1_exploration.png)

**Ce qu'on observe :**
- La distribution des ventes est fortement asymétrique (log-normale) — la médiane est à **54 $** mais la moyenne à **230 $**, tirée vers le haut par quelques grosses commandes.
- **18.7 % des transactions sont déficitaires** — soit près d'une sur cinq.
- La région **West** génère le plus fort CA total, mais ce n'est pas suffisant pour conclure sur la rentabilité.

---

### Étape 2 — Analyse QUALI-QUALI

![Quali-Quali](outputs/etape2_quali_quali.png)

**Méthodes :** Tableau croisé des effectifs, normalisation par ligne, test du Chi² de Pearson, V de Cramér.

| Test | χ² | p-value | V de Cramér | Conclusion |
|---|---|---|---|---|
| Région × Catégorie | 3.66 | 0.722 | 0.014 |  Pas d'association |
| Segment × Ship Mode | 28.10 | 0.0001 | 0.037 |  Association significative |

**Interprétation :**
La répartition des catégories vendues est **quasi-identique dans toutes les régions** (~60 % Office Supplies, ~20 % Furniture, ~19 % Technology). Les régions ne se différencient pas par leur mix produit mais par leur rentabilité — ce qui oriente l'analyse vers les prix et les remises plutôt que l'assortiment.

---

### Étape 3 — Analyse QUALI-QUANTI

![Quali-Quanti](outputs/etape3_quali_quanti.png)

**Méthodes :** Comparaison de moyennes par groupe, boxplots, test ANOVA à un facteur (F-ratio).

**Profit moyen & marge par Catégorie :**

| Catégorie | CA Moyen | Profit Moyen | Marge | % Pertes |
|---|---|---|---|---|
| Technology | 452 $ | **78.8 $** | **15.6 %** | 14.7 % |
| Office Supplies | 119 $ | 20.3 $ | 13.8 % | 14.7 % |
| Furniture | 350 $ | 8.7 $ | **3.9 %** | **33.7 %** |

**ANOVA :**
- Catégorie → Profit : **F = 54.3, p ≈ 0**  Différence hautement significative
- Région → Profit : **F = 2.6, p = 0.049** Différence significative (limite)
- Sub-Catégorie → Marge : **F = 164.3, p ≈ 0**  Impact majeur

**Résultats marquants :**
- **Tables & Bookcases** : profit moyen négatif — perte structurelle, indépendante du volume vendu.
- **Région Central** : marge moyenne **-10.4 %**, avec 31.9 % de transactions en perte.
- **Copiers & Phones** : sous-catégories les plus profitables.

---

### Étape 4 — Analyse QUANTI-QUANTI

![Quanti-Quanti](outputs/etape4_quanti_quanti.png)

**Méthodes :** Corrélation de Pearson (linéaire), Spearman (non-linéaire/robuste), scatter plots avec régression.

**Corrélations clés :**

| Relation | Pearson | Spearman | Signification |
|---|---|---|---|
| Remise ↔ Profit | **-0.219** | -0.543 | Forte relation négative |
| Remise ↔ Marge | -0.864 | -0.645 | **Très forte relation négative** |
| Ventes ↔ Profit | +0.479 | +0.518 | Relation positive modérée |
| Quantité ↔ Profit | +0.066 | +0.234 | Relation faible |

**Interprétation :**
La corrélation Remise–Marge de **-0.86** (Spearman) est le signal le plus fort du projet. Au-delà de **30 % de remise**, les transactions deviennent quasi-systématiquement déficitaires. Les ventes augmentent avec les remises mais le profit s'effondre : la croissance du volume ne compense pas la destruction de marge.

---

### Étape 5 — Dashboard de synthèse

![Dashboard](outputs/etape5_dashboard.png)

---

##  Recommandations stratégiques

| Priorité | Action | Justification |
|---|---|---|
|  Urgente | Plafonner les remises à **20 % max** | r(Remise, Marge) = -0.86 — les remises > 30 % sont systématiquement déficitaires |
|  Urgente | Revoir le pricing de **Tables & Bookcases** | Profit moyen négatif — perte structurelle indépendante du volume |
|  Importante | Investiguer la région **Central** | Marge moyenne de -10.4 %, 32 % de transactions en perte |
|  Croissance | Renforcer l'offre **Technology** | Marge de 15.6 %, profitable dans toutes les régions |
|  Croissance | Étudier les pratiques **West & East** | Surperformance régionale à diffuser en Central et South |

---

##  Compétences mobilisées

**Analyse statistique**
- Analyse bivariée : quali-quali, quali-quanti, quanti-quanti
- Tests statistiques : Chi² de Pearson, ANOVA, corrélations de Pearson & Spearman
- Feature engineering : création de variables métier (taux de marge, indicateur de perte)

**Visualisation**
- Heatmaps de corrélation et de contingence
- Boxplots avec test ANOVA superposé
- Scatter plots avec régression linéaire
- Barres empilées normalisées
- Dashboard multi-panneaux

**Interprétation métier**
- Traduction de résultats statistiques en recommandations actionnables
- Identification des leviers de rentabilité
- Segmentation par performance (Top/Flop sous-catégories)

---

##  Pour aller plus loin

- **Régression linéaire multiple** : modéliser Profit = f(Remise, Catégorie, Région, ...) pour quantifier l'impact de chaque facteur
- **Clustering** : segmenter les produits ou clients par profil de rentabilité
- **Analyse temporelle** : détecter des saisonnalités ou des tendances de marge dans le temps
- **Machine Learning** : prédire si une transaction sera déficitaire avant de valider la remise

---

## Abdallah Antuat

**[Abdallah]**  
Data Analyst en formation | Passionné par la donnée au service de la décision

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profil-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/antuat-a-6a1490274)
[![GitHub](https://img.shields.io/badge/GitHub-Portfolio-181717?style=flat-square&logo=github)](https://github.com/antuatabdallah-do)

---

*Projet réalisé dans le cadre d'une formation Data Analyst. Dataset public Superstore — Tableau Software.*
