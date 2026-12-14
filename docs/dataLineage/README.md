# **La lignée des données (*Data Lineage*)** <a href="../"><img src="../../assets/icons/bi.png" alt="Business intelligence" align="right" height="64px"></a>
La **lignée des données** (*Data Lineage*) désigne la cartographie complète et traçable du cycle de vie d’une donnée : son origine exacte, les systèmes qu’elle traverse, les transformations qu’elle subit et les rapports ou modèles qui la consomment. Souvent comparée à un GPS ou à un arbre généalogique de la donnée, elle constitue un pilier central de la gouvernance moderne et du [Data Stewardship](../dataStewardship).
## **Les deux niveaux de granularité**
* **La lignée de haut niveau (Table / Système) :**  
  Représente les flux macroscopiques entre les applications sources, les pipelines [ETL](../etl) / [ELT](../elt), les tables du [Data Warehouse](../dataWarehouse) et les tableaux de bord BI.
* **La lignée au niveau de la colonne (*Column-Level Lineage*) :**  
  Trace avec précision comment chaque champ individuel est calculé, renommé, filtré ou agrégé (ex. : savoir que la mesure DAX `Marge_Nette` d’un rapport Power BI provient de la colonne `net_margin` d’une vue analytique, elle-même calculée à partir de trois tables de l’ERP).
## **Cas d’usage clés en Business Intelligence**
1. **Analyse d’impact avant modification (*Impact Analysis*) :**  
   Avant de renommer une colonne ou de modifier une règle de gestion dans une base source, les ingénieurs identifient instantanément tous les pipelines et tableaux de bord en aval susceptibles d’être cassés.
2. **Analyse des causes profondes (*Root Cause Analysis*) :**  
   Lorsqu’un décideur repère une anomalie sur un KPI, la lignée permet de remonter rapidement la chaîne de transformation jusqu’à la source fautive pour isoler l’origine de l’erreur.
3. **Conformité réglementaire et auditabilité :**  
   Indispensable pour répondre aux exigences du RGPD, de Bâle III ou de la loi Sarbanes-Oxley en prouvant l’origine, la légitimité et l’intégrité des données financières et personnelles.
4. **Confiance et adoption par les métiers :**  
   Intégrée dans un catalogue de données (*Data Catalog*), la lignée permet aux analystes de vérifier la provenance d’un jeu de données avant de le réutiliser, évitant ainsi la recréation de [silos de données](../dataSilo).
### Comparatif : Lignée technique vs Lignée métier
Aspect | Lignée technique (*Technical Lineage*) | Lignée métier (*Business Lineage*)
---|---|---
**Public cible** | *Data Engineers*, architectes BI, administrateurs | Analystes métier, *Data Stewards*, auditeurs, décideurs
**Niveau de détail** | Schémas SQL, scripts de transformation, colonnes, jobs ETL/ELT | Flux simplifiés entre domaines métier, règles de calcul fonctionnelles
**Objectif principal** | Débogage, analyse d’impact technique et optimisation des pipelines | Compréhension des indicateurs, gouvernance et conformité réglementaire

_**⟹ En rendant chaque transformation transparente et auditable de la source jusqu’au tableau de bord, le Data Lineage sécurise l’évolution des architectures BI et renforce la confiance dans les chiffres publiés.**_
___
> **Sources**  
> [Qu’est-ce que la traçabilité des données (Data Lineage) ? – IBM](https://www.ibm.com/fr-fr/think/topics/data-lineage) &nbsp; · &nbsp; [Qu’est-ce que la provenance des données ? – IBM](https://www.ibm.com/fr-fr/think/topics/data-provenance) &nbsp; · &nbsp; [Traçabilité des données dans Microsoft Purview – Microsoft Learn](https://learn.microsoft.com/fr-fr/purview/data-gov-classic-lineage)