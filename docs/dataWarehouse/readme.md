# **Data Warehouse** <a href="../"><img src="../../assets/icons/bi.png" alt="Business intelligence" align="right" height="64px"></a>

L’entrepôt de données (*Data Warehouse*) est un grand référentiel central conçu pour l’aide à la décision.

Un *Data Warehouse* est une base de données analytique hébergée sur un serveur dans un [Data Center](../dataCenter) ou dans le [Cloud](../cloud). Il recueille des données issues de sources variées et hétérogènes dans le but principal de soutenir l’analyse et de faciliter la prise de décision. Son alimentation repose généralement sur un processus [ETL (Extract, Transform, Load)](../etl) permettant d’extraire, nettoyer et charger les données provenant des différentes applications métiers.

D’un point de vue technique (selon la définition de Bill Inmon), un *Data Warehouse* est un ensemble de données **orientées sujet, intégrées, historisées (variables dans le temps) et non volatiles** :

* **Orienté sujet**  
  Organisé par grands thèmes métiers (ventes, clients, finances, produits…), il permet d’analyser n’importe quel secteur de l’entreprise indépendamment des applications opérationnelles.
* **Intégré**  
  Avant toute exploitation, les données récupérées depuis des sources hétérogènes (internes ou externes, principalement issues de systèmes transactionnels [OLTP](../oltp)) sont mises en forme et unifiées afin de garantir leur cohérence (formats, unités, conventions de nommage).
* **Historisé (variable dans le temps)**  
  Les données passées sont conservées sur de longues périodes, contrairement aux systèmes transactionnels traditionnels qui ne gardent souvent que l’état le plus récent, afin de suivre l’évolution des indicateurs dans le temps.
* **Non volatile**  
  Une fois chargées et validées dans l’entrepôt, les données ne sont plus modifiées ni écrasées en place ; de nouvelles données viennent simplement s’y ajouter au fil du temps.
## **Les opérations OLAP**
* **Drill-down (forage vers le bas)**  
  Permet de passer d’une vue synthétique à des données plus détaillées selon deux approches :
  * Descendre dans une hiérarchie conceptuelle (par exemple, passer des ventes annuelles aux ventes par trimestre, puis par mois dans la dimension « Temps »).
  * Ajouter une nouvelle dimension d’analyse au cube.
* **Roll-up (forage vers le haut)**  
  C’est l’opération inverse : elle agrège les données d’un cube [OLAP](../olap) en remontant dans la hiérarchie conceptuelle ou en réduisant le nombre de dimensions (par exemple, regrouper les ventes par pays plutôt que par ville dans la dimension « Géographie »).
* **Slice and dice (trancher et découper)**  
  * **Slice :** crée un sous-cube en fixant une valeur sur une seule dimension du cube principal (par exemple, isoler uniquement les données du 1ᵉʳ trimestre).
  * **Dice :** restreint le cube en appliquant des filtres sur plusieurs dimensions simultanément afin d’extraire un sous-cube ciblé :
```diff
Avant Dice : 
Cube complet avec toutes les dimensions et mesures.
Dimensions : 
- Temps (Année, Trimestre, Mois)
- Produit (Catégorie, Type, Nom)
- Région (Pays, État, Ville)

Après Dice :
Cube réduit avec les filtres.
Dimensions : 
- Temps (Trimestres 1 et 2 de 2023)
- Produit (Électronique, Meubles)
- Région (France, Allemagne)