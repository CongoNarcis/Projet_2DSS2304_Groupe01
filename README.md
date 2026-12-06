# Projet 2DSS2304 — Entrepôt de données, ETL, OLAP et fouille de données de santé

## 1. Présentation du projet

Ce projet porte sur la conception et l'implémentation d'un entrepôt de données appliqué au domaine de la santé.

Il vise à mettre en œuvre une chaîne de traitement décisionnel permettant d'explorer, de nettoyer, de transformer, de stocker et d'analyser des données relatives aux structures sanitaires, aux médicaments, aux patients, aux approvisionnements et aux dispensations.

Le projet utilise des données fictives à des fins pédagogiques.

## 2. Objectifs

Les principaux objectifs sont :

- Explorer et caractériser les jeux de données sources.
- Identifier et traiter les anomalies de qualité.
- Concevoir un modèle dimensionnel adapté aux besoins analytiques.
- Mettre en œuvre un processus ETL.
- Construire un entrepôt de données avec DuckDB.
- Réaliser des analyses multidimensionnelles (OLAP).
- Produire une documentation technique et assurer la reproductibilité des traitements.

## 3. Sources de données

Le projet repose sur cinq fichiers CSV :

| Fichier | Description |
|---|---|
| structures.csv | Informations sur les structures sanitaires |
| medicaments.csv | Référentiel des médicaments |
| patients.csv | Informations fictives sur les patients |
| approvisionnements.csv | Opérations d'approvisionnement |
| dispensations.csv | Opérations de dispensation |

La période couverte par les opérations analysées s'étend de janvier à juin 2025.

## 4. Architecture de l'entrepôt

L'entrepôt est organisé autour de deux tables de faits et de cinq dimensions.

### Tables de dimensions

- dim_date
- dim_structure
- dim_medicament
- dim_patient
- dim_fournisseur

### Tables de faits

**fact_dispensation**

Contient les opérations de dispensation, les quantités, les prix unitaires et les montants totaux.

**fact_approvisionnement**

Contient les opérations d'approvisionnement, les quantités reçues, les coûts unitaires et les montants correspondants.

Les dimensions date, structure et médicament sont partagées entre les deux tables de faits.

## 5. Processus ETL

Le processus ETL comprend trois grandes phases.

### Extraction

Chargement des cinq fichiers CSV dans l'environnement Python.

### Transformation

- Exploration des données.
- Détection et suppression des doublons exacts.
- Traitement des valeurs manquantes.
- Imputation du prix unitaire manquant pour la dispensation D012, à partir du prix de référence du médicament M002.
- Identification des dispensations annulées.
- Vérification de l'intégrité référentielle.
- Création des dimensions et des tables de faits.
- Génération des clés de substitution.

### Chargement

Les tables dimensionnelles et les tables de faits sont intégrées dans une base de données DuckDB.

## 6. Qualité des données

Les principales anomalies identifiées et les traitements appliqués sont documentés dans le fichier `outputs/journal_qualite.csv`.

Les traitements comprennent notamment :

- Suppression d'un doublon exact dans les approvisionnements.
- Suppression d'un doublon exact dans les dispensations.
- Imputation d'un prix unitaire manquant.
- Exclusion des dispensations annulées de la table de faits.
- Conservation des approvisionnements partiels avec documentation de leur statut.

Les contrôles finaux ont confirmé l'absence de clés étrangères orphelines dans les deux tables de faits.

## 7. Analyses OLAP réalisées

Trois analyses multidimensionnelles ont été réalisées.

### Analyse 1 : évolution mensuelle des dispensations

Indicateurs :
- Nombre de dispensations.
- Quantités dispensées.
- Montants financiers.

Résultats principaux :
- Quantité totale dispensée : 236 unités.
- Nombre d'opérations : 19.
- Mois présentant le volume maximal : avril 2025, avec 57 unités.

### Analyse 2 : analyse des dispensations par médicament

Indicateurs :
- Nombre de dispensations par médicament.
- Quantités totales.
- Montants financiers.

Résultats principaux :
- Médicament présentant le volume le plus élevé : Metformine 500 mg, avec 90 unités.
- Médicament présentant la valeur financière la plus élevée : Insuline NPH, avec 7 000 unités monétaires.

### Analyse 3 : analyse par structure sanitaire

Indicateurs :
- Nombre de dispensations par structure.
- Quantités dispensées.
- Montants financiers.
- Répartition géographique.

Résultats principaux :
- Structure présentant le volume le plus élevé : Centre Hospitalier Koulouba, avec 85 unités.
- Structure présentant le montant financier le plus élevé : CMU de Bobo, avec 9 090 unités monétaires.

Ces résultats sont exclusivement descriptifs et ne constituent pas des conclusions cliniques ou des évaluations de performance sanitaire.

## 8. Technologies utilisées

- Python : exploration et transformation des données.
- Pandas : manipulation des données.
- NumPy : opérations numériques.
- DuckDB : stockage et interrogation SQL de l'entrepôt.
- Matplotlib : visualisation des résultats.
- Jupyter Notebook : environnement d'analyse et de documentation.
- Git et GitHub : gestion de versions et partage du projet.

## 9. Structure du projet

```text
Projet_2DSS2304/
│
├── donnees_projet/
│   ├── structures.csv
│   ├── medicaments.csv
│   ├── patients.csv
│   ├── approvisionnements.csv
│   └── dispensations.csv
│
├── notebooks/
│   └── projet_entrepot_sante.ipynb
│
├── outputs/
│   └── journal_qualite.csv
│
├── src/
│   └── etl.py
│
├── entrepot_sante.duckdb
├── requirements.txt
├── README.md
└── .gitignore
```

## 10. Installation et exécution

### Prérequis

- Python 3.10 ou version ultérieure.
- Visual Studio Code ou Jupyter Notebook.

### Installation

Créer un environnement virtuel :

```bash
python -m venv .venv
```

Activer l'environnement sous Windows :

```powershell
.\.venv\Scripts\Activate.ps1
```

Installer les dépendances :

```bash
pip install -r requirements.txt
```

Lancer Jupyter Notebook :

```bash
jupyter notebook
```

Ouvrir ensuite le notebook `notebooks/projet_entrepot_sante.ipynb` et exécuter les cellules dans l'ordre.

Les fichiers CSV doivent être disponibles dans le dossier `donnees_projet/`.

## 11. Limites du projet

- Les données utilisées sont fictives et ne permettent aucune généralisation à des situations sanitaires réelles.
- La période d'observation est limitée au premier semestre 2025.
- L'approvisionnement A007 est partiel, mais la quantité initialement commandée n'est pas disponible.
- Les analyses OLAP sont descriptives et ne permettent pas d'établir de relations causales.

## 12. Conclusion

Ce projet a permis de mettre en œuvre une chaîne décisionnelle complète, depuis l'exploration et le nettoyage des données jusqu'à la construction d'un entrepôt multidimensionnel et à la réalisation d'analyses OLAP.

L'utilisation de Python et DuckDB a permis de structurer les données, d'assurer leur cohérence référentielle et de produire des indicateurs décisionnels reproductibles.

Le travail constitue une application pédagogique des concepts d'entrepôts de données, de processus ETL et d'analyse multidimensionnelle dans le domaine de la santé.

---

**Projet académique : 2DSS2304 — Entrepôts, ETL, OLAP et fouille de données de santé.**