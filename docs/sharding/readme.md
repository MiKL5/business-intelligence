# **Le sharding (partitionnement)** <a href="../"><img src="../../assets/icons/bi.png" alt="Business intelligence" align="right" height="64"></a>

Apparu bien avant la blockchain, le sharding est un concept issu du monde des bases de données traditionnelles consistant à fragmenter (partitionner) et à distribuer une volumineuse base de données en jeux de données (*datasets*) de taille réduite afin d’accélérer leur traitement, de faciliter leur gestion, ou les deux à la fois.  

Quel que soit le critère de partitionnement retenu, toute requête ne nécessitant l’accès qu’à une fraction des données s’exécute plus rapidement, car le volume à analyser est réduit. Le débit transactionnel est ainsi optimisé et les ressources de stockage et de calcul sont réparties sur l’ensemble du réseau.

## **Le sharding horizontal**
Chaque nouvelle table conserve le même schéma, et un sous-ensemble distinct de lignes.  
Cette approche repose sur l’ajout de machines à une infrastructure existante (_scale-out_) afin de répartir la charge, d’augmenter la vélocité de traitement et de supporter un trafic plus élevé. Elle est particulièrement efficace lorsque les requêtes ciblent un sous-ensemble de lignes fréquemment regroupées (e.g. par zone géographique ou plage temporelle).
## **Le sharding vertical**
Le schéma de chaque nouvelle table est un sous-ensemble fidèle des colonnes de la table d’origine.  
C'est efficace lorsque les requêtes ne sollicitent qu’un sous-ensemble précis d’attributs (colonnes) plutôt que l’enregistrement complet.

<div align="center">
  <img src="../../assets/illustrations/sharding.jpg" alt="Les types de sharding" width="75%">
</div>

## **Les avantages et inconvénients du sharding**

Avantages | Inconvénients
---|---
Dépasser les limites matérielles d’une seule machine en répartissant les données sur plusieurs serveurs. | Une mauvaise implémentation risque d’engendrer une perte de données irrécupérable.
Accélérer les performances grâce au traitement parallèle d’un volume supérieur de requêtes par seconde. | Risque de déséquilibre entre les partitions (*hotspots*), ralentissant le traitement global.
Réduire l’impact d’une panne matérielle isolée en distribuant les données sur plusieurs nœuds. | La multiplication des serveurs élargit la surface d’attaque et complexifie la sécurité.
Réduire les coûts matériels en privilégiant plusieurs serveurs standards plutôt qu’un serveur unique surdimensionné. | Complexifie l’administration, les sauvegardes et les requêtes multi-partitions (jointures distribuées).

## **Les prérequis**
L’accès à l’ensemble des données distribuées a lieu avec une clé de partitionnement appelée **Shard Key**. Lors de la phase de conception, une série de transformations du sous-modèle de données doit être mise en œuvre selon trois règles strictes :
* Chaque table d’une base de données partitionnée doit posséder une colonne correspondant à la *shard key*.
* Toutes les partitions doivent garantir leur unicité (aucun chevauchement non maîtrisé des données).
* Toute jointure entre tables partitionnées doit impérativement s’appuyer sur la même clé de partition.

## **Conclusion**
En partitionnant intelligemment les données, le sharding offre un gain significatif de vélocité, de résilience et d’optimisation des coûts, si on respecte un processus d’implémentation rigoureux.  
Cette architecture est largement utilisée dans les réseaux blockchain ainsi que par les géants du Web (Google, Wikipédia, Amazon, Meta, LinkedIn, etc.) pour absorber des volumes massifs de données.
___
> **Sources**  
> [Qu’est-ce que le sharding ? – Bitpanda Academy](https://www.bitpanda.com/academy/fr/lecons/quest-ce-que-le-sharding/) &nbsp; · &nbsp; [Sharding : définition et avantages – Le Big Data](https://www.lebigdata.fr/sharding-definition-avantage) &nbsp; · &nbsp; [Sharding : définition – DataScientest](https://datascientest.com/sharding-definition)