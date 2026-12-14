# **Quelle est la différence entre un Data Warehouse et un Data Mart ?** <a href="../"><img src="../../assets/icons/bi.png" alt="Business intelligence" align="right" height="64px"></a>
Un [Data Mart](dataMart) est généralement le sous-ensemble d’un [Data Warehouse](dataWarehouse). Tandis que le *Data Warehouse* couvre l’ensemble des domaines de l’entreprise (vision transverse), un *Data Mart* est spécialisé sur un seul thème ou domaine fonctionnel.  
Il est conçu pour accélérer et simplifier l’accès à des données spécifiques. En entreprise, les informations d’un *Data Mart* ciblent un métier précis : par exemple, un *Data Mart* commercial regroupe uniquement les données de ventes, de clients et d’objectifs nécessaires aux équipes commerciales, sans les exposer aux données RH ou logistiques.
-
### Comparatif rapide
Critère | Data Warehouse | Data Mart
---|---|---
**Périmètre** | Global (tous les départements de l’entreprise) | Ciblé (un seul métier ou département : ventes, finance, RH…)
**Sources de données** | Multiples et hétérogènes (ERP, CRM, bases opérationnelles, API) | Alimenté depuis le *Data Warehouse* central (approche *Inmon*) ou directement depuis des sources locales (approche *Kimball*)
**Volumétrie** | Très élevée (historique complet et granulaire) | Modérée (sous-ensemble agrégé et filtré)
**Complexité & Coût** | Déploiement long, architecture lourde | Déploiement rapide, maintenance plus légère

_**⟹ En résumé, le Data Warehouse centralise et unifie la mémoire analytique de toute l’organisation, tandis que le Data Mart en extrait une vue métier agile et performante.**_
___
> **Sources**  
> [Définition d’un Data Warehouse – Oracle (FR)](https://www.oracle.com/fr/database/data-warehouse-definition/) &nbsp; · &nbsp; [Data Warehouse vs Data Mart : quelle est la différence ? – Talend (FR)](https://www.talend.com/fr/resources/data-warehouse-vs-data-mart/) &nbsp; · &nbsp; [Data Warehouse vs. Data Mart: What’s the Difference? – IBM (EN)](https://www.ibm.com/think/topics/data-warehouse-vs-data-mart) &nbsp; · &nbsp; [Inmon vs. Kimball Data Warehouse Architecture – Snowflake (EN)](https://www.snowflake.com/guides/inmon-vs-kimball-data-warehouse-architecture/)