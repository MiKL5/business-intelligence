# **L’OLAP** <a href="../"><img src="../../assets/icons/bi.png" alt="Business intelligence" align="right" height="64px"></a>
L’OLAP (*Online Analytical Processing*, ou traitement analytique en ligne) est une technologie permettant d’effectuer à grande vitesse des requêtes complexes et des analyses multidimensionnelles sur de grands volumes de données au sein d’un entrepôt de données (*Data Warehouse*), d’un [Data Lake](dataLake/) ou d’un autre référentiel analytique. L’OLAP est utilisé en *Business Intelligence* (BI), en aide à la décision ainsi que dans diverses applications de prévision et de production de rapports d’entreprise.

La plupart des données d’entreprise comportent plusieurs dimensions, c’est-à-dire plusieurs axes selon lesquels elles sont décomposées à des fins de _présentation_, de _suivi_ ou d’_analyse_. Par exemple, les chiffres de vente peuvent être analysés selon :
* **Le lieu :**
  * Région ;
  * Pays ;
  * État / province ;
  * Magasin.
* **La période :**
  * Année ;
  * Mois ;
  * Semaine ;
  * Jour.
* **Le produit :**
  * Catégorie (vêtements hommes / femmes / enfants) ;
  * Marque ;
  * Type de produit.

Toutefois, dans un *Data Warehouse* ou un *Data Lake*, les ensembles de données sont souvent stockés dans des tables relationnelles, n’organisant nativement les données que selon deux dimensions à la fois. L’OLAP extrait les données de plusieurs tables relationnelles et les réorganise dans un format multidimensionnel afin d’offrir un traitement très rapide et une analyse exploratoire fluide.
## **Comment fonctionne l’OLAP ?**
La première étape consiste à collecter les données depuis une ou plusieurs sources pour les centraliser dans un *Data Warehouse*. Le moteur OLAP agrège et organise ensuite ces données sous forme de **cubes OLAP** afin de maximiser la vitesse d’interrogation. Un cube contient des mesures (*faits*) triées au sein de _tables dimensionnelles_, dont les axes d’analyse sont ensuite explorés par les utilisateurs.

<p align="center"><img src="../../assets/illustrations/olapCube.png" alt="Schéma d’un cube OLAP" width="60%"></p>

## **Qu’est-ce qu’un cube OLAP ?**
Élément central de la majorité des systèmes OLAP, un cube est une structure de données multidimensionnelle permettant le traitement et l’analyse simultanés de plusieurs axes beaucoup plus rapidement qu’une base de données relationnelle classique.

Une table relationnelle est structurée comme une feuille de calcul et stocke des enregistrements dans un format bidimensionnel (lignes et colonnes). Chaque « fait » (mesure) se situe à l’intersection de deux dimensions, comme la région et le total des ventes. Bien que les outils SQL puissent interroger ces données, les performances se dégradent lorsque la volumétrie augmente et le croisement dynamique de multiples axes devient coûteux.

Le cube OLAP étend la table à des couches supplémentaires, chacune ajoutant une dimension ou un niveau dans la « hiérarchie conceptuelle » d’un axe :
* La couche supérieure peut agréger les ventes par **région** ;
* Les niveaux inférieurs détaillent ensuite par **pays** ;
* Puis par **État / province** ;
* Et enfin par **ville**, voire par **magasin spécifique**.

Théoriquement, un cube peut comporter un nombre arbitraire de dimensions (on parle alors d’**hypercube** au-delà de trois dimensions). Des sous-cubes peuvent également exister à l’intérieur d’un niveau donné : par exemple, chaque magasin peut organiser ses ventes par vendeur et par produit. En pratique, les analystes conçoivent des cubes ciblés ne contenant que les dimensions nécessaires afin d’optimiser les performances et la lisibilité.
___
> **Sources**  
> [IBM – Qu’est-ce que l’OLAP ?](https://www.ibm.com/fr-fr/topics/olap) &nbsp; · &nbsp; [DataScientest – OLAP : tout savoir sur cette organisation des bases de données](https://datascientest.com/olap-tout-savoir-sur-cette-puissante-organisation-des-bases-de-donnees)