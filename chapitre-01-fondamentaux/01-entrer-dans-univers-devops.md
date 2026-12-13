
# Chapitre 1 — Entrer dans l'univers DevOps

> Comprendre les origines, les principes et les enjeux d'une approche qui transforme la manière de concevoir, livrer et exploiter les applications informatiques.

---

## Objectifs pédagogiques

À la fin de ce chapitre, le lecteur sera capable de :

- Expliquer la signification du terme DevOps.
- Comprendre l'organisation traditionnelle des équipes informatiques.
- Identifier les limites de la séparation entre développement et exploitation.
- Expliquer les origines et l'évolution de DevOps.
- Présenter les principes fondamentaux de cette approche.
- Décrire les principales étapes du cycle de vie DevOps.
- Identifier les principales familles d'outils DevOps.
- Comprendre les métiers et les compétences associés à DevOps.

## Prérequis

Aucune connaissance approfondie en administration système ou en développement logiciel n'est nécessaire.

Une connaissance générale de l'informatique et du fonctionnement d'une application est suffisante pour commencer.

---

# 1. Introduction : pourquoi parler de DevOps ?

Aujourd'hui, les entreprises dépendent fortement des applications informatiques pour assurer leurs activités : plateformes de commerce électronique, applications bancaires, systèmes de réservation, outils de gestion, plateformes de formation ou encore services accessibles depuis le Cloud.

Ces applications doivent être développées rapidement, rester disponibles, être sécurisées et évoluer régulièrement pour répondre aux besoins des utilisateurs.

Prenons l'exemple d'une entreprise qui possède une plateforme de commerce électronique. Ses clients doivent pouvoir consulter les produits, créer un compte, passer des commandes et effectuer des paiements à tout moment.

Pour proposer ce service, plusieurs éléments doivent fonctionner correctement :

- Une application développée par des programmeurs.
- Une base de données pour conserver les informations.
- Des serveurs pour exécuter l'application.
- Un réseau permettant aux utilisateurs d'accéder au service.
- Des mécanismes de sécurité.
- Des outils de surveillance pour détecter les incidents.

Développer une application ne suffit donc pas. Il faut également être capable de la tester, de la déployer, de la surveiller et de la maintenir en conditions opérationnelles.

C'est dans ce contexte qu'intervient **DevOps**.

DevOps est une approche organisationnelle, culturelle et technique qui vise à rapprocher les équipes de développement logiciel et les équipes chargées de l'exploitation des systèmes informatiques.

Elle favorise la collaboration, l'automatisation, le partage des responsabilités et l'amélioration continue tout au long du cycle de vie d'une application.

L'objectif est de faciliter la livraison de logiciels fiables, tout en réduisant les délais entre une idée et sa mise à disposition des utilisateurs.

## 1.1 Que signifie DevOps ?

Le terme DevOps est issu de la combinaison de deux mots anglais :

- **Dev** : Development, qui signifie développement.
- **Ops** : Operations, qui signifie exploitation.

Le développement concerne principalement la conception et la réalisation des applications informatiques.

L'exploitation concerne leur installation, leur déploiement, leur fonctionnement, leur surveillance et leur maintenance.

DevOps cherche à rapprocher ces deux domaines afin qu'ils ne fonctionnent plus comme des activités totalement indépendantes.

Il ne s'agit pas simplement d'installer des outils comme Docker, Jenkins ou Kubernetes. DevOps repose avant tout sur une manière différente de travailler.

**À retenir :** DevOps n'est pas un logiciel, un langage de programmation ou un métier unique. C'est une démarche qui associe culture, pratiques et outils pour améliorer la livraison et l'exploitation des logiciels.

---

# 2. Comprendre le développement logiciel traditionnel

Avant de comprendre DevOps, il est important de connaître la manière dont les projets informatiques étaient souvent organisés.

Dans une organisation traditionnelle, plusieurs équipes interviennent successivement dans la réalisation et la mise en production d'une application.

On retrouve généralement :

- L'équipe métier, qui exprime les besoins.
- L'équipe de développement, qui conçoit et programme l'application.
- L'équipe de test, qui vérifie son fonctionnement.
- L'équipe d'exploitation, qui prépare les serveurs et assure son fonctionnement en production.

Chaque équipe possède ses propres responsabilités, ses outils et ses objectifs.

## 2.1 Le rôle de l'équipe de développement

L'équipe de développement est chargée de transformer un besoin fonctionnel en une application informatique.

Elle intervient notamment pour :

- Analyser les besoins.
- Concevoir l'application.
- Écrire le code source.
- Corriger les anomalies.
- Ajouter de nouvelles fonctionnalités.
- Réaliser les tests nécessaires.

Son objectif principal est de produire une application répondant aux attentes des utilisateurs.

Les développeurs utilisent généralement des langages et des frameworks tels que Python, Java, JavaScript, PHP, Spring Boot, Django ou React.

## 2.2 Le rôle de l'équipe d'exploitation

L'équipe d'exploitation, également appelée équipe Operations ou Ops, est responsable du fonctionnement technique des applications et des infrastructures.

Elle intervient notamment pour :

- Installer et configurer les serveurs.
- Administrer les systèmes d'exploitation.
- Configurer les réseaux.
- Gérer les bases de données.
- Déployer les applications.
- Surveiller les services.
- Assurer la disponibilité et la sécurité des environnements.

Son objectif principal est de garantir la stabilité, la disponibilité et la continuité des services informatiques.

Les équipes d'exploitation travaillent notamment avec Linux, les réseaux, les systèmes de virtualisation, les serveurs Web et les outils de supervision.

## 2.3 Un fonctionnement souvent séquentiel

Dans un fonctionnement traditionnel, les développeurs terminent une version de l'application avant de la transmettre aux équipes de test, puis aux équipes d'exploitation.

L'exploitation doit ensuite préparer l'environnement nécessaire à son installation et à son exécution.

Le processus peut être représenté ainsi :

```mermaid
flowchart TD
    A["Expression du besoin"] --> B["Développement"]
    B --> C["Tests"]
    C --> D["Transmission à l'exploitation"]
    D --> E["Préparation des serveurs"]
    E --> F["Déploiement"]
    F --> G["Mise en production"]
```

*Figure 1.1 — Exemple d'un processus traditionnel de livraison logicielle.*

Cette organisation peut provoquer des difficultés lorsque les équipes travaillent avec des contraintes différentes.

Par exemple, une application peut fonctionner correctement sur l'ordinateur du développeur, mais rencontrer des erreurs lorsqu'elle est installée sur le serveur de production.

Ce problème peut être lié à :

- Une différence de version de Python ou de Java.
- Une bibliothèque manquante.
- Une configuration réseau incorrecte.
- Une variable d'environnement absente.
- Des droits d'accès différents.
- Une différence entre les systèmes d'exploitation.

Ces situations peuvent ralentir les mises en production et compliquer la résolution des incidents.

---

# 3. Les limites de la séparation entre développement et exploitation

Lorsque les équipes de développement et d'exploitation travaillent de manière isolée, plusieurs difficultés peuvent apparaître.

## 3.1 Les problèmes de communication

Les développeurs peuvent ne pas connaître les contraintes de l'infrastructure de production.

De leur côté, les administrateurs systèmes peuvent recevoir une application sans disposer de toutes les informations nécessaires à son installation.

Cette absence de communication entraîne des incompréhensions et des retards.

## 3.2 Les déploiements complexes

Lorsqu'un déploiement repose principalement sur des interventions manuelles, chaque mise en production peut nécessiter plusieurs opérations :

- Copier les fichiers de l'application.
- Installer les dépendances.
- Modifier les configurations.
- Redémarrer les services.
- Vérifier le fonctionnement.

Une erreur humaine peut compromettre le déploiement.

## 3.3 Les environnements différents

Une application peut fonctionner dans l'environnement de développement et échouer dans l'environnement de production.

Les différences de configuration, de système d'exploitation ou de dépendances peuvent expliquer ces dysfonctionnements.

## 3.4 Les délais de livraison

Lorsque les équipes interviennent uniquement à la fin du développement, les problèmes sont parfois détectés tardivement.

Les corrections deviennent alors plus coûteuses et les mises en production plus difficiles à organiser.

## 3.5 Le manque de visibilité

Sans outils de supervision et de partage d'informations, les équipes peuvent avoir des difficultés à identifier rapidement l'origine d'un incident.

Le développement et l'exploitation peuvent alors se renvoyer la responsabilité du problème.

## 3.6 Une opposition entre objectifs

Dans certaines organisations, les objectifs des équipes peuvent sembler contradictoires.

Les développeurs cherchent à livrer rapidement de nouvelles fonctionnalités.

Les équipes d'exploitation cherchent à préserver la stabilité et la disponibilité des services.

Cette opposition peut créer des tensions, notamment lorsque les changements applicatifs sont fréquents.

### Comparaison des préoccupations

| Développement (Dev) | Exploitation (Ops) |
|---|---|
| Ajouter des fonctionnalités | Maintenir la disponibilité |
| Corriger les anomalies | Limiter les incidents |
| Livrer rapidement | Sécuriser les changements |
| Faire évoluer l'application | Préserver la stabilité |
| Répondre aux besoins métier | Garantir la continuité du service |

**À retenir :** le principal problème n'est pas le manque de compétences des équipes. Il réside souvent dans leur organisation, leur communication et l'absence de processus automatisés et partagés.

DevOps propose une approche différente fondée sur la collaboration et l'amélioration continue.

---

### 3.7 Comparaison visuelle : organisation traditionnelle et DevOps

La différence entre une organisation traditionnelle et une organisation DevOps concerne également la communication, les responsabilités et la manière de livrer les applications.

#### Organisation traditionnelle

```mermaid
flowchart LR
    A["Développement"] --> B["Livraison du code"]
    B --> C["Tests"]
    C --> D["Transmission à l'exploitation"]
    D --> E["Déploiement"]
    E --> F["Production"]
```

Les équipes interviennent souvent successivement sur leur périmètre et transmettent le résultat à l'équipe suivante.

#### Organisation DevOps

```mermaid
flowchart TD
    A["Équipe de développement"] <--> B["Équipe d'exploitation"]
    A --> C["Code et tests automatisés"]
    B --> D["Infrastructure et déploiement"]
    C --> E["Pipeline CI/CD"]
    D --> E
    E --> F["Application en production"]
    F --> G["Monitoring et feedback"]
    G --> A
    G --> B
```

#### Tableau de comparaison

| Critère | Organisation traditionnelle | Organisation DevOps |
|---|---|---|
| Communication | Souvent limitée entre les équipes | Collaboration régulière |
| Responsabilités | Réparties par service | Partagées sur le cycle de vie |
| Tests | Souvent réalisés après le développement | Automatisés et intégrés au pipeline |
| Déploiement | Souvent manuel et ponctuel | Automatisé autant que possible |
| Retour d'information | Peut être tardif | Continu grâce au monitoring |
| Amélioration | Souvent réalisée par étapes | Continue et collective |

**À retenir :** DevOps cherche à réduire les silos organisationnels et à rapprocher les activités de développement et d'exploitation.


# 4. La naissance et l'évolution de DevOps

## 4.1 Le contexte historique

Avant l'adoption généralisée des pratiques DevOps, de nombreuses organisations utilisaient des méthodes de développement dans lesquelles les différentes étapes étaient fortement séparées.

Les projets pouvaient suivre un processus relativement long : expression du besoin, conception, développement, tests, validation et mise en production.

Cette organisation, souvent associée à des approches séquentielles, pouvait rendre difficile l'adaptation rapide aux changements.

Avec le développement d'Internet, des services Web et des applications accessibles en permanence, les entreprises ont progressivement dû livrer des évolutions plus fréquemment.

Les équipes ont alors recherché de nouvelles méthodes pour améliorer la collaboration entre les développeurs et les responsables de l'exploitation.

## 4.2 Le mouvement Agile

Les méthodes Agile ont contribué à transformer la manière de développer les logiciels.

Le Manifeste Agile, publié en 2001, met notamment l'accent sur :

- Les individus et leurs interactions.
- Les logiciels opérationnels.
- La collaboration avec les clients.
- L'adaptation au changement.

Les équipes Agile travaillent généralement par cycles courts, appelés itérations ou sprints selon la méthode utilisée.

Elles cherchent à livrer régulièrement des fonctionnalités et à intégrer les retours des utilisateurs.

Cependant, améliorer le développement ne suffit pas si le déploiement et l'exploitation restent des activités longues et fortement manuelles.

## 4.3 L'émergence du mouvement DevOps

Le mouvement DevOps s'est développé à partir de la fin des années 2000.

En 2009, Patrick Debois a contribué à populariser le terme DevOps avec la première conférence DevOpsDays organisée à Gand, en Belgique.

L'idée centrale était de rapprocher les équipes qui développent les applications de celles qui les exploitent.

L'objectif était de réduire les obstacles organisationnels et techniques qui ralentissaient la livraison des logiciels.

DevOps s'est ensuite développé avec l'adoption de nombreuses pratiques :

- L'intégration continue.
- La livraison et le déploiement continus.
- L'automatisation des infrastructures.
- La conteneurisation.
- La supervision et l'observabilité.
- La collaboration entre les équipes.

### 4.3.1 Les origines historiques du mouvement DevOps

DevOps s'est construit progressivement à partir de réflexions visant à améliorer la collaboration entre les équipes informatiques.

#### 2001 — Le Manifeste Agile

En février 2001, dix-sept professionnels du développement logiciel publient le Manifeste pour le développement logiciel Agile. Il met notamment en avant la collaboration, la livraison régulière de logiciels fonctionnels et l'adaptation au changement.

#### 2008 — Les réflexions autour de l'Agile Infrastructure

Lors de la conférence Agile de Toronto en 2008, Patrick Debois et Andrew Shafer échangent autour de l'application des principes agiles aux activités d'infrastructure et d'administration système.

#### 2009 — Les événements fondateurs

En juin 2009, John Allspaw et Paul Hammond présentent à la conférence Velocity leur retour d'expérience intitulé « 10+ Deploys Per Day: Dev and Ops Cooperation at Flickr ».

En octobre 2009, Patrick Debois organise le premier événement DevOpsDays à Gand, en Belgique.

#### À partir de 2010 — La diffusion des pratiques DevOps

Le mouvement se développe progressivement grâce à l'automatisation des infrastructures, l'intégration continue, la conteneurisation, le Cloud Computing et la supervision.

### 4.3.2 Quel est le lien entre Agile et DevOps ?

Agile et DevOps sont complémentaires, mais différents.

Agile s'intéresse principalement à la manière dont les équipes conçoivent et développent un produit en intégrant régulièrement les retours des utilisateurs.

DevOps étend cette logique à l'ensemble du cycle de vie du logiciel : construction, livraison, déploiement, exploitation et surveillance.

| Approche | Préoccupation principale | Objectif |
|---|---|---|
| Agile | Organisation du développement | Concevoir et faire évoluer le produit progressivement |
| DevOps | Collaboration entre développement et exploitation | Livrer et exploiter le logiciel de manière fiable et continue |

**Exemple :** une équipe Agile développe une application de réservation par itérations. Avec DevOps, elle automatise également les tests, la construction des images Docker, les déploiements et la surveillance.

**À retenir :** DevOps ne remplace pas Agile. Les deux approches peuvent être utilisées ensemble.


## 4.4 De l'approche traditionnelle à DevOps

Le changement principal concerne la manière de travailler.

Dans une organisation traditionnelle, les équipes peuvent se transmettre successivement le travail.

Dans une organisation DevOps, elles collaborent plus étroitement et partagent la responsabilité du résultat.

```mermaid
flowchart TB
    subgraph TRAD["Organisation traditionnelle"]
        direction LR
        T1["Développement"] --> T2["Tests"] --> T3["Exploitation"]
    end

    subgraph DEVOPS["Approche DevOps"]
        direction LR
        D1["Développement"] <--> D2["Exploitation"]
        D2 --> D3["Amélioration continue"]
        D3 --> D1
    end
```

*Figure 1.2 — Comparaison simplifiée entre une organisation séquentielle et une approche collaborative DevOps.*

---

# 5. Les principes fondamentaux de DevOps

DevOps ne se limite pas à l'utilisation d'outils techniques. Il repose sur plusieurs principes complémentaires.

## 5.1 La collaboration

Le premier principe est la collaboration entre les différentes équipes qui interviennent dans le cycle de vie d'une application.

Les développeurs, les administrateurs systèmes, les responsables qualité, les équipes sécurité et les équipes métier doivent partager les informations et travailler vers des objectifs communs.

Cette collaboration permet notamment de détecter plus tôt les difficultés et de réduire les incompréhensions.

## 5.2 L'automatisation

L'automatisation consiste à remplacer certaines opérations manuelles répétitives par des processus exécutés automatiquement.

Par exemple :

- Exécuter les tests après chaque modification du code.
- Construire automatiquement une image Docker.
- Vérifier la qualité du code.
- Déployer une application après validation.
- Créer une infrastructure à partir de fichiers de configuration.

L'automatisation réduit les manipulations répétitives et rend les opérations plus reproductibles.

Elle ne supprime toutefois pas le besoin de contrôle humain, de validation et de surveillance.

## 5.3 L'intégration continue

L'intégration continue, ou Continuous Integration (CI), consiste à intégrer régulièrement les modifications du code dans un dépôt partagé.

Des vérifications automatisées peuvent être exécutées à chaque modification :

- Compilation.
- Tests unitaires.
- Analyse de qualité.
- Vérification des dépendances.

L'objectif est de détecter rapidement les problèmes d'intégration.

## 5.4 La livraison et le déploiement continus

La livraison continue, ou Continuous Delivery, consiste à maintenir l'application dans un état permettant sa mise en production après les validations nécessaires.

Le déploiement continu, ou Continuous Deployment, va plus loin : les modifications qui satisfont les contrôles définis peuvent être déployées automatiquement en production.

Ces deux notions sont proches, mais ne sont pas identiques.

### 5.4.1 Comprendre la différence entre CI, Continuous Delivery et Continuous Deployment

Ces trois pratiques sont complémentaires, mais elles ne désignent pas la même chose.

#### A. Continuous Integration (CI) — Intégration continue

L'intégration continue consiste à intégrer régulièrement les modifications du code dans un dépôt partagé. Chaque modification déclenche automatiquement des vérifications : installation des dépendances, compilation, tests automatisés et analyse de la qualité du code.

**Exemple :** un développeur ajoute une fonctionnalité de calcul des frais de livraison. Il pousse son code sur GitLab. Le pipeline récupère le code, installe les dépendances, exécute les tests et signale les erreurs éventuelles.

#### B. Continuous Delivery — Livraison continue

La livraison continue va plus loin que l'intégration continue. L'application est automatiquement construite, testée et préparée pour un déploiement en production.

Une validation humaine est généralement nécessaire pour déclencher le déploiement en production.

**Exemple :** une image Docker est construite, publiée dans un registre et déployée en recette. Après vérification, un responsable autorise le passage en production.

#### C. Continuous Deployment — Déploiement continu

Le déploiement continu automatise également la mise en production. Chaque modification qui passe avec succès toutes les étapes de validation peut être automatiquement déployée en production, sans approbation manuelle systématique.

Cette approche nécessite une bonne couverture de tests, une surveillance efficace et des mécanismes de retour arrière.

#### D. Tableau comparatif

| Pratique | Objectif principal | Automatisation | Validation humaine avant production |
|---|---|---|---|
| Continuous Integration | Intégrer et tester régulièrement le code | Tests et contrôles automatiques | Sans objet |
| Continuous Delivery | Maintenir une version prête à être déployée | Préparation et livraison automatisées | Généralement oui |
| Continuous Deployment | Déployer automatiquement chaque modification validée | Jusqu'à la production | Non, pas systématiquement |

#### E. Schéma de synthèse

```mermaid
flowchart TD
    A["Modification du code"] --> B["Push dans Git"]
    B --> C["CI : compilation et tests"]
    C --> D{"Tests réussis ?"}
    D -->|Non| E["Correction des erreurs"]
    E --> A
    D -->|Oui| F["Construction de l'artefact"]
    F --> G["Publication dans le registre"]
    G --> H["Environnement de recette"]
    H --> I{"Mode de livraison"}
    I -->|Continuous Delivery| J["Validation humaine"]
    J --> K["Déploiement en production"]
    I -->|Continuous Deployment| K
    K --> L["Surveillance de l'application"]
```

**À retenir :**
- CI : intégrer et vérifier régulièrement le code.
- Continuous Delivery : préparer une version prête à être déployée.
- Continuous Deployment : automatiser le déploiement en production après validation du pipeline.

Ces pratiques peuvent être mises en œuvre avec GitLab CI/CD, Jenkins ou GitHub Actions.


## 5.5 L'amélioration continue

Une démarche DevOps repose sur l'analyse régulière des résultats.

Les équipes doivent observer les incidents, les délais de livraison, les erreurs et les retours des utilisateurs afin d'améliorer progressivement leurs pratiques.

L'objectif n'est pas d'obtenir immédiatement un processus parfait, mais de progresser régulièrement.

## 5.6 Le partage des responsabilités

Dans une démarche DevOps, les équipes partagent davantage la responsabilité de la qualité et du fonctionnement du service.

Les développeurs ne s'arrêtent pas nécessairement à la livraison du code.

Les équipes d'exploitation participent également aux réflexions sur la conception, la fiabilité et l'automatisation.

La sécurité doit également être prise en compte tout au long du cycle de vie.

---

# 6. Comprendre le cycle de vie DevOps

Le cycle de vie DevOps représente les différentes activités nécessaires pour concevoir, développer, tester, livrer, déployer et surveiller une application.

Il est généralement représenté sous la forme d'une boucle afin de montrer que les différentes étapes sont reliées et qu'elles s'inscrivent dans une démarche continue.

## 6.1 Les principales étapes

```mermaid
flowchart LR
    A["PLAN<br/>Planifier"] --> B["CODE<br/>Développer"]
    B --> C["BUILD<br/>Construire"]
    C --> D["TEST<br/>Tester"]
    D --> E["RELEASE<br/>Préparer la livraison"]
    E --> F["DEPLOY<br/>Déployer"]
    F --> G["OPERATE<br/>Exploiter"]
    G --> H["MONITOR<br/>Surveiller"]
    H --> A
```

*Figure 1.3 — Représentation simplifiée du cycle de vie DevOps.*

### 6.1.1 Plan — Planifier

Cette étape consiste à définir les besoins, les fonctionnalités attendues et les tâches à réaliser.

Les équipes organisent le travail, définissent les priorités et suivent l'avancement du projet.

Exemples d'outils :

- Jira.
- GitLab Issues.
- GitHub Projects.

### 6.1.2 Code — Développer

Les développeurs écrivent le code source et utilisent un système de gestion de versions pour suivre les modifications.

Ils peuvent travailler à plusieurs sur le même projet tout en conservant un historique des changements.

Exemples d'outils :

- Git.
- GitHub.
- GitLab.
- Visual Studio Code.

### 6.1.3 Build — Construire

Cette étape consiste à transformer le code source en un élément prêt à être testé ou distribué.

Selon la technologie utilisée, il peut s'agir de compiler une application, de télécharger ses dépendances ou de construire une image de conteneur.

Exemples d'outils :

- Maven.
- Gradle.
- npm.
- Docker.

### 6.1.4 Test — Tester

Les tests permettent de vérifier que l'application fonctionne conformément aux attentes.

On peut notamment réaliser :

- Des tests unitaires.
- Des tests d'intégration.
- Des tests fonctionnels.
- Des tests de sécurité.
- Des tests de performance.

Exemples d'outils :

- Pytest.
- JUnit.
- Selenium.
- SonarQube.

### 6.1.5 Release — Préparer la livraison

Cette étape consiste à préparer une version validée de l'application.

Elle peut inclure la gestion des versions, la publication des artefacts et les validations nécessaires avant déploiement.

### 6.1.6 Deploy — Déployer

Le déploiement consiste à installer ou mettre à jour l'application dans un environnement cible.

Cet environnement peut être un serveur de développement, de test, de préproduction ou de production.

Exemples d'outils :

- Docker.
- Ansible.
- Kubernetes.
- Helm.

### 6.1.7 Operate — Exploiter

L'exploitation consiste à assurer le fonctionnement quotidien de l'application.

Cela comprend notamment la gestion des ressources, des configurations, des sauvegardes et des incidents.

### 6.1.8 Monitor — Surveiller

La supervision permet de suivre le comportement de l'application et de son infrastructure.

Les équipes peuvent surveiller :

- L'utilisation du processeur.
- La mémoire.
- L'espace disque.
- Le temps de réponse.
- Le taux d'erreurs.
- La disponibilité des services.

Exemples d'outils :

- Prometheus.
- Grafana.
- ELK Stack.

Les informations recueillies permettent de détecter des anomalies et d'améliorer les versions suivantes.

---

### 6.2 Visualiser le cycle de vie DevOps

Le cycle de vie DevOps représente les étapes nécessaires pour concevoir, construire, tester, livrer, déployer et exploiter une application.

```mermaid
flowchart LR
    A["PLAN<br/>Planifier"] --> B["CODE<br/>Développer"]
    B --> C["BUILD<br/>Construire"]
    C --> D["TEST<br/>Tester"]
    D --> E["RELEASE<br/>Préparer la livraison"]
    E --> F["DEPLOY<br/>Déployer"]
    F --> G["OPERATE<br/>Exploiter"]
    G --> H["MONITOR<br/>Surveiller"]
    H --> A
```

**Lecture du diagramme :**

1. Planifier : définir les besoins et les tâches.
2. Développer : écrire et versionner le code.
3. Construire : générer les artefacts nécessaires.
4. Tester : vérifier le fonctionnement et la qualité.
5. Préparer la livraison : valider la version à distribuer.
6. Déployer : installer la version dans un environnement cible.
7. Exploiter : assurer le fonctionnement de l'application.
8. Surveiller : observer les performances et les erreurs.

Les informations recueillies pendant la surveillance alimentent les prochaines évolutions.

**À retenir :** DevOps repose sur une boucle de collaboration et de feedback continu.


# 7. Découvrir l'écosystème des outils DevOps

L'écosystème DevOps regroupe de nombreuses technologies. Il n'est pas nécessaire de toutes les maîtriser dès le début.

L'important est de comprendre leur rôle et la place qu'elles occupent dans le cycle de vie d'une application.

## 7.1 Gestion de versions

Ces outils permettent de suivre les modifications du code source et de collaborer.

Exemples :

- Git.
- GitHub.
- GitLab.

## 7.2 Systèmes et administration

Ils permettent de gérer les environnements sur lesquels les applications sont exécutées.

Exemples :

- Linux.
- Ubuntu Server.
- SSH.
- Bash.

## 7.3 Conteneurisation

La conteneurisation permet d'empaqueter une application avec ses dépendances afin de faciliter son exécution dans différents environnements.

Exemples :

- Docker.
- Docker Compose.

## 7.4 Intégration et déploiement continus

Ces outils permettent d'automatiser les étapes de construction, de test et de déploiement.

Exemples :

- GitLab CI/CD.
- Jenkins.
- GitHub Actions.

## 7.5 Infrastructure as Code

L'Infrastructure as Code (IaC) consiste à décrire et gérer l'infrastructure à l'aide de fichiers et de configurations versionnés.

Exemples :

- Terraform.
- Ansible.

## 7.6 Orchestration

L'orchestration permet de gérer plusieurs conteneurs et de coordonner leur exécution.

Exemples :

- Kubernetes.
- Helm.

## 7.7 Supervision et observabilité

Ces outils permettent de collecter, visualiser et analyser les informations relatives au fonctionnement des applications et des infrastructures.

Exemples :

- Prometheus.
- Grafana.
- OpenSearch.

### Vue d'ensemble de l'écosystème

```mermaid
flowchart TD
    A["Projet informatique"] --> B["Gestion de versions"]
    B --> C["Construction et tests"]
    C --> D["Conteneurisation"]
    D --> E["CI/CD"]
    E --> F["Infrastructure as Code"]
    F --> G["Orchestration"]
    G --> H["Supervision et observabilité"]
    H --> I["Amélioration continue"]
```

*Figure 1.4 — Principales familles de technologies d'un environnement DevOps.*

**Attention :** les outils ne constituent pas une méthode DevOps à eux seuls. Leur utilisation doit répondre à des besoins réels et s'inscrire dans une organisation collaborative.

---

# 8. Les métiers et les compétences DevOps

Le développement des pratiques DevOps a fait évoluer les métiers de l'informatique.

Les organisations recherchent des profils capables de comprendre les applications, les systèmes, les infrastructures et les processus d'automatisation.

## 8.1 Ingénieur DevOps

L'ingénieur DevOps contribue à automatiser et fiabiliser le cycle de livraison des applications.

Ses missions peuvent comprendre :

- La conception de pipelines CI/CD.
- La gestion des environnements Docker.
- L'automatisation des déploiements.
- L'administration des infrastructures.
- La supervision des applications.

## 8.2 Ingénieur Cloud

L'ingénieur Cloud conçoit et administre des infrastructures hébergées chez des fournisseurs Cloud.

Il travaille notamment avec :

- AWS.
- Microsoft Azure.
- Google Cloud.

Ses missions concernent la disponibilité, la sécurité, les coûts et l'évolution des infrastructures.

## 8.3 Ingénieur plateforme ou Platform Engineer

Le Platform Engineer construit des plateformes internes destinées à simplifier le travail des équipes de développement.

Il peut fournir des environnements standardisés, des modèles de déploiement et des services automatisés.

## 8.4 Administrateur systèmes et réseaux

Ce professionnel assure le fonctionnement des systèmes informatiques et des infrastructures réseau.

Ses compétences en Linux, réseaux, sécurité et administration constituent une base importante pour évoluer vers DevOps.

## 8.5 Développeur logiciel

Le développeur participe à la conception et à la réalisation des applications.

Dans une organisation DevOps, il doit également comprendre les mécanismes de test, de construction, de déploiement et de surveillance de ses applications.

## 8.6 Les compétences à développer

Pour progresser dans l'univers DevOps, plusieurs domaines sont importants :

| Domaine | Compétences et technologies |
|---|---|
| Systèmes | Linux, administration |
| Réseaux | TCP/IP, DNS, HTTP, SSH |
| Programmation | Python, Bash |
| Versioning | Git, GitHub, GitLab |
| Conteneurs | Docker, Compose |
| CI/CD | GitLab CI/CD, Jenkins |
| Infrastructure | Terraform, Ansible |
| Orchestration | Kubernetes, Helm |
| Cloud | AWS, Azure, Google Cloud |
| Supervision | Prometheus, Grafana |

Il n'est pas nécessaire de tout apprendre simultanément. Une progression structurée permet d'acquérir progressivement les compétences nécessaires.

---

# 9. Étude de cas : du développement à la mise en production

Pour comprendre concrètement l'intérêt de DevOps, prenons l'exemple d'une petite entreprise qui souhaite lancer une plateforme de formation en ligne.

Cette plateforme doit permettre aux utilisateurs de :

- Créer un compte.
- Consulter les formations.
- S'inscrire à une session.
- Accéder à leurs informations personnelles.

L'équipe de développement réalise une première version de l'application avec Python et Django.

La base de données utilisée est PostgreSQL.

L'entreprise souhaite ensuite déployer son application sur un serveur Linux.

## 9.1 Avec une organisation traditionnelle

Le développeur termine son application et transmet les fichiers à l'administrateur système.

L'administrateur doit ensuite :

1. Installer Python sur le serveur.
2. Installer les dépendances.
3. Configurer PostgreSQL.
4. Définir les variables d'environnement.
5. Configurer le serveur Web.
6. Démarrer l'application.
7. Vérifier son fonctionnement.

Si une dépendance est oubliée ou si la configuration diffère de l'environnement de développement, le déploiement peut échouer.

## 9.2 Avec une approche DevOps

Les équipes définissent un processus reproductible.

Le code est stocké dans Git.

Des tests automatisés sont exécutés après chaque modification.

Une image Docker est construite pour contenir l'application et ses dépendances.

Un pipeline CI/CD automatise les différentes étapes de validation et de livraison.

Le déploiement est réalisé selon les règles définies par l'organisation.

La supervision permet ensuite de suivre le fonctionnement de la plateforme.

### Représentation du scénario

```mermaid
flowchart TD
    A["Développeur : modification du code"] --> B["Git : dépôt du code"]
    B --> C["Pipeline CI/CD"]
    C --> D["Tests automatisés"]
    D --> E["Construction de l'image Docker"]
    E --> F["Publication de l'image"]
    F --> G["Déploiement sur le serveur"]
    G --> H["Supervision avec Prometheus et Grafana"]
    H --> I["Analyse et amélioration"]
```

*Figure 1.5 — Exemple simplifié d'une chaîne de livraison DevOps.*

Cette organisation permet de rendre les opérations plus reproductibles et de détecter plus rapidement les problèmes.

Il est important de noter que Docker, un pipeline CI/CD et un outil de supervision ne garantissent pas automatiquement la réussite d'un projet. Leur efficacité dépend de leur configuration, des tests, de la sécurité et de l'organisation des équipes.

---

# 10. Les bonnes pratiques pour débuter avec DevOps

Pour une personne qui découvre DevOps, il est préférable d'avancer progressivement.

Voici quelques recommandations :

1. Apprendre à utiliser Linux et la ligne de commande.
2. Comprendre les bases des réseaux informatiques.
3. Maîtriser Git et les principes du versioning.
4. Apprendre à automatiser des tâches avec Bash ou Python.
5. Découvrir Docker et la conteneurisation.
6. Comprendre le fonctionnement des pipelines CI/CD.
7. Découvrir l'Infrastructure as Code.
8. Apprendre les bases de Kubernetes.
9. Comprendre la supervision et la sécurité.
10. Construire progressivement des projets pratiques.

Le plus important est de pratiquer régulièrement et de comprendre le rôle de chaque technologie.

---

# 11. Synthèse du chapitre

DevOps représente une évolution importante dans la manière de concevoir, livrer et exploiter les applications informatiques.

Cette approche cherche à rapprocher les équipes de développement et d'exploitation autour d'objectifs communs.

Elle repose notamment sur :

- La collaboration.
- L'automatisation.
- L'intégration continue.
- La livraison continue.
- Le partage des responsabilités.
- L'amélioration continue.
- La surveillance des applications et des infrastructures.

Les outils tels que Git, Docker, Jenkins, GitLab CI/CD, Terraform et Kubernetes permettent de mettre en œuvre certaines de ces pratiques.

Cependant, la réussite d'une démarche DevOps dépend autant de la culture et de l'organisation que des technologies utilisées.

**Le point essentiel à retenir : DevOps ne consiste pas uniquement à automatiser des tâches. Il s'agit de construire une organisation capable de livrer des applications de manière fiable, collaborative et continue.**

---

# 12. Exercices d'évaluation

## Exercice 1 — Comprendre les concepts

Répondez aux questions suivantes :

1. Que signifie le terme DevOps ?
2. Quelle est la différence entre Development et Operations ?
3. Pourquoi une application peut-elle fonctionner sur le poste du développeur et échouer sur le serveur de production ?
4. Citez trois limites d'une organisation traditionnelle.
5. Pourquoi la collaboration est-elle importante dans DevOps ?
6. Que signifie l'intégration continue ?
7. Quelle est la différence entre livraison continue et déploiement continu ?
8. Quel est le rôle de Docker dans un environnement DevOps ?
9. Pourquoi faut-il superviser les applications ?
10. DevOps est-il uniquement un ensemble d'outils ? Justifiez votre réponse.

## Exercice 2 — Identifier les étapes du cycle DevOps

Associez chaque activité à l'étape correspondante :

| Activité | Étape DevOps |
|---|---|
| Écrire le code source | ? |
| Exécuter les tests automatisés | ? |
| Construire une image Docker | ? |
| Déployer l'application | ? |
| Surveiller la mémoire du serveur | ? |
| Organiser les fonctionnalités à développer | ? |

## Exercice 3 — Étude de situation

Une entreprise possède une application Web développée en Python.

Le développeur affirme que l'application fonctionne correctement sur son ordinateur.

Lors du déploiement sur le serveur de production, l'application ne démarre pas.

Après analyse, l'administrateur découvre que la version de Python installée sur le serveur est différente de celle utilisée pendant le développement.

Répondez aux questions :

1. Quelle est l'origine probable du problème ?
2. Pourquoi cette situation peut-elle se produire dans une organisation traditionnelle ?
3. Quelles pratiques DevOps pourraient réduire ce risque ?
4. Quel rôle pourrait jouer Docker dans cette situation ?
5. Pourquoi est-il important d'automatiser les tests et les déploiements ?

## Exercice 4 — Réflexion

Vous êtes responsable technique d'une petite entreprise qui souhaite améliorer ses mises en production.

Proposez cinq actions concrètes pour introduire progressivement une démarche DevOps.

Pour chaque action, expliquez son intérêt.

---

# 13. Pour aller plus loin

Pour approfondir les notions abordées dans ce chapitre, consultez les ressources suivantes :

- [The DevOps Handbook](https://itrevolution.com/product/the-devops-handbook-second-edition/)
- [The Agile Manifesto](https://agilemanifesto.org/iso/fr/manifesto.html)
- [Documentation officielle Git](https://git-scm.com/doc)
- [Documentation officielle Docker](https://docs.docker.com/)
- [Documentation GitLab CI/CD](https://docs.gitlab.com/ci/)

---

**Fin du chapitre 1 — Entrer dans l'univers DevOps**

*Dans le chapitre suivant, nous découvrirons Linux, son fonctionnement, ses commandes essentielles et son rôle dans les environnements DevOps.*

### Références historiques et complémentaires

- [The Agile Manifesto — History](https://agilemanifesto.org/history) : origine du Manifeste Agile.
- [Agile Alliance — The Agile Manifesto](https://agilealliance.org/agile101/the-agile-manifesto/) : valeurs et principes agiles.
- [DORA — Research](https://dora.dev/research/) : recherches sur les pratiques DevOps.
- [The DevOps Handbook](https://itrevolution.com/product/the-devops-handbook-second-edition/) : ouvrage de référence sur DevOps.
