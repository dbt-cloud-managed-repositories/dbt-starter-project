# Pipeline dbt

## Objectif
Ce projet dbt transforme les données de population et d'étudiants pour produire une table analytique exploitable.

## Architecture
Le pipeline suit 3 couches :

- staging : préparation des données brutes
- intermediate : enrichissement et consolidation
- marts : table finale métier

## Structure du projet

- `models/staging` : modèles de préparation
- `models/intermediate` : modèles intermédiaires enrichis
- `models/marts` : tables finales
- `models/schema.yml` : descriptions et tests
- `macros` : logique réutilisable
- `seeds` : fichiers de référence
- `snapshots` : historisation
- `target` : artefacts générés par dbt

## Modèles principaux

### Staging
- `stg_etudiant`
- `stg_population_2022`
- `stg_population_2023`
- `stg_population_2024`
- `stg_population_2025`

### Intermediate
- `int_etudiant_enriched`
- `int_population_2022_enriched`
- `int_population_2023_enriched`
- `int_population_2024_enriched`
- `int_population_2025_enriched`
- `int_population_all_years`

### Mart
- `marts_etudiant_population`

## Commandes utiles

```bash
dbt run
dbt test
