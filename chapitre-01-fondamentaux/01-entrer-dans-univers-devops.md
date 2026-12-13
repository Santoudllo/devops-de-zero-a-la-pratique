# Chapitre 1 — Entrer dans l’univers DevOps

> Comprendre pourquoi DevOps est né, ce qu’il change, et construire une première chaîne de livraison miniature.

## Objectifs pédagogiques

À la fin de ce chapitre, vous serez capable de :

- expliquer ce qu’est DevOps, et ce qu’il n’est pas ;
- décrire les limites de la séparation entre développement et exploitation ;
- situer les grandes étapes de l’histoire du mouvement ;
- citer les principes CALMS et les cinq métriques DORA ;
- distinguer intégration, livraison et déploiement continus ;
- parcourir les huit étapes du cycle DevOps ;
- exécuter un premier pipeline pour le projet SANTOULILA.

**Prérequis :** savoir utiliser un ordinateur. Le travail pratique de la section 8 demande un terminal Bash et Python 3 (Linux, macOS ou WSL sous Windows). Vous pouvez le lire maintenant et l’exécuter après le chapitre 2.

---

## 1. Vendredi, 18 heures, chez SANTOULILA

SANTOULILA est le projet fil rouge de ce livre : vous la suivrez de sa conception jusqu’à son exploitation.

Awa, développeuse, vient de terminer un indicateur qui signale si le service répond rapidement. Sur son ordinateur, tout fonctionne. Elle envoie une archive du code à Karim, responsable des serveurs, avec ce message : « C’est prêt, tu peux mettre en production. »

Karim installe la nouvelle version. L’application ne démarre pas : il manque une variable de configuration dont personne ne lui a parlé. Le service est indisponible.

- Awa répond : « Pourtant, ça marche sur ma machine. »
- Karim répond : « En tout cas, ça ne marche pas sur la mienne. »

Aucun des deux n’a mal fait son métier. Le problème se trouve **entre** eux : des informations qui ne circulent pas, des étapes manuelles et aucune vérification commune. C’est ce problème que DevOps cherche à résoudre.

*Cette situation est fictive, mais très représentative.*

## 2. Qu’est-ce que DevOps ?

Le mot associe **Dev** (*Development*, le développement) et **Ops** (*Operations*, l’exploitation).

- Le **développement** conçoit et réalise les applications.
- L’**exploitation** les installe, les fait fonctionner, les surveille et les maintient.

**DevOps est une démarche qui associe une culture, des pratiques et des outils pour livrer et exploiter des logiciels de manière rapide et fiable.** Elle repose sur une responsabilité partagée, de l’idée jusqu’à la production.

| DevOps n’est pas… | DevOps est… |
|---|---|
| un logiciel que l’on installe | une manière de travailler |
| un langage de programmation | un ensemble de pratiques |
| uniquement le métier d’une personne | une responsabilité d’équipe |
| Docker, Jenkins ou Kubernetes | une démarche que ces outils peuvent soutenir |
| la suppression des contrôles | des contrôles automatisés et répétables |

> **À retenir :** une équipe peut utiliser Kubernetes sans faire du DevOps, et progresser en DevOps sans Kubernetes.

## 3. Le problème : deux équipes, deux objectifs

Dans une organisation traditionnelle, le travail passe d’une équipe à l’autre : le métier exprime le besoin, les développeurs codent, les testeurs vérifient, puis l’exploitation déploie.

![Le mur de la confusion entre Dev et Ops](images/fig-1-1-mur-de-la-confusion.svg)

*Figure 1.1 — Le « mur de la confusion ».*

Les deux objectifs sont légitimes. Les développeurs doivent faire évoluer le produit ; l’exploitation doit protéger le service. Mais si chacun est évalué uniquement sur le sien, chaque changement devient une source de tension.

| Difficulté | Ce qui se passe | Exemple chez SANTOULILA |
|---|---|---|
| Communication | Les contraintes de chacun sont mal connues | Karim ignore qu’une nouvelle variable est requise |
| Déploiement manuel | Un oubli suffit à tout bloquer | Un fichier n’est pas copié |
| Environnements différents | Le code se comporte autrement ailleurs | Versions de Python différentes |
| Détection tardive | La correction coûte plus cher | Le bug est découvert par un utilisateur |
| Manque de visibilité | On cherche un coupable plutôt qu’une cause | « C’est le code ! » « Non, c’est le serveur ! » |

## 4. D’où vient DevOps ?

![Frise historique du mouvement DevOps](images/fig-1-2-frise-historique.svg)

*Figure 1.2 — Les grandes dates.*

- **2001 :** dix-sept praticiens publient le Manifeste Agile. Il valorise les interactions, le logiciel opérationnel, la collaboration avec le client et l’adaptation au changement.
- **2008 :** à la conférence Agile de Toronto, Patrick Debois et Andrew Shafer échangent sur l’« Agile Infrastructure ».
- **Juin 2009 :** à la conférence Velocity, John Allspaw et Paul Hammond présentent *10+ Deploys Per Day: Dev and Ops Cooperation at Flickr*.
- **Octobre 2009 :** Patrick Debois organise les premiers DevOpsDays à Gand. Le terme « DevOps » se diffuse à partir de cet événement.
- **Depuis 2010 :** le mouvement s’étend avec l’intégration continue, l’Infrastructure as Code, les conteneurs et le Cloud.

### Agile et DevOps

| | Agile | DevOps |
|---|---|---|
| Préoccupation | Construire le bon produit, par itérations | Le livrer et l’exploiter de manière fiable |
| Périmètre principal | Besoin et développement | De l’idée à la production, puis au retour d’expérience |

DevOps ne remplace pas Agile : il en prolonge la logique jusqu’à la production.

## 5. Les principes : le modèle CALMS

Le modèle **CALMS** est un moyen simple de retenir les cinq piliers d’une démarche DevOps.

| Lettre | Pilier | En pratique | Question à se poser |
|---|---|---|---|
| **C** | Culture | Collaboration, droit à l’erreur, analyse sans recherche de coupable | Après un incident, cherche-t-on une cause ou un responsable ? |
| **A** | Automatisation | Tests, constructions et déploiements répétables | Quelle tâche refait-on à la main chaque semaine ? |
| **L** | *Lean* | Petits changements, moins d’attente et de gaspillage | Combien de temps un code terminé attend-il ? |
| **M** | Mesure | Décider à partir de faits | Sait-on combien de déploiements échouent ? |
| **S** | *Sharing* (partage) | Documentation, outils et connaissances communs | Une seule personne sait-elle déployer ? |

L’automatisation ne supprime pas le jugement humain : elle libère du temps pour la conception, la revue et l’analyse.

### La sécurité dès le départ : DevSecOps

La sécurité ne doit pas être un contrôle ajouté à la veille de la mise en production. Le terme **DevSecOps** désigne son intégration à chaque étape. Premier réflexe, valable dès aujourd’hui : **ne jamais écrire un mot de passe ou une clé secrète dans un dépôt Git.**

### DevOps, SRE et Platform Engineering

- **SRE** (*Site Reliability Engineering*), formalisé chez Google, applique les méthodes du génie logiciel à l’exploitation, avec des objectifs de fiabilité mesurables.
- Le **Platform Engineering** construit une plateforme interne qui permet aux développeurs de déployer de façon autonome et standardisée.

Ces approches complètent DevOps ; elles ne le rendent pas obsolète.

## 6. Le cycle de vie DevOps

On représente le cycle par une boucle en forme d’infini : chaque livraison prépare la suivante.

![La boucle DevOps en huit étapes](images/fig-1-3-boucle-devops.svg)

*Figure 1.3 — La boucle DevOps.*

| Étape | Question | Résultat | Exemples d’outils |
|---|---|---|---|
| **Plan** | Que faut-il faire ? | Tâches priorisées | Jira, GitLab Issues |
| **Code** | Comment le réaliser ? | Code versionné | Git, VS Code |
| **Build** | Comment l’assembler ? | Artefact ou image | Maven, npm, Docker |
| **Test** | Fonctionne-t-il ? | Rapport de tests | Pytest, JUnit, Selenium, SonarQube |
| **Release** | Quelle version livrer ? | Version identifiée et publiée | Registre d’images, GitLab Releases |
| **Deploy** | Comment l’installer ? | Application à jour | Ansible, Helm, Kubernetes |
| **Operate** | Comment la faire tourner ? | Service disponible | Linux, Kubernetes |
| **Monitor** | Comment se comporte-t-elle ? | Mesures et alertes | Prometheus, Grafana, OpenSearch |

Un **artefact** est le produit d’une construction : une archive, un paquet ou une image de conteneur. Le principe à retenir : on construit l’artefact **une seule fois**, puis on déploie ce même artefact dans chaque environnement.

Les environnements habituels sont le **développement**, la **recette** (ou préproduction), qui ressemble à la production, et la **production**, utilisée par les clients.

## 7. CI/CD et mesure de la performance

### 7.1 Trois pratiques à ne pas confondre

![Comparaison entre CI, livraison continue et déploiement continu](images/fig-1-4-ci-cd.svg)

*Figure 1.4 — Jusqu’où va l’automatisation ?*

- **Intégration continue (*Continuous Integration*) :** les développeurs intègrent souvent leurs modifications dans un dépôt partagé. Chaque intégration est vérifiée automatiquement.
- **Livraison continue (*Continuous Delivery*) :** chaque version validée est prête à être déployée. La mise en production reste une décision humaine.
- **Déploiement continu (*Continuous Deployment*) :** chaque modification qui passe tous les contrôles part automatiquement en production.

Le déploiement continu n’est pas un objectif obligatoire. Il exige des tests solides, une bonne supervision et un retour arrière (*rollback*) maîtrisé.

### 7.2 Les cinq métriques DORA

Le programme de recherche **DORA** (*DevOps Research and Assessment*) propose cinq mesures de la performance de livraison.

| Métrique | Question | Famille |
|---|---|---|
| Délai de mise en production d’un changement (*change lead time*) | Combien de temps entre le commit et la production ? | Débit |
| Fréquence de déploiement (*deployment frequency*) | À quel rythme déploie-t-on ? | Débit |
| Temps de récupération après un déploiement raté (*failed deployment recovery time*) | En combien de temps rétablit-on la situation ? | Débit |
| Taux d’échec des changements (*change fail rate*) | Quelle part des déploiements exige une intervention immédiate ? | Instabilité |
| Taux de retouche des déploiements (*deployment rework rate*) | Quelle part des déploiements est imprévue, à la suite d’un incident ? | Instabilité |

Les travaux de DORA montrent que vitesse et stabilité vont généralement de pair. Ces mesures servent à une équipe à **progresser** sur une application donnée, pas à classer des personnes.

## 8. Travaux pratiques : votre premier pipeline

Vous allez reproduire le problème d’Awa et Karim, puis automatiser les vérifications. Aucun outil à installer en dehors de Python 3 et Bash.

### 8.1 Préparer le projet

```bash
mkdir santoulila-tp
cd santoulila-tp
```

Créez le fichier `app.py` :

```python
import os


def etat_service(temps_ms):
    """Retourne OK jusqu’à 500 ms de temps de réponse, LENT au-delà."""
    return "OK" if temps_ms <= 500 else "LENT"


if __name__ == "__main__":
    environnement = os.environ["SANTOULILA_ENV"]
    print(f"SANTOULILA [{environnement}] : {etat_service(120)}")
```

### 8.2 Reproduire l’erreur

```bash
python3 app.py
```

Le programme échoue avec `KeyError: 'SANTOULILA_ENV'` : la configuration attendue est absente. Fournissez-la :

```bash
SANTOULILA_ENV=dev python3 app.py
```

Résultat attendu : `SANTOULILA [dev] : OK`.

### 8.3 Écrire les tests

Créez le fichier `test_app.py` :

```python
import unittest

from app import etat_service


class TestEtatService(unittest.TestCase):
    def test_limite_acceptee(self):
        self.assertEqual(etat_service(500), "OK")

    def test_service_lent(self):
        self.assertEqual(etat_service(501), "LENT")


if __name__ == "__main__":
    unittest.main()
```

### 8.4 Automatiser

Créez le fichier `pipeline.sh`. La ligne `set -euo pipefail` arrête le script à la première commande qui échoue.

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "1/4 - Vérification de la syntaxe"
python3 -m py_compile app.py test_app.py

echo "2/4 - Tests automatisés"
python3 -m unittest -q

echo "3/4 - Construction de l'archive"
mkdir -p dist
tar -czf dist/santoulila.tar.gz app.py

echo "4/4 - Déploiement dans un dossier de simulation"
mkdir -p production
tar -xzf dist/santoulila.tar.gz -C production
SANTOULILA_ENV=simulation python3 production/app.py
```

Lancez-le :

```bash
bash pipeline.sh
```

Les quatre étapes s’enchaînent et se terminent par `SANTOULILA [simulation] : OK`.

La configuration est maintenant **écrite dans le processus** au lieu de rester dans la tête d’Awa.

### 8.5 Casser volontairement

Dans `app.py`, remplacez `temps_ms <= 500` par `temps_ms < 500`, puis relancez le pipeline. Le test `test_limite_acceptee` échoue (`'LENT' != 'OK'`) et le script s’arrête à l’étape 2. **L’erreur n’atteint pas la production.** Corrigez le code et relancez.

### 8.6 Erreurs fréquentes

| Message | Cause probable | Solution |
|---|---|---|
| `python3: command not found` | Python n’est pas installé ou pas accessible | Installer Python 3 |
| `$'\r': command not found` | Fin de ligne Windows dans le script | Enregistrer le fichier au format LF |
| `ModuleNotFoundError: No module named 'app'` | Mauvais dossier ou fichier mal nommé | Vérifier avec `pwd` et `ls` |

> **Limites de l’exercice :** ce script est lancé à la main, sur votre machine. Une vraie chaîne CI/CD se déclenche à chaque *push*, sur un environnement dédié. Vous la construirez aux chapitres 10 et 11.

## 9. La suite du parcours : faire évoluer SANTOULILA

| Étape du projet | Ce que vous ferez | Chapitres |
|---|---|---|
| Conception | Comprendre les besoins, définir l’architecture, organiser le projet | 1 |
| Développement | Écrire le code et les fonctionnalités | 2 à 4 (socle technique) |
| Gestion de versions | Versionner et collaborer avec Git et GitLab | 5 et 6 |
| Conteneurisation et données | Docker, Compose et PostgreSQL | 7 à 9 |
| Intégration continue et qualité | Automatiser les tests, analyser le code avec SonarQube | 10 à 12 |
| CI/CD | Construire des pipelines GitLab CI/CD et Jenkins | 11 et 12 |
| Infrastructure as Code | Terraform et Ansible | 13 |
| Orchestration et GitOps | Kubernetes, Helm, synchronisation des environnements | 14 et 15 |
| Supervision et observabilité | Prometheus et Grafana | 16 |

![Chaîne DevOps de SANTOULILA associée aux chapitres](images/fig-1-5-chaine-santoulila.svg)

*Figure 1.5 — La chaîne que vous construirez.*

N’essayez pas d’apprendre tous ces outils en même temps. Chacun répond à un problème précis : commencez toujours par comprendre ce problème.

## 10. Les métiers

| Métier | Mission principale | Base importante |
|---|---|---|
| Ingénieur DevOps | Automatiser et fiabiliser la livraison | Linux, CI/CD, conteneurs |
| Ingénieur Cloud | Concevoir et administrer des infrastructures Cloud | Réseaux, sécurité, maîtrise des coûts |
| Ingénieur SRE | Garantir la fiabilité des services | Programmation, supervision, gestion d’incidents |
| Platform Engineer | Construire la plateforme interne des développeurs | Kubernetes, IaC, expérience développeur |
| Développeur | Créer l’application et contribuer à son exploitation | Git, tests, conteneurs |
| Administrateur systèmes et réseaux | Faire fonctionner systèmes et réseaux | Excellent point de départ vers DevOps |

Les intitulés et les périmètres varient fortement d’une entreprise à l’autre : lisez les missions, pas seulement le titre.

## Synthèse

- DevOps rapproche développement et exploitation autour d’une responsabilité commune.
- Les outils soutiennent la démarche, mais ne la remplacent pas.
- **CALMS** : culture, automatisation, *lean*, mesure, partage.
- La boucle relie planification, développement, livraison, exploitation et retour d’information.
- La livraison continue garde une décision humaine avant la production ; le déploiement continu l’automatise.
- Les métriques DORA observent à la fois le débit et l’instabilité.
- Une erreur détectée tôt coûte généralement moins cher à corriger.

## Exercices

### Exercice 1 — Vérifier ses connaissances

1. Expliquez DevOps en deux phrases à une personne non informaticienne.
2. Pourquoi les objectifs de Dev et d’Ops peuvent-ils entrer en tension ?
3. Que signifie chaque lettre de CALMS ?
4. Quelle est la différence entre livraison continue et déploiement continu ?
5. Citez les cinq métriques DORA.

### Exercice 2 — Placer les activités dans la boucle

Associez chaque activité à une étape : écrire du code, lancer les tests, construire une image, installer une version, surveiller la mémoire, prioriser les fonctionnalités, publier une version dans un registre, restaurer une sauvegarde.

### Exercice 3 — Analyser un incident

Chez SANTOULILA, l’application fonctionne avec Python 3.12 sur le poste d’Awa, mais le serveur utilise une version plus ancienne. L’application ne démarre pas.

1. Quelle est la cause technique probable ?
2. Quel problème d’organisation a permis à cette erreur d’atteindre la production ?
3. Proposez une réponse technique et une réponse organisationnelle.

### Exercice 4 — Étendre le pipeline

Ajoutez une règle : un temps de réponse négatif doit provoquer une `ValueError`. Écrivez **d’abord** le test, constatez son échec, puis modifiez `app.py`.

## Pour aller plus loin

- [Le Manifeste Agile](https://agilemanifesto.org/iso/fr/manifesto.html)
- [Histoire du Manifeste Agile](https://agilemanifesto.org/history.html)
- [DORA — Les métriques de performance de livraison](https://dora.dev/guides/dora-metrics/)
- [The DevOps Handbook](https://itrevolution.com/product/the-devops-handbook-second-edition/)
- [Les livres SRE de Google](https://sre.google/books/)
- [Documentation Git](https://git-scm.com/doc), [Docker](https://docs.docker.com/) et [GitLab CI/CD](https://docs.gitlab.com/ci/)

---

*Chapitre suivant : Linux, ses commandes essentielles et son rôle dans les environnements DevOps.*
