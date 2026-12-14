# **Les types d’entrepôts de données** <a href="../"><img src="../../assets/icons/bi.png" alt="Business intelligence" align="right" height="64px"></a>
1. **Le Data Warehouse d’entreprise (EDW)**  
   Un *Data Warehouse* d’entreprise est une vaste base de données centralisée intégrant des données de l’ensemble de l’organisation, conçue pour répondre aux besoins analytiques globaux de toute l’entreprise.
2. **Le Data Mart**  
   Un *Data Mart* est une version plus restreinte et ciblée d’un *Data Warehouse*. Il répond aux besoins spécifiques d’un département ou d’une unité métier particulière (finance, marketing, ventes). Il peut être indépendant ou extrait directement d’un *Data Warehouse* d’entreprise.
3. **L’Operational Data Store (ODS)**  
   L’ODS est une base de données conçue pour centraliser les transactions et opérations courantes de l’entreprise à court terme. Servant souvent de zone tampon vers le *Data Warehouse*, il est utilisé pour le reporting opérationnel en temps réel.
4. **Le Cloud Data Warehouse**  
   Ces entrepôts de données sont hébergés et gérés dans le cloud, offrant une forte évolutivité (*scalability*), de la flexibilité et une maintenance simplifiée (ex. : *Amazon Redshift*, *Google BigQuery*, *Snowflake* et *Microsoft Azure Synapse Analytics*).
   <!--<div align="center"><a href="#"><img src="../../assets/cloud2.jpg" alt="Cloud"></a></div>-->
5. **Le Virtual Data Warehouse**  
   Un *Data Warehouse* virtuel ne stocke pas les données physiquement. S’appuyant sur des techniques de virtualisation pour fédérer des sources variées en temps réel, il permet l’interrogation et l’analyse sans duplication des données.
6. **Le Data Lake**  
   Techniquement distinct, un *Data Lake* est souvent associé aux *Data Warehouses*. Conçu pour stocker de grands volumes de données brutes dans leur format natif, il permet une exploration flexible et l’exploitation de données variées (structurées, semi-structurées et non structurées).
   <!--<div align="center"><a href="#"><img src="../../assets/cloud.jpg" alt="Cloud"></a></div>-->
7. **Le Data Vault**  
   Le *Data Vault* est une méthodologie de modélisation agile et évolutive dédiée à la conception d’entrepôts de données d’entreprise. Elle repose sur une architecture articulée autour de trois entités — les *Hubs* (clés métier), les *Links* (relations) et les *Satellites* (attributs descriptifs et historiques) — afin de faciliter la traçabilité et l’intégration de nouvelles sources sans refonte majeure.
   <!--<div align="center"><a href="#"><img src="../../assets/vaultCloud.jpg" alt="Cloud"></a><br><br></div>-->

_**⟹ Chaque architecture répond à des contraintes spécifiques : le choix dépend généralement de la volumétrie des données, de la fréquence de rafraîchissement attendue (batch vs temps réel) et de la maturité analytique de l’organisation.**_