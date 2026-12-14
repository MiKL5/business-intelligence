# **La modélisation dimensionnelle** <a href="../"><img src="../../assets/icons/bi.png" alt="Business intelligence" align="right" height="64px"></a>
La **modélisation dimensionnelle** est une technique de conception de bases de données optimisée pour l’interrogation analytique, le reporting et les systèmes [OLAP](../olap) au sein d’un [Data Warehouse](../dataWarehouse) ou d’un [Data Mart](../dataMart). Formalisée par Ralph Kimball, elle organise les données autour des processus métier afin d’offrir des temps de réponse rapides sur des requêtes agrégées complexes et une lecture intuitive pour les utilisateurs finaux.
## **Les composants fondamentaux**
Contrairement à la modélisation relationnelle normalisée (3NF) utilisée dans les bases transactionnelles ([OLTP](../oltp)), la modélisation dimensionnelle dénormalise volontairement les données autour de deux types de tables :
* **La table de faits (*Fact Table*) :**  
  Table centrale qui enregistre les événements ou mesures quantitatives d’un processus métier (ex. : montant des ventes, quantité commandée, durée d’appel). Elle contient principalement des **métriques numériques additives** et des **clés étrangères** pointant vers les tables de dimensions.
* **Les tables de dimensions (*Dimension Tables*) :**  
  Tables périphériques qui fournissent le **contexte descriptif** des faits (qui, quoi, où, quand). Elles contiennent des attributs textuels riches utilisés pour filtrer, regrouper et étiqueter les analyses (ex. : `Dim_Client`, `Dim_Produit`, `Dim_Temps`, `Dim_Géographie`).
## **Les schémas architecturaux principaux**
### **1. Le schéma en étoile (*Star Schema*)**
Une table de faits centrale est reliée directement à plusieurs tables de dimensions dénormalisées. Chaque dimension est autonome et ne possède pas de sous-tables.
* **Avantages :** Requêtes SQL ou DAX plus simples (nombre minimal de jointures), performances de lecture optimales dans des outils comme Power BI.
* **Inconvénient :** Redondance contrôlée des attributs au sein des tables de dimensions.
### **2. Le schéma en flocon (*Snowflake Schema*)**
Extension du schéma en étoile dans laquelle certaines tables de dimensions sont normalisées et décomposées en plusieurs sous-tables hiérarchiques (ex. : `Dim_Produit` reliée à `Dim_SousCatégorie`, elle-même reliée à `Dim_Catégorie`).
* **Avantages :** Réduction de l’espace de stockage et élimination de la redondance des attributs hiérarchiques.
* **Inconvénient :** Multiplication des jointures, ce qui alourdit la lisibilité du modèle et peut dégrader les performances des requêtes analytiques.
### **3. Le schéma en constellation (*Fact Constellation* / *Galaxy Schema*)**
Plusieurs tables de faits partagent des tables de dimensions communes, dites **dimensions conformes** (*Conformed Dimensions*), permettant de croiser différents processus métier (ex. : `Fait_Ventes` et `Fait_Stocks` partageant `Dim_Produit` et `Dim_Temps`).
### Comparatif : Schéma en étoile vs Schéma en flocon
Critère | Schéma en étoile (*Star Schema*) | Schéma en flocon (*Snowflake Schema*)
---|---|---
**Normalisation des dimensions** | Dénormalisée (1 table par dimension) | Normalisée (hiérarchies éclatées en plusieurs tables)
**Complexité des jointures** | Faible (jointures directes entre faits et dimensions) | Élevée (jointures en cascade sur les dimensions)
**Performance de requête** | Très rapide (idéal pour Power BI et cubes OLAP) | Plus lente en raison des jointures supplémentaires
**Maintenance et stockage** | Légère redondance des données descriptives | Stockage optimisé, maintenance plus rigide

_**⟹ La modélisation dimensionnelle — et en particulier le schéma en étoile — constitue le socle incontournable de tout modèle sémantique décisionnel performant, garantissant lisibilité métier et rapidité d’exécution.**_
___
> **Sources**  
> [Qu’est-ce qu’un entrepôt de données ? (Schémas en étoile, flocon et constellation) – IBM](https://www.ibm.com/fr-fr/think/topics/data-warehouse) &nbsp; · &nbsp; [Découvrez le schéma en étoile et son importance pour Power BI – Microsoft Learn](https://learn.microsoft.com/fr-fr/power-bi/guidance/star-schema) &nbsp; · &nbsp; [Étoile (modèle de données) – Wikipédia](https://fr.wikipedia.org/wiki/%C3%89toile_(mod%C3%A8le_de_donn%C3%A9es))