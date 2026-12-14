# **Comment fonctionne l’analytique du Big Data ?** <a href="../"><img src="../../../assets/icons/bi.png" alt="Business intelligence" align="right" height="64px"></a>
L’analytique du Big Data suit cinq étapes principales pour exploiter de grands jeux de données :
1. La collecte des données
2. Le stockage
3. Le traitement
4. Le nettoyage
5. L’analyse
## **La collecte de données**
Cette première étape consiste à identifier les sources de données pertinentes et à en extraire les informations nécessaires. La collecte suit généralement un processus **ETL** ou **ELT** :
#### **ETL : Extraction, Transformation, Chargement (*Extract, Transform, Load*)**
Les données générées sont d’abord converties dans un format standardisé avant d’être chargées dans l’espace de stockage cible.
#### **ELT : Extraction, Chargement, Transformation (*Extract, Load, Transform*)**
À l’inverse, les données brutes sont d’abord chargées telles quelles dans le stockage cible (souvent un *Data Lake* ou un *Data Warehouse* cloud), puis transformées à la demande au format requis.
## **Le stockage de données**
Selon leur volume et leur complexité, les données sont transférées vers des infrastructures adaptées telles que les entrepôts de données cloud (*Data Warehouses*) ou les lacs de données (*Data Lakes*), auxquels les outils d’informatique décisionnelle peuvent accéder selon les besoins.
## **Le traitement de données**
Une fois stockées, les données doivent être structurées et organisées afin que les requêtes analytiques produisent des résultats fiables. Le choix de l’architecture de traitement dépend des ressources de calcul disponibles et des contraintes métier :
### **Le traitement centralisé**
L’ensemble des opérations a lieu sur un serveur central unique et dédié qui héberge l’intégralité des données.
### **Le traitement distribué**
Les données sont partitionnées, répliquées et traitées simultanément sur plusieurs serveurs interconnectés (clusters).
### **Le traitement par lots (*Batch Processing*)**
Les données s’accumulent au fil du temps et sont traitées périodiquement par groupes à intervalles réguliers.
### **Le traitement en temps réel (*Stream Processing*)**
Les données sont ingérées et traitées de manière continue, les tâches de calcul s’exécutant en quelques millisecondes ou secondes.
## **Le nettoyage de données**
Cette phase consiste à détecter et corriger les anomalies (doublons, incohérences, redondances ou formats erronés) tout en filtrant les données indésirables ou bruitées avant l’analyse.
## **L’analyse de données**
Les données préparées sont enfin converties en informations exploitables pour la prise de décision. On distingue quatre niveaux complémentaires :
1. **Analytique descriptive**  
   Les analystes et *data scientists* examinent les données afin de comprendre ce qui s’est passé ou ce qui se passe actuellement dans l’environnement de l’entreprise. Elle s’appuie sur des visualisations (diagrammes circulaires, histogrammes, courbes d’évolution, tableaux de bord ou récits de données).
2. **Analytique diagnostique**  
   Il s’agit d’une analyse approfondie visant à comprendre *pourquoi* un événement s’est produit. Elle mobilise des techniques telles que l’analyse détaillée (*drill-down*), la découverte de données, l’exploration (*data mining*) et l’étude des corrélations.
3. **Analytique prédictive**  
   Elle exploite les données historiques pour anticiper les tendances futures grâce au *machine learning*, à la comparaison de modèles et à la modélisation statistique, en entraînant les algorithmes à identifier les relations et facteurs explicatifs au sein des données.
4. **Analytique prescriptive**  
   Elle prolonge l’analytique prédictive en recommandant la meilleure ligne de conduite à adopter face aux scénarios anticipés. Elle évalue les implications de différentes options grâce à l’analyse de graphes, la simulation, le traitement d’événements complexes, les réseaux de neurones et les moteurs de recommandation.
___
> **Source**  
> [Qu’est-ce que l’analytique des données ? – AWS](https://aws.amazon.com/fr/what-is/data-analytics/)