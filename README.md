# Analyse du Comportement d’Achat des Clients E-commerce

_Projet d’EDA et segmentation RFM — Python (Jupyter)_

## Contexte et objectif

Ce dépôt contient une **analyse exploratoire des données (EDA)** complète et une **segmentation RFM** sur un jeu de données e-commerce synthétique.

**Objectifs** :
- Comprendre les **tendances d’achat** et le **profil des clients**.
- Identifier les **facteurs associés au désabonnement** (20 % des clients).
- Effectuer une **segmentation RFM** (Récence, Fréquence, Montant) pour cibler les actions marketing.
- Détecter les **clients atypiques** et analyser les **patterns saisonniers**.

## Données

**Variables principales** :
- **Identifiants** : ID client, nom client.
- **Démographiques** : Âge (18–70 ans, médiane 44), Sexe (équilibré).
- **Transactions** : Date d’achat, Catégorie produit, Prix (10–500 €), Quantité (1–5), Montant total (100–5350 €).
- **Paiement** : Mode (crédit card dominant, crypto rare).
- **Comportement** : Retour (0/1, équilibré), **Désabonnement** (20 % désabonnés).

**Statistiques descriptives clés** (variables numériques) :

| Variable | Moyenne | Écart-type | Min | Médiane | Max |
|----------|---------|------------|-----|---------|-----|
| Prix produit | 254,66 € | 141,57 | 10 | 255 | 500 |
| Quantité | 3,00 | 1,41 | 1 | 3 | 5 |[file:14]
| Montant total | 2725,37 € | 1442,93 | 100 | 2724 | 5350 |
| Âge client | 43,94 | 15,35 | 18 | 44 | 70 |

**Catégories produits dominantes** : Clothing, Books (~30 % chacun), puis Electronics, Homme.

## Méthodologie

### 1. Nettoyage des données

- **Doublons** : Aucun détecté.
- **Valeurs manquantes** : Retour (47 596) → imputées par mode (0).
- **Types** : Conversion dates et catégorielles.
- **Suppression** : ID client et Âge (redondance).

### 2. Analyse univariée

- **Numériques** : Distributions symétriques (skewness ≈ 0), non normales (test Shapiro).
- **Catégorielles** :
  - Mode paiement : Crédit card > PayPal >> Crypto.
  - Désabonnement : 20 % (80 % conservés).

### 3. Analyse bivariée

- **Corrélations numériques** : Faibles (max ρ ≈ 0,05 Montant × Âge).
- **Tests Chi² avec désabonnement** :
  - **Genre** : Significatif (p < 0,05).
  - Catégorie produit, Mode paiement, Retour : Non significatifs.

### 4. Analyse RFM (Récence, Fréquence, Montant)

**Statistiques RFM clés** :
- **Récence** : Q1 < 66 jours, médiane 163 jours, max > 1353 jours.
- **Fréquence** : Majorité 11–23 achats, max 315 achats.
- **Montant** : Q1 9517 €, médiane 14374 €, Q3 20799 €.

### 5. Segmentation clients (RFM)

| Segment | Description | Priorité marketing |
|---------|-------------|-------------------|
| **Meilleurs clients** | Haute valeur, récents, fréquents | Fidélisation VIP |
| **Clients fidèles** | Fréquents, bonne valeur | Programmes de fidélité |
| **Clients à risque** | Fréquents mais inactifs récemment | Campagnes réactivation |
| **Nouveaux clients** | Récents mais peu fréquents | Acquisition |
| **Autre** | Majorité des clients | Surveillance |

### 6. Analyse temporelle / saisonnière

- **Ventes mensuelles** : Stables (15–16 M€/mois 2020–2023), chute brutale dernier mois.
- **Ventes hebdomadaires** : Légèrement supérieures mardi–vendredi.
- **Catégories** : Books et Clothing dominent (4–5 M€/mois chacune).
- **Désabonnement** : Stable à 20 % sur toute la période.

### 7. Détection d’anomalies

- **Clients atypiques RFM** : ~2000 par dimension (Récence, Fréquence, Montant).
- Exemples : Montant > 250k€, Fréquence > 270 achats → segment « Clients à risque ».

## Structure du dépôt

```text
.
├── data/
│   └── ecommerce_clients.csv      # Données brutes
├── notebooks/
│   └── projet_final_EDA-1.ipynb   # Notebook EDA complet
├── reports/
│   └── Rapport-dAnalyse-de-Donnees-_-Comportement-d-achat-de-client.pdf
├── figures/
│   ├── distributions_numeriques.png
│   ├── rfm_boxplots.png
│   ├── segmentation_rfm.png
│   ├── ventes_tempornelles.png
│   └── clients_atypiques.png
├── requirements.txt
└── README.md

## requirements.txt
pandas
numpy
matplotlib
seaborn
scipy
plotly  # pour visualisations interactives
scikit-learn  # pour tests statistiques
