# **La différence entre OLTP et OLAP** <a href="../"><img src="../../assets/icons/bi.png" alt="Business intelligence" align="right" height="64px"></a>
Apparemment analogues, ces deux concepts désignent des systèmes de traitement de données en ligne qui divergent considérablement dans leur architecture et leur finalité.

L’**OLTP** (*Online Transaction Processing*) permet l’exécution en temps réel d’un grand nombre de transactions par de nombreux utilisateurs, contrairement à l’**OLAP** (*Online Analytical Processing*), qui consiste généralement à interroger ces transactions (appelées enregistrements) dans une base de données à des fins analytiques. L’OLAP aide les organisations à extraire des informations à partir de leurs données transactionnelles afin de prendre des décisions plus éclairées.

OLTP | OLAP
---|---
Permet l’exécution en temps réel d’un nombre élevé de transactions par de nombreux utilisateurs. | Interroge généralement de nombreux enregistrements (voire l’ensemble de la base) à des fins analytiques.
Offre une latence extrêmement courte (temps de réponse immédiat). | Tolère une latence beaucoup plus élevée que l’OLTP.
Modifie fréquemment de petites quantités de données et nécessite généralement un équilibre entre opérations de lecture et d’écriture. | Ne modifie pas les données en place ; les [*workloads*](workload) sollicitent majoritairement les ressources en lecture.
Indexe les données (architecture orientée lignes) pour réduire la latence des transactions. | Stocke les données en colonnes pour accélérer l’agrégation sur un grand volume d’enregistrements.
Requiert des sauvegardes fréquentes ou continues pour garantir l’intégrité transactionnelle. | Nécessite des sauvegardes beaucoup moins fréquentes.
Demande relativement peu d’espace de stockage (données opérationnelles récentes). | Requiert d’importants espaces de stockage pour conserver de grands volumes de données historiques.
Exécute généralement des requêtes simples portant sur un ou quelques enregistrements. | Exécute des requêtes complexes et multidimensionnelles sur un grand nombre d’enregistrements.

En résumé, l’**OLTP** est un système opérationnel de modification de données en ligne, tandis que l’**OLAP** est un système analytique multidimensionnel et historique permettant d’exploiter des données volumineuses. L’OLAP consolide généralement les données capturées par un, voire plusieurs, systèmes OLTP.
___
> **Source**  
> [Qu’est-ce que l’OLTP ? – Oracle](https://www.oracle.com/fr/database/what-is-oltp/)