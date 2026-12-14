# **Qu’est-ce que l’ETL (Extract, Transform, Load)** <a href="../"><img src="../../assets/icons/bi.png" alt="Business intelligence" align="right" height="64px"></a>

L’**ETL** (*Extract, Transform, Load*) est un processus automatisé qui combine les données brutes de plusieurs sources, en extrait l’information nécessaire à l’analyse, la transforme selon un ensemble de règles opérationnelles (nettoyage, normalisation, structuration) et la charge dans un [Data Warehouse](dataWarehouse). Ces données peuvent ensuite être exploitées pour l’[analytique des données](dataAnalytics) et le [machine learning](https://github.com/MiKL5/artificialIntelligence/blob/master/docs/machineLearning/definition). L’ETL agrège et résume généralement les données afin de réduire leur volume et d’améliorer les performances pour des analyses ciblées.

Il est nécessaire de charger régulièrement le *Data Warehouse* afin de soutenir l’analyse décisionnelle : les données d’un ou plusieurs systèmes opérationnels sont extraites puis copiées dans cet entrepôt. Le principal défi consiste à intégrer, réorganiser et consolider de grands volumes de données hétérogènes afin de fournir une base d’information unifiée pour la [Business Intelligence](https://github.com/MiKL5/artificialIntelligence/blob/master/docs/other/bi).

Bien que l’acronyme ETL suggère trois étapes strictement séquentielles, il désigne un flux continu qui inclut également une phase intermédiaire de **transport** entre les systèmes sources et la cible.
## **L’extraction des données**
La première étape consiste à identifier et prélever les données depuis de multiples sources (fichiers plats, feuilles de calcul, systèmes de gestion de bases de données, applications métiers, API…). Comme il n’est pas toujours possible d’isoler à l’avance le sous-ensemble exact utile à l’analyse, on extrait souvent un périmètre plus large afin de couvrir l’ensemble des besoins.

Selon les capacités du système source (ressources matérielles et système d’exploitation), certaines pré-transformations peuvent avoir lieu dès cette phase. Le volume extrait varie de quelques centaines de kilo-octets à plusieurs giga-octets selon le contexte métier, tout comme la fréquence d’extraction (de quelques jours ou heures jusqu’au quasi temps réel).
## **Le transport des données**
Une fois extraites, les données doivent être acheminées physiquement vers le système cible ou vers une zone intermédiaire (*staging area*) en vue de leur traitement. Selon le protocole de transfert retenu, certaines opérations de filtrage ou de formatage peuvent également s’exécuter durant ce transit.
## **La transformation des données**
Les données acheminées sont ensuite converties dans le format attendu par le modèle cible. Cette étape regroupe des opérations essentielles telles que le nettoyage (suppression des doublons et valeurs aberrantes), la standardisation, l’assemblage (jointures entre sources) et la validation de la qualité des données.
## **Le chargement des données**
La dernière étape consiste à écrire les données transformées dans la cible finale (base de données analytique ou *Data Warehouse*). Il existe deux stratégies principales de chargement :

Chargement complet (*Full Load*) | Chargement incrémental (*Incremental Load*)
---|---
Implique un déversement intégral des données, généralement effectué lors de l’initialisation initiale d’une source dans l’entrepôt. | S’exécute à intervalles réguliers en ne transférant que les données nouvelles ou modifiées, soit en flux continu (*streaming*, adapté aux petits volumes), soit par lots (*batch*, adapté aux grands volumes).

Les équipes de BI interrogent ensuite ces données consolidées pour alimenter les tableaux de bord décisionnels ou entraîner des modèles de *Machine Learning*. Si les agrégations [OLAP](olap) générées ne permettent pas de répondre à un nouveau besoin analytique, le pipeline doit être ajusté avec de nouvelles règles de transformation.

⟹ L’ETL constitue la colonne vertébrale de tout système décisionnel, garantissant que des données hétérogènes deviennent fiables, structurées et exploitables pour la prise de décision.
___
> **Source**  
> [Qu’est-ce que le processus ETL – Oracle](https://www.oracle.com/fr/database/processus-etl-definition/)