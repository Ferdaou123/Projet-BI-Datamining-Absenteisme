# Projet BI & Data Mining — Gestion de l'absentéisme

Chaîne décisionnelle complète, de la base opérationnelle `AbsenceDB` à l'entrepôt de données `AbsenceDW`, au cube OLAP, au tableau de bord et à la classification K-Means.

> Projet réalisé dans le cadre du module **Informatique Décisionnelle** (Ingénierie Informatique et Systèmes Embarqués, S1, 2026–2027).
> Les données sont **fictives** (15 employés, 79 demandes d'absence).

## Objectif

Une entreprise de 15 employés répartis en 5 services enregistre ses demandes d'absence dans une base opérationnelle. Le projet construit une solution décisionnelle pour analyser l'absentéisme par employé, service, catégorie et période.

Indicateur central :

```
Taux d'absentéisme (%) = Nombre total de jours d'absence / Nombre total de jours de travail théoriques × 100
```

avec 220 jours de travail par an et par employé. Le taux est un **ratio non additif** : il est recalculé dans chaque contexte (MDX, DAX), jamais sommé.

## Architecture

```
AbsenceDB ──(Talend ETL)──> AbsenceDW ──┬─> Cube SSAS (MDX)
 (source)                  (schéma       ├─> Tableau de bord Power BI (DAX)
                            en étoile)   └─> Weka (K-Means)
```

**Schéma en étoile (R-OLAP)**

| Table | Rôle | Lignes |
|---|---|---|
| `Dim_Employe` | employé, service, ville, région, pays | 15 |
| `Dim_Absence` | demande, statut, catégorie, dates | 79 |
| `Dim_Temps` | date de début, mois, trimestre, année | 72 |
| `Fait_Absence` | `NB_JOUR`, `TAUX_ABSENTEISME`, `NB_DEMANDE` | 75 |

La table de faits ne contient que les **demandes acceptées**.

## Outils

- SQL Server (SQLEXPRESS) et SSMS
- Talend Open Studio for Data Integration 8.0.1
- Visual Studio 2022 + SQL Server Analysis Services (multidimensionnel)
- Power BI Desktop
- Weka 3.8.7

## Contenu du dépôt

```
1_SQL/          Scripts AbsenceDB_source.sql et AbsenceDW.sql
2_Talend/       Projet Talend exporté (4 jobs et connexions)
3_Cube_SSAS/    Projet Visual Studio AbsenceCube
4_PowerBI/      Dashboard_Absenteisme_projetBI.pbix
5_Weka/         employes_taux.csv (entrée) et employes_clusters.arff (résultat)
Rapport/        Rapport complet du projet (PDF)
```

## Réalisation

### 1. Entrepôt (SQL Server)
Création de `AbsenceDW` : trois dimensions avec clés de substitution (`SK_Employe`, `SK_Absence` en `IDENTITY`, `SK_Temps` = date de début) et une table de faits dont la clé primaire est formée des trois clés étrangères.

### 2. ETL (Talend)
Quatre jobs, un par table : `jDim_Employe`, `jDim_Absence`, `jDim_Temps`, `jFait_Absence`. Les jobs utilisent des `tMap` avec lookups (Inner Join). `jFait_Absence` remplace les clés de la source par les clés de substitution des dimensions.
Ordre d'exécution : vider les faits, charger les trois dimensions, puis charger les faits.

### 3. Cube OLAP (SSAS)
Source de données, vue de source de données, cube `AbsenceCube`, hiérarchies (Géographie, Calendrier, Catégorie → Demande) et mesure calculée :

```mdx
[Taux Absentéisme] =
  [Measures].[NB JOUR] /
  ( Count(Existing [Dim Employe].[SK Employe].[SK Employe].Members) * 220
    * Count(Existing [Dim Temps].[Année].[Année].Members) )
```

### 4. Tableau de bord (Power BI)
Connexion en mode Import, relations un-à-plusieurs, mesures DAX (`Jours Absence`, `Nb Demandes`, `Nb Employés`, `Taux Absentéisme`), deux pages : « Tableau de bord » et « Détail employés ».

### 5. Data mining (Weka)
`SimpleKMeans` avec k = 3 sur le taux d'absentéisme de chaque employé, avec initialisation *Farthest First*.

## Résultats

| Indicateur | Valeur |
|---|---|
| Jours d'absence (2024 + 2025) | **554** (283 + 271) |
| Taux global | **8,39 %** (2024 : 8,58 %, 2025 : 8,21 %) |
| Catégorie principale | Maladie : 305 jours (55,05 %) |
| Service le plus touché | Production (10,80 %) |

**Classification K-Means (k = 3)** : trois groupes de 5 employés, de centres 1,68 % (faible), 6,95 % (modéré) et 16,54 % (élevé). Le groupe « élevé » concentre **364 jours sur 554 (65,7 %)**.

Les mêmes totaux (554, 283, 271, 8,39 %) sont retrouvés dans la source, l'entrepôt, le cube et Power BI.

## Reproduire le projet

1. Exécuter `1_SQL/AbsenceDB_source.sql` pour créer la base source, puis créer `AbsenceDW` avec `AbsenceDW.sql`.
2. Importer le projet Talend (*Fichier → Import Items*), adapter les deux connexions à votre serveur, puis exécuter les jobs dans l'ordre indiqué.
3. Ouvrir `AbsenceCube` dans Visual Studio, adapter la source de données et le serveur de déploiement, puis déployer.
4. Ouvrir le fichier `.pbix` et mettre à jour la source (serveur et base `AbsenceDW`).
5. Ouvrir `employes_taux.csv` dans Weka et lancer `SimpleKMeans` (`numClusters = 3`, `seed = 10`, initialisation *Farthest First*, attributs textuels ignorés).

> **Sécurité** : les identifiants et noms de serveur du projet d'origine ont été retirés. Renseignez les vôtres lors de la configuration, et ne publiez jamais de mot de passe.

## Auteur

Assaadi Ferdaous
