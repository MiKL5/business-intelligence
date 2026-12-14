# **Le Data Lake** <a href="../"><img src="../../assets/icons/bi.png" alt="Business intelligence" align="right" height="64px"></a>
James Dixon, ancien directeur technique de Pentaho, en est l’inventeur. Un *Data Lake* (lac de données) est un environnement de stockage à faible coût qui héberge généralement des pétaoctets de données brutes. Contrairement à un entrepôt de données (*Data Warehouse*), un *Data Lake* peut stocker à la fois des données structurées, semi-structurées et non structurées, et ne nécessite pas de schéma prédéfini lors de leur ingestion. C’est une caractéristique connue sous le nom de « schéma en lecture » (*schema-on-read*). Cette flexibilité en matière de stockage est particulièrement essentielle pour les *data scientists*, les ingénieurs en traitement de données (*data engineers*) ainsi que les développeurs ; elle leur permet d’accéder aux données brutes pour des exercices de découverte et des projets de *machine learning*.

Alors que les utilisateurs tirent une forte valeur des *Data Lakes*, certains se retrouvent confrontés au risque de voir leur référentiel devenir un marécage de données (*data swamp*) ou un puits de données (*data puddle*) :
* Un **marécage de données** est le résultat d’un *Data Lake* mal géré, dépourvu de pratiques appropriées en matière de qualité et de gouvernance des données pour fournir des informations pertinentes. En l’absence d’une surveillance rigoureuse, les données contenues dans ces référentiels deviennent inexploitables.
* Les **puits de données**, quant à eux, sont similaires aux marécages de données ; ils n’apportent qu’une faible valeur ajoutée à l’entreprise, et l’origine du problème de données n’est pas claire dans ces cas-là.

La participation conjointe des équipes chargées de la gouvernance et de la science des données permet d’éviter ces écueils.
## **Data Lake ou Data Lakehouse ?**
L’adoption des *Data Lakes* et des entrepôts de données augmente avec la croissance des nouvelles sources de données ; les limites respectives de ces deux référentiels conduisent aujourd’hui à une convergence technologique.  
Un **Data Lakehouse** associe ainsi les avantages économiques et la flexibilité d’un *Data Lake* aux capacités de structuration, de transactions ACID et de gestion des données d’un entrepôt de données.
## **L’architecture du Data Lake**
Un *Data Lake* est historiquement associé à _Apache Hadoop_, un logiciel open source permettant un traitement distribué fiable et peu coûteux pour le stockage de données volumineuses.  
Les organisations adoptent désormais rapidement des environnements cloud, car ils offrent une plus grande flexibilité aux utilisateurs finaux. Contrairement aux déploiements sur site (*on-premise*), les fournisseurs de stockage dans le cloud permettent de dimensionner de larges clusters à la demande, en ne payant que pour les ressources consommées. Ainsi, si une puissance de calcul supplémentaire est requise pour exécuter un traitement en quelques heures plutôt qu’en plusieurs jours, il est possible de provisionner temporairement des nœuds de calcul additionnels.  
Au sein de l’écosystème Hadoop, le système de fichiers distribués (**HDFS**) stocke et réplique les données sur plusieurs serveurs, tandis que **YARN** (*Yet Another Resource Negotiator*) orchestre l’allocation des ressources sur ces nœuds. Il est ensuite possible d’utiliser **Apache Spark** pour effectuer le traitement distribué en mémoire, offrant aux utilisateurs avancés des interfaces en Python, R et Spark SQL.  
Le volume de données augmentant à un rythme exponentiel, les *Data Lakes* constituent un composant essentiel du pipeline de données moderne.
## **Les avantages d’un Data Lake**
* **Une plus grande flexibilité**  
  Il ingère à la fois des ensembles de données structurés, semi-structurés et non structurés, ce qui le rend idéal pour les projets d’analyse avancée et de *machine learning*.
* **La maîtrise des coûts**  
  Ne nécessitant pas autant de modélisation initiale avant l’ingestion (définition préalable du schéma et des transformations), il mobilise moins de ressources humaines en amont. En outre, les coûts réels de stockage sont inférieurs à ceux d’autres référentiels comme les *Data Warehouses*, permettant d’optimiser les budgets dédiés à la gestion des données.
* **L’évolutivité**  
  La mise à disposition en libre-service et la capacité de stockage quasi illimitée rendent les *Data Lakes* hautement évolutifs. Ils offrent également aux équipes un bac à sable pour développer des [POC](poc) réussis : une fois qu’un cas d’usage a démontré sa valeur à petite échelle, il devient plus simple d’industrialiser ce flux à grande échelle grâce à l’automatisation.
* **La réduction des silos de données**  
  Des soins de santé à la chaîne d’approvisionnement, les entreprises de tous secteurs sont confrontées à des [silos de données](dataSilo) internes. Étant donné que les *Data Lakes* centralisent des données brutes issues de différentes fonctions métiers, ce cloisonnement s’estompe puisqu’un jeu de données n’est plus réservé à un seul service.
* **L’amélioration de l’expérience client**  
  Bien que cet avantage ne soit pas immédiatement perceptible, une démonstration de faisabilité réussie permet d’enrichir l’expérience globale de l’utilisateur en aidant les équipes à mieux comprendre et personnaliser le parcours client grâce à des analyses croisées plus fines.
## **Ses défis**
Malgré ces atouts, les *Data Lakes* soulèvent plusieurs enjeux majeurs :
* **Les performances**  
  À mesure que le volume de données ingérées augmente, les performances de requête peuvent baisser, étant intrinsèquement plus lentes sur des fichiers bruts que sur des systèmes analytiques indexés et optimisés.
* **La gouvernance**  
  La capacité d’un *Data Lake* à absorber des sources hétérogènes impose une gouvernance solide pour maintenir sa valeur. Les données doivent être étiquetées et documentées avec des métadonnées pertinentes afin d’éviter les marécages de données, et ces informations doivent rester accessibles via un catalogue de données (*Data Catalog*) permettant un usage en libre-service aux profils moins techniques, comme les analystes métiers.  
  Enfin, des mesures strictes doivent être mises en place pour respecter les normes réglementaires et la protection de la vie privée (contrôles d’accès granulaires, chiffrement, anonymisation…).
___
> **Source**  
> [Qu’est-ce qu’un lac de données (Data Lake) ? – IBM](https://www.ibm.com/fr-fr/topics/data-lake)