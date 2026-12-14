# **Le Data Mart** <a href="../"><img src="../../assets/icons/bi.png" alt="Business intelligence" align="right" height="64px"></a>
Un **Data Mart** (magasin de données) est un sous-ensemble ciblé d’un [Data Warehouse](dataWarehouse), conçu pour répondre aux besoins analytiques d’un seul département, d’une ligne métier ou d’un domaine fonctionnel spécifique (ventes, finance, marketing, ressources humaines).

Avec un *Data Mart*, les équipes accèdent plus rapidement à des données déjà filtrées, agrégées et structurées pour leur périmètre. Elles obtiennent ainsi des informations exploitables sans avoir à interroger un entrepôt central complexe ni à agréger manuellement des sources hétérogènes.
## **Les trois types de Data Marts**
Selon la manière dont ils sont alimentés et intégrés à l’architecture globale de l’entreprise, on distingue trois approches :
1. **Le Data Mart dépendant (*Top-Down* — approche Bill Inmon)**  
   Alimenté directement à partir d’un [Data Warehouse](../dataWarehouse) d’entreprise centralisé. C’est l’architecture la plus cohérente : elle garantit une source unique de vérité (*Single Source of Truth*) et des définitions uniformes entre les services.
2. **Le Data Mart indépendant (*Bottom-Up* — approche Ralph Kimball)**  
   Créé de manière autonome à partir des systèmes opérationnels (ERP, CRM, fichiers plats) ou de sources externes, sans passer par un *Data Warehouse* central. Rapide et peu coûteux à déployer pour un besoin urgent, il risque toutefois de recréer des [silos de données](../dataSilo) s’il n’est pas gouverné.
3. **Le Data Mart hybride**  
   Combine les deux approches en intégrant à la fois les données consolidées d’un *Data Warehouse* central et des flux opérationnels directs (temps réel ou spécifiques à un métier), offrant un compromis entre gouvernance globale et agilité locale.
## **Avantages et limites**
Avantages | Limites et points de vigilance
---|---
**Accès rapide aux données :** Périmètre réduit permettant des requêtes [OLAP](../olap) et des tableaux de bord très réactifs. | **Risque de silos :** La multiplication de *Data Marts* indépendants peut entraîner des incohérences entre les indicateurs des différents services.
**Coût et déploiement maîtrisés :** Infrastructure plus légère et mise en œuvre plus rapide qu’un entrepôt d’entreprise complet. | **Redondance des données :** Sans gouvernance centrale, les mêmes données sources risquent d’être extraites et stockées plusieurs fois.
**Autonomie métier :** Schéma dimensionnel (souvent en étoile) adapté au vocabulaire et aux KPI de l’équipe utilisatrice. | **Scalabilité limitée :** Non conçu pour croiser des analyses transversales à l’échelle de toute l’entreprise.

_**⟹ Le Data Mart offre aux équipes métiers un accès rapide, sécurisé et ciblé à leurs indicateurs clés, à condition de s’inscrire dans une architecture cohérente avec le Data Warehouse global (voir aussi : [Data Warehouse vs Data Mart](../dwDm)).**_
> **Sources**  
> [Qu’est-ce qu’un Data Mart ? – Oracle](https://www.oracle.com/fr/autonomous-database/what-is-data-mart/) &nbsp; · &nbsp; [Qu'est-ce qu'un DataMart ? – IBM](https://www.ibm.com/fr-fr/think/topics/data-mart)