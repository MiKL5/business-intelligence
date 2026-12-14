# **KPI, métriques et visualisation de données (*Dataviz*)**<a href="../"><img src="../../assets/icons/bi.png" alt="Business intelligence" align="right" height="64px"></a>
La restitution visuelle constitue l’aboutissement de la chaîne décisionnelle : même le pipeline [ETL](../etl) le plus robuste perd sa valeur si les indicateurs présentés aux décideurs sont ambigus, mal contextualisés ou difficiles à interpréter. La maîtrise conjointe des **métriques**, des **KPI** (*Key Performance Indicators*) et des principes de **visualisation de données** permet de transformer des chiffres bruts en décisions éclairées.
## **Métrique vs KPI : quelle différence ?**
Bien que souvent confondus, ces deux concepts jouent des rôles distincts dans le pilotage de la performance :
* **Une métrique (*Metric*) :**  
  Mesure quantitative brute qui suit l’état ou l’activité d’un processus opérationnel (ex. : nombre de visites sur un site, volume total d’unités vendues, temps moyen de traitement). Une métrique informe, mais n’indique pas à elle seule si la performance est satisfaisante.
* **Un KPI (*Key Performance Indicator*) :**  
  Indicateur clé de performance directement rattaché à un **objectif stratégique** mesurable, assorti d’une **cible**, d’un **seuil d’alerte** et d’une **temporalité** (ex. : taux de conversion client ≥ 4,5 % sur le trimestre, marge brute supérieure à 32 %). Tout KPI est une métrique, mais toute métrique n’est pas un KPI.
## **Typologie des indicateurs décisionnels**
Catégorie | Horizon temporel | Public cible | Exemples concrets
---|---|---|---
**KPI stratégiques** | Long terme (trimestriel, annuel) | Direction générale, comité exécutif | Chiffre d’affaires récurrent (ARR), EBITDA, part de marché
**KPI tactiques** | Moyen terme (mensuel, trimestriel) | Responsables de pôles et chefs de projet | Coût d’acquisition client (CAC), taux de rétention, respect des délais
**KPI opérationnels** | Court terme (quotidien, temps réel) | Équipes terrain, superviseurs | Taux de rupture de stock, tickets résolus par jour, temps d’arrêt machine
## **Bonnes pratiques de visualisation de données (*Dataviz*)**
1. **Choisir le graphique adapté à l’intention analytique :**
   * *Comparaison entre catégories :* diagramme en barres horizontales ou verticales (histogramme).
   * *Évolution temporelle :* graphique linéaire (courbe) ou graphique en aires.
   * *Distribution et dispersion :* nuage de points (*scatter plot*) ou boîte à moustaches (*box plot*).
   * *Part d’un tout :* graphique en barres empilées ou diagramme circulaire (strictement limité à 2 ou 3 catégories).
2. **Respecter la hiérarchie visuelle (lecture en Z ou en F) :**  
   Placer les cartes KPI synthétiques et les variations clés en haut à gauche du rapport, les graphiques d’analyse au centre, et les tableaux détaillés en bas.
3. **Réduire la charge cognitive (*Data-Ink Ratio*) :**  
   Éliminer les effets 3D, les bordures superflues, les arrière-plans chargés et limiter la palette à 2 ou 3 couleurs porteuses de sens (ex. : vert pour l’atteinte de cible, ambre pour la vigilance, rouge pour l’alerte).
4. **Toujours contextualiser un chiffre :**  
   Un indicateur isolé est peu exploitable ; l’accompagner systématiquement d’une référence comparative (période précédente `N-1`, budget prévisionnel ou objectif cible).

_**⟹ Un tableau de bord efficace ne cherche pas à afficher toutes les données disponibles, mais à répondre en quelques secondes aux questions métier prioritaires avec un minimum de friction cognitive.**_
___
> **Sources**  
> [Qu’est-ce que la gestion de la performance de l’entreprise ? (KPI et OKR) – IBM](https://www.ibm.com/fr-fr/think/topics/business-performance-management) &nbsp; · &nbsp; [Conseils pour la conception d’un excellent tableau de bord Power BI – Microsoft Learn](https://learn.microsoft.com/fr-fr/power-bi/create-reports/service-dashboards-design-tips) &nbsp; · &nbsp; [Charts and graphs: a complete guide – Storytelling with Data (EN)](https://www.storytellingwithdata.com/chart-guide)