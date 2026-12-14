# **L’ELT (Extract, Load, Transform)** <a href="../"><img src="../../assets/icons/bi.png" alt="Business intelligence" align="right" height="64px"></a>
L’**ELT** (*Extract, Load, Transform*) est un paradigme moderne d’intégration de données qui inverse les deux dernières étapes du processus traditionnel [ETL](../etl). Au lieu de nettoyer et structurer les données sur un serveur intermédiaire avant leur stockage, l’ELT consiste à **extraire** les données brutes des systèmes sources, à les **charger** immédiatement telles quelles dans un entrepôt de données cloud ou un [Data Lake](../dataLake), puis à exécuter les **transformations** directement au sein de la plateforme cible.
-
## **Les trois étapes du flux ELT**
1. **L’extraction (*Extract*) :**  
   Les données brutes (structurées, semi-structurées en JSON/Parquet ou non structurées) sont collectées depuis les bases opérationnelles, les API SaaS ou les flux d’événements via des connecteurs spécialisés ou des mécanismes de *Change Data Capture* (CDC).
2. **Le chargement (*Load*) :**  
   Les données extraites sont répliquées directement et sans altération préalable dans le référentiel cloud cible (*Snowflake*, *Google BigQuery*, *Amazon Redshift*, *Databricks* ou *Microsoft Fabric*), garantissant une ingestion rapide et la conservation de l’historique brut.
3. **La transformation (*Transform*) :**  
   Les opérations de nettoyage, de jointure, d’agrégation et de modélisation métier sont exécutées directement dans le moteur de calcul du *Data Warehouse* ou du *Data Lakehouse* à l’aide de requêtes SQL massivement parallèles (souvent orchestrées avec des outils comme *dbt*).
## **Pourquoi l’ELT s’est-il imposé avec le Cloud ?**
L’essor de l’ELT repose sur la **séparation du stockage et du calcul (*compute*)** offerte par les architectures cloud modernes :
* Le stockage objet à faible coût permet d’absorber des pétaoctets de données brutes sans modélisation préalable contraignante.
* La puissance de calcul élastique (MPP – *Massively Parallel Processing*) permet de transformer d’immenses volumes de données en quelques secondes à la demande, sans nécessiter de serveur ETL dédié.
### Comparatif : ETL vs ELT
Critère | ETL (*Extract, Transform, Load*) | ELT (*Extract, Load, Transform*)
---|---|---
**Lieu de transformation** | Serveur intermédiaire dédié (*staging*) avant le chargement | Directement au sein du *Data Warehouse* ou *Data Lakehouse* cible
**Vitesse d’ingestion** | Plus lente (attente de la fin des transformations avant écriture) | Très rapide (chargement brut quasi immédiat)
**Types de données** | Principalement données structurées et relationnelles | Données structurées, semi-structurées (JSON, Avro) et non structurées
**Conservation des données brutes** | Généralement non conservées après transformation | Conservées dans l’entrepôt, permettant de rejouer les transformations à volonté
**Conformité (RGPD / PII)** | Idéal pour masquer ou anonymiser les données sensibles *avant* stockage | Nécessite des politiques strictes de masquage dynamique et de gouvernance dans le cloud

_**⟹ L’ELT tire pleinement parti de l’élasticité des entrepôts de données cloud en découplant l’ingestion rapide des données brutes de leur modélisation analytique.**_
___
> **Sources**  
> [Qu’est-ce que l’ELT (Extraction, chargement, transformation) ? – IBM](https://www.ibm.com/fr-fr/think/topics/elt) &nbsp; · &nbsp; [ELT et ETL : similarités et différences – IBM](https://www.ibm.com/fr-fr/think/topics/elt-vs-etl) &nbsp; · &nbsp; [ETL et ELT : différence entre les approches de traitement des données – AWS](https://aws.amazon.com/fr/compare/the-difference-between-etl-and-elt/)