# **La qualité des données (*Data Quality*)** <a href="../"><img src="../../assets/icons/bi.png" alt="Business intelligence" align="right" height="64px"></a>
La **qualité des données** (*Data Quality*) mesure le degré d’aptitude d’un jeu de données à servir efficacement l’usage décisionnel, opérationnel ou réglementaire auquel il est destiné. En Business Intelligence, le principe *« Garbage In, Garbage Out »* s’applique strictement : des données incomplètes, dupliquées ou obsolètes entraînent des rapports erronés, érodent la confiance des utilisateurs et conduisent à de mauvaises décisions stratégiques.
## **Les six dimensions fondamentales de la qualité des données**
Dimension | Définition | Exemple de contrôle en BI
---|---|---
**1. Exactitude (*Accuracy*)** | Fidélité de la donnée par rapport à la réalité physique ou métier qu’elle représente. | Vérifier qu’un montant facturé correspond bien au tarif catalogue et aux remises appliquées.
**2. Complétude (*Completeness*)** | Absence de valeurs manquantes (`NULL`) ou d’enregistrements tronqués sur les champs critiques. | S’assurer que 100 % des commandes comportent un identifiant client et une date de transaction.
**3. Cohérence (*Consistency*)** | Uniformité d’une même information à travers différents systèmes, tables ou rapports. | Garantir que le chiffre d’affaires affiché dans l’ERP correspond exactement à celui du *Data Warehouse*.
**4. Unicité (*Uniqueness*)** | Absence de doublons pour une même entité ou transaction au sein d’un référentiel. | Détecter et fusionner les fiches clients créées plusieurs fois avec des orthographes proches.
**5. Validité (*Validity*)** | Conformité des valeurs aux formats, types, plages et règles métier définis. | Contrôler que les codes postaux, adresses e-mail ou devises respectent les formats attendus.
**6. Fraîcheur (*Timeliness*)** | Disponibilité des données dans les délais requis par l’usage décisionnel. | Vérifier que le chargement quotidien est achevé avant 7 h 00 pour le comité opérationnel.
## **Le cycle d’amélioration de la qualité des données**
1. **Profilage des données (*Data Profiling*) :**  
   Analyse statistique initiale des sources pour cartographier les distributions, détecter les valeurs nulles, les formats atypiques et les anomalies structurelles.
2. **Définition des règles métier et seuils :**  
   Formalisation des tests automatisés (contraintes d’intégrité, assertions SQL/dbt, plages de valeurs autorisées) en collaboration avec le [Data Stewardship](../dataStewardship).
3. **Nettoyage et standardisation (*Data Cleansing*) :**  
   Correction des formats, dédoublonnage, enrichissement et mise en quarantaine des enregistrements rejetés lors des pipelines [ETL](../etl) ou [ELT](../elt).
4. **Observabilité et surveillance continue (*Data Observability*) :**  
   Suivi automatisé de la fraîcheur, du volume et de la dérive des schémas (*schema drift*) afin d’alerter les ingénieurs data avant que l’anomalie n’atteigne les tableaux de bord.

_**⟹ La qualité des données n’est pas un nettoyage ponctuel, mais un processus continu et automatisé qui garantit la fiabilité et la crédibilité des indicateurs décisionnels.**_
___
> **Sources**  
> [Qu’est-ce que la qualité des données ? – IBM](https://www.ibm.com/fr-fr/think/topics/data-quality) &nbsp; · &nbsp; [Quelles sont les dimensions de la qualité des données ? – IBM](https://www.ibm.com/fr-fr/think/topics/data-quality-dimensions) &nbsp; · &nbsp; [Data Management Body of Knowledge (DAMA-DMBOK) – DAMA International (EN)](https://dama.org/learning-resources/dama-data-management-body-of-knowledge-dmbok/)