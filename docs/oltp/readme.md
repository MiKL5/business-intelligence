# **L’OLTP** <a href="../"><img src="../../assets/icons/bi.png" alt="Business intelligence" align="right" height="64px"></a>
Le traitement des transactions en ligne (*OnLine Transaction Processing*, OLTP) est un type de traitement des données qui exécute simultanément un grand nombre de transactions (par exemple : opérations bancaires en ligne, achats, saisie de commandes ou envoi de messages texte). Ces transactions sont généralement de nature économique ou financière, enregistrées et sécurisées afin qu’une entreprise puisse accéder à tout moment aux informations à des fins de comptabilité ou de reporting.

Par le passé, l’OLTP se limitait aux interactions physiques entraînant un échange — monnaie, produits, informations, demandes de services, etc. Toutefois, la définition de la transaction dans ce contexte a évolué au fil des années, notamment depuis l’avènement d’Internet, pour englober tout type d’interaction numérique ou d’engagement avec une entreprise pouvant être déclenché depuis n’importe où dans le monde et via n’importe quel capteur connecté au Web. Elle inclut également des événements tels que le téléchargement de fichiers journaux sur une page Web, le visionnage d’une vidéo spécifique, des déclencheurs de maintenance automatique ou encore des interactions sur les réseaux sociaux, essentiels pour enregistrer des données exploitables et mieux servir les clients.

La définition principale des transactions (économiques ou financières) demeure néanmoins le socle de la plupart des systèmes OLTP. Le traitement des transactions en ligne implique donc généralement l’insertion, la mise à jour et/ou la suppression de faibles volumes de données dans une base de données afin de collecter, gérer et sécuriser ces opérations. En règle générale, une application Web, mobile ou d’entreprise assure le suivi de l’ensemble de ces interactions avec les clients, fournisseurs ou partenaires et les met à jour en temps réel dans la base OLTP. Ces données transactionnelles sont essentielles pour les entreprises, car elles alimentent ensuite les outils de reporting et d’analytique pour une prise de décision axée sur les données.
## **L’architecture d’un système OLTP**
L’architecture la plus courante d’un système OLTP reposant sur des données transactionnelles est une architecture à trois niveaux (*three-tier architecture*), composée généralement de :
1. **Le niveau de présentation**  
   Il s’agit du composant *front-end*, où les transactions proviennent d’une interaction humaine ou sont générées automatiquement.
2. **Le niveau de logique métier**  
   La couche logique regroupe les règles qui vérifient la validité des transactions et s’assurent que toutes les données requises pour les mener à bien sont disponibles.
3. **Le niveau de stockage des données**  
   La couche de persistance stocke les transactions ainsi que toutes les données qui leur sont associées.
## **Principales caractéristiques**
* **La conformité ACID**  
  Les systèmes OLTP doivent garantir que l’intégralité des transactions est enregistrée de manière fiable. Une transaction correspond à l’exécution d’un programme pouvant nécessiter plusieurs étapes ou opérations (accusé de réception des parties prenantes, livraison du produit/service, mises à jour de plusieurs tables). Elle n’est validée que si toutes les étapes aboutissent ; en cas d’erreur sur l’une d’elles, l’intégralité de la transaction est annulée. Les systèmes OLTP respectent ainsi les quatre propriétés **ACID** :
  * **Atomicité :** garantit que toutes les étapes d’une transaction sont exécutées comme un bloc indivisible. Si une étape échoue, toutes les autres sont annulées (*rollback*). La réussite d’une transaction est appelée validation (*commit*), tandis que son échec est un abandon (*abort*).
  * **Cohérence :** assure que la transaction préserve l’intégrité interne de la base de données, en la faisant passer d’un état valide à un autre état valide.
  * **Isolation :** garantit que chaque transaction s’exécute comme si elle était seule sur le système, sans interférence avec les transactions concurrentes. Ce comportement (sérialisabilité) est généralement assuré par le verrouillage de lignes spécifiques dans les tables.
  * **Durabilité :** garantit qu’une fois la transaction validée, ses résultats restent persistants même en cas de panne matérielle ou logicielle.
* **L’accès simultané (concurrence)**  
  Les systèmes OLTP prennent en charge un très grand nombre d’utilisateurs et de requêtes simultanées sur les mêmes données. Les mécanismes de contrôle de concurrence empêchent deux utilisateurs de modifier simultanément une même donnée en mettant une requête en attente le temps que la précédente soit finalisée.
* **L’évolutivité (*scalability*)**  
  Les systèmes OLTP doivent pouvoir monter en charge instantanément afin d’absorber les pics de volume transactionnel en temps réel, quel que soit le nombre d’utilisateurs connectés.
* **La haute disponibilité**  
  Un système OLTP doit rester opérationnel 24 h/24 et 7 j/7 pour accepter des transactions provenant du monde entier à tout moment, toute interruption pouvant entraîner une perte financière ou des conséquences juridiques.
* **Le débit élevé et la faible latence**  
  Ces systèmes exigent des temps de réponse extrêmement courts (de l’ordre de la milliseconde, voire de la nanoseconde en mémoire) pour maintenir la productivité opérationnelle et répondre aux attentes des clients.
* **La fiabilité**  
  Les systèmes OLTP lisent et manipulent de petits volumes de données hautement ciblés ; l’exactitude des données doit être garantie en permanence pour les utilisateurs et les applications.
* **La sécurité**  
  Stockant des données transactionnelles et clients hautement sensibles, ces systèmes imposent des mécanismes de sécurité stricts afin d’éviter toute compromission coûteuse.
* **La reprise après sinistre**  
  Il est indispensable de disposer de mécanismes de sauvegarde et de restauration rapides en cas de défaillance matérielle ou logicielle.
## **Les bases de données pour les workloads OLTP**
Les bases de données relationnelles (SGBDR) ont été spécialement conçues pour les applications transactionnelles. Elles intègrent tous les mécanismes nécessaires au stockage et au traitement de volumes élevés de transactions, tout en évoluant continuellement pour valoriser ces données. Conçues pour offrir une disponibilité et une vélocité maximales, elles assurent la gestion de la concurrence ainsi que la conformité ACID afin que les données demeurent exactes, accessibles en permanence et organisées en tables normalisées constituant une source unique de vérité (*Single Source of Truth*).
## **L’évolution des bases de données transactionnelles**
Les transactions se sont complexifiées, émanant désormais de sources multiples et de terminaux répartis à l’échelle mondiale. Pour répondre aux flux modernes, aux données hétérogènes, à la mondialisation et aux [workloads](../workload) mixtes, les bases de données relationnelles traditionnelles ont évolué vers des architectures **multimodales**. Celles-ci stockent et traitent non seulement des données relationnelles, mais aussi des formats semi-structurés ou non structurés (XML, HTML, JSON, Apache Avro, Parquet, documents natifs) sans transformation lourde préalable.

Elles ont également intégré des capacités de distribution à grande échelle telles que le *clustering* et le [sharding](../sharding), permettant une élasticité quasi infinie et l’exploitation de stockages cloud économiques. Grâce à des fonctionnalités avancées (traitement en mémoire, files d’attente d’événements, flux continus pour l’IoT, analyses spatiales ou graphes), ces bases modernes exécutent désormais des charges de travail hybrides (*HTAP*).

Enfin, les bases de données cloud modernes automatisent la majorité des tâches d’administration : provisionnement, sécurité, sauvegardes, reprise après panne et mise à l’échelle, permettant aux administrateurs (DBA) et aux équipes IT de gagner un temps précieux. Dotées d’intelligence embarquée pour l’optimisation et l’indexation automatiques, ainsi que d’API REST et de fonctionnalités en libre-service, elles maintiennent des performances constantes et simplifient aussi bien le développement applicatif que l’exploitation analytique.

<!-- ## **Sélectionner la base de données adaptée au workload OLTP**
Si le service informatique peine à suivre le rythme de l’entreprise, il est important que, lors du choix d’une base de données opérationnelle, soient pris en compte les besoins immédiats en données ainsi que les besoins à long terme. Pour stocker des transactions, gérer des systèmes d’enregistrement ou gérer du contenu, il faut une base de données offrant une simultanéité d’accès aux données, un débit élevé, une faible latence et des caractéristiques essentielles comme la haute disponibilité, la protection des données et la reprise après sinistre. 
La charge de travail fluctuera probablement tout au long de la journée, de la semaine ou de l’année. Le redimensionnement automatique de la base de données peut aider à réaliser des économies substantielles. Il est également possible de choisir entre une base de données spécialisée ou générique. Si les besoins concernent un type spécifique de données, une base de données spécialement conçue peut être utile. Nonobstant, il faut s’assurer de ne pas faire de concessions sur les autres caractéristiques nécessaires, car leur implémentation ultérieure dans la couche applicative se révélera coûteuse et gourmande en ressources. De plus, si les besoins en données venaient à augmenter et que l’on souhaite étendre les fonctionnalités de l’application, l’ajout de bases de données à usage unique ne fera que cloisonner les données et amplifier les problèmes de gouvernance. Il est indispensable de considérer également d’autres fonctionnalités nécessaires aux workloads (par exemple : exigences d’ingestion, calculs intensifs et volumétrie maximale).
Sélectionner un service de base de données cloud pérenne doté de fonctionnalités en libre-service automatisera la gestion des données de sorte que les consommateurs de données, développeurs, analystes, ingénieurs de données et administrateurs puissent en tirer davantage de valeur et accélérer le développement d’applications. -->
___
> **Cf.**  
> [Quelle est la différence entre l’OLTP et l’OLAP ?](../oltpVsOlap)
>
> **Source**  
> [Oracle – Qu’est-ce que l’OLTP ?](https://www.oracle.com/fr/database/what-is-oltp/)