# **Quelle est la différence entre une base de données et un entrepôt de données ?** <a href="../"><img src="../../assets/icons/bi.png" alt="Business intelligence" align="right" height="64px"></a>
Bien que les deux stockent des données, ils répondent à des finalités différentes.

La **base de données (BDD)** stocke et gère de manière structurée les données <!-- les transactions courantes --> pour les applications opérationnelles quotidiennes d’une organisation (systèmes [OLTP](oltp)), et permet un accès rapide à des transactions spécifiques notamment grâce aux technologies d’indexation. Elle est conçue pour le traitement transactionnel en temps réel, les mises à jour fréquentes et les requêtes unitaires.  
Une BDD est généralement normalisée, ce qui signifie qu’il existe une copie unique de chaque donnée afin d’éviter la redondance.  
Elle est ainsi optimisée pour les opérations rapides de lecture et d’écriture.

Le **Data Warehouse** (entrepôt de données) collecte, consolide, organise et analyse d’immenses quantités de données émanant de différentes sources. Il est conçu pour l’analyse décisionnelle et le reporting, permettant aux utilisateurs de prendre des décisions basées sur des connaissances (*insights*) métier à partir de données historiques, à l’aide de technologies comme l’[OLAP](olap) et ses déclinaisons (notamment *in-memory*).  
Le *Data Warehouse* stocke couramment différentes versions historisées des mêmes données (dénormalisation contrôlée).  
Contrairement à la BDD transactionnelle, il est optimisé pour traiter des requêtes analytiques complexes et agrégées sur de grands volumes de lecture.
### Synthèse comparative
Critère | Base de données (BDD) | Entrepôt de données (*Data Warehouse*)
---|---|---
**Usage principal** | Opérations quotidiennes et temps réel ([OLTP](oltp)) | Analyse décisionnelle et reporting sur le long terme ([OLAP](olap))
**Modélisation** | Fortement normalisée (élimination des doublons) | Dénormalisée (schéma en étoile ou en flocon)
**Profondeur des données** | Données actuelles et courantes | Données historiques consolidées sur plusieurs années
**Opérations privilégiées** | Lectures et écritures unitaires très fréquentes | Lectures massives et requêtes d’agrégation complexes

_**⟹ Une base de données sert à faire fonctionner l’activité opérationnelle au quotidien, tandis qu’un Data Warehouse sert à analyser cette activité dans la durée pour guider la stratégie.**_
___
> **Source**  
> [Qu’est-ce qu’un Data Warehouse ? – Oracle](https://www.oracle.com/fr/database/data-warehouse-definition/)