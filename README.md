# Conception et mise en œuvre d'une approche API-First

### Spécification OpenAPI, génération de code, automatisation CI/CD et distribution de packages

![OpenAPI](https://img.shields.io/badge/OpenAPI-3.0.3-6BA539?logo=openapiinitiative&logoColor=white)
![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-Backend-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-Client-3178C6?logo=typescript&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

**Projet universitaire — Développement Web Avancé**

**Université Alioune Diop de Bambey**  
**Formation : Master 2 Systèmes d'Information**

**Réalisé par :**
- Gana FAYE
- Ibrahima Khalil DIOP

---

## Sommaire

1. [Présentation du projet](#1-présentation-du-projet)
2. [Problématique](#2-problématique)
3. [Objectifs](#3-objectifs)
4. [Comprendre l'approche API-First](#4-comprendre-lapproche-api-first)
5. [Architecture globale](#5-architecture-globale)
6. [Technologies utilisées](#6-technologies-utilisées)
7. [Organisation des dépôts](#7-organisation-des-dépôts)
8. [Contrat OpenAPI](#8-contrat-openapi)
9. [Endpoints de l'API](#9-endpoints-de-lapi)
10. [Validation du contrat](#10-validation-du-contrat)
11. [Mock Server avec Beeceptor](#11-mock-server-avec-beeceptor)
12. [Automatisation avec GitHub Actions](#12-automatisation-avec-github-actions)
13. [Génération et distribution des packages](#13-génération-et-distribution-des-packages)
14. [Intégration React et Spring Boot](#14-intégration-react-et-spring-boot)
15. [Tests et résultats](#15-tests-et-résultats)
16. [Installation et utilisation](#16-installation-et-utilisation)
17. [Captures d'écran du projet](#17-captures-décran-du-projet)
18. [Limites et perspectives](#18-limites-et-perspectives)
19. [Ressources et liens utiles](#19-ressources-et-liens-utiles)
20. [Auteurs](#20-auteurs)

---

# 1. Présentation du projet

Ce projet porte sur la conception et la mise en œuvre d'une approche **API-First** appliquée au développement d'une API REST de gestion des étudiants.

L'approche consiste à définir le contrat de l'API avant de commencer l'implémentation du frontend et du backend. Ce contrat est décrit avec la spécification **OpenAPI 3.0.3**, dans un fichier central nommé `openapi.yaml`.

À partir de ce contrat, plusieurs opérations sont automatisées :

- La validation de la spécification OpenAPI.
- La génération du code serveur et client.
- La génération des modèles réutilisables.
- La construction des packages.
- La publication des packages sur GitHub Packages.
- L'intégration des artefacts générés dans des applications React et Spring Boot.

Un serveur simulé, **Beeceptor**, est également utilisé pour permettre le développement du frontend avant la disponibilité du backend réel.

Le projet met ainsi en pratique une chaîne de développement dans laquelle le contrat API constitue la référence commune entre les différentes parties de l'application.

## Démonstration du projet

| Ressource | Accès |
|---|---|
| Présentation interactive | [Consulter la présentation](https://presentation-projet.ai.studio/) |
| Documentation de l'API | [Swagger UI / GitHub Pages](https://ganafaye.github.io/api-etudiants/) |
| Contrat OpenAPI | [openapi.yaml](https://github.com/ganafaye/api-etudiants/blob/main/openapi.yaml) |
| Dépôt principal | [api-etudiants](https://github.com/ganafaye/api-etudiants) |
| Dépôt d'intégration | [api-etudiants-integration](https://github.com/ganafaye/api-etudiants-integration) |
| Mock Server | [Beeceptor](https://oas657b0154f8ac.free.beeceptor.com) |
| Automatisation | [GitHub Actions](https://github.com/ganafaye/api-etudiants/actions) |

---

# 2. Problématique

Dans un développement classique, le frontend et le backend peuvent être conçus séparément.

Cette organisation entraîne parfois plusieurs difficultés :

- Les modèles de données sont définis indépendamment dans chaque partie.
- Les modifications effectuées côté backend doivent être répercutées manuellement côté frontend.
- La documentation de l'API peut ne pas correspondre à son implémentation réelle.
- Les équipes peuvent travailler avec des versions différentes des interfaces.
- Les erreurs d'intégration deviennent plus difficiles à détecter.

Pour répondre à ces difficultés, le projet adopte une approche API-First.

L'idée principale est de définir une interface commune avant l'implémentation. Les différentes parties du système s'appuient ensuite sur cette référence.

# 3. Objectifs

## 3.1 Objectif général

Mettre en œuvre une chaîne de développement API-First permettant de centraliser la définition d'une API REST, de générer automatiquement ses composants et de les distribuer sous forme de packages réutilisables.

## 3.2 Objectifs spécifiques

- Décrire une API REST à l'aide d'OpenAPI 3.0.3.
- Définir les endpoints, les paramètres, les modèles et les réponses HTTP.
- Valider automatiquement le contrat avec Redocly.
- Générer les composants Java et TypeScript avec OpenAPI Generator.
- Automatiser le processus à l'aide de GitHub Actions.
- Publier les packages sur GitHub Packages.
- Utiliser Beeceptor pour simuler les réponses de l'API.
- Intégrer les composants générés dans React et Spring Boot.
- Vérifier le fonctionnement des opérations CRUD.

# 4. Comprendre l'approche API-First

L'approche API-First consiste à commencer le développement par la définition du contrat d'interface de l'API.

Contrairement à une approche Code-First, dans laquelle l'API est souvent définie à partir du code backend, l'approche API-First place le contrat au centre du processus.

## 4.1 Approche Code-First

Dans une approche classique :

1. Le backend est développé en premier.
2. Les modèles et les routes sont définis dans le code.
3. Le frontend doit reproduire les modèles nécessaires.
4. Les modifications doivent être synchronisées manuellement.

## 4.2 Approche API-First

Dans notre projet :

1. Le contrat OpenAPI est défini.
2. Le contrat est validé.
3. Les composants sont générés automatiquement.
4. Les packages sont publiés.
5. Le frontend et le backend utilisent les artefacts issus du même contrat.

Le contrat devient ainsi la source de vérité commune.

# 5. Architecture globale

L'architecture du projet repose sur une chaîne de transformation allant du contrat OpenAPI jusqu'à son utilisation dans les applications.

<img width="843" height="561" alt="image" src="https://github.com/user-attachments/assets/d1de797f-1e42-4540-a3a5-7cd992a10276" />

**Figure 1 — Architecture globale de l'approche API-First.**

Le processus se déroule en plusieurs étapes :

1. **OpenAPI :** définition du contrat dans `openapi.yaml`.
2. **Validation :** vérification de la spécification avec Redocly.
3. **Génération :** production des composants avec OpenAPI Generator.
4. **Automatisation :** orchestration des opérations avec GitHub Actions.
5. **Distribution :** publication des packages sur GitHub Packages.
6. **Consommation :** intégration des packages dans React et Spring Boot.

Deux phases de communication sont distinguées :

- **Phase 1 :** React communique avec Beeceptor, qui simule les réponses de l'API.
- **Phase 2 :** React communique avec le backend Spring Boot réellement implémenté.

Beeceptor facilite donc le développement indépendant du frontend. Il ne remplace pas le backend métier.

# 6. Technologies utilisées

| Technologie | Rôle dans le projet |
|---|---|
| OpenAPI 3.0.3 | Description du contrat API |
| YAML | Format du contrat |
| Redocly CLI | Validation de la spécification |
| OpenAPI Generator 7.10.0 | Génération du code |
| GitHub Actions | Automatisation CI/CD |
| GitHub Packages | Publication des packages |
| Beeceptor | Simulation de l'API |
| Java 21 | Développement backend |
| Spring Boot | Implémentation du backend |
| Maven | Construction et gestion des dépendances Java |
| React | Développement frontend |
| TypeScript | Typage du frontend |
| npm | Gestion des dépendances JavaScript |
| Swagger UI | Exploration et test de l'API |

# 7. Organisation des dépôts

Le projet est organisé autour de deux dépôts GitHub complémentaires.

## 7.1 Dépôt principal : api-etudiants

[Accéder au dépôt principal](https://github.com/ganafaye/api-etudiants)

Ce dépôt centralise principalement :

- Le contrat OpenAPI.
- Les fichiers de configuration.
- Le workflow GitHub Actions.
- La génération des composants.
- La publication des packages.
- La documentation de l'API.

## 7.2 Dépôt d'intégration : api-etudiants-integration

[Accéder au dépôt d'intégration](https://github.com/ganafaye/api-etudiants-integration)

Ce dépôt contient les applications qui consomment les packages générés :

- Le frontend React.
- Le backend Spring Boot.
- La configuration des dépendances.
- Les éléments nécessaires aux tests d'intégration.

Cette séparation permet de distinguer la production des artefacts de leur utilisation dans les applications.

# 8. Contrat OpenAPI

Le fichier `openapi.yaml` représente le cœur du projet.

Il décrit les opérations disponibles, les paramètres, les modèles de données et les réponses HTTP attendues.

**Fichier :** [`openapi.yaml`](https://github.com/ganafaye/api-etudiants/blob/main/openapi.yaml)

## 8.1 Structure du contrat

Le contrat repose notamment sur les éléments suivants :

| Élément | Rôle |
|---|---|
| `openapi` | Version de la spécification OpenAPI |
| `info` | Informations générales sur l'API |
| `servers` | Serveurs associés à l'API |
| `tags` | Regroupement fonctionnel des opérations |
| `paths` | Définition des chemins et opérations HTTP |
| `components.schemas` | Modèles de données réutilisables |
| `components.responses` | Réponses HTTP réutilisables |

## 8.2 Modèles de données

Le contrat définit notamment les modèles suivants :

- `Etudiant`
- `EtudiantRequest`
- `ErrorResponse`
- `FieldError`

Le champ `niveau` utilise une énumération composée des valeurs :

- Licence 1
- Licence 2
- Licence 3
- Master 1
- Master 2

Ces modèles permettent de maintenir une structure commune entre les différentes technologies utilisées.

# 9. Endpoints de l'API

L'API expose cinq opérations principales pour la gestion des étudiants.

| Méthode HTTP | Endpoint | Description |
|---|---|---|
| GET | `/api/etudiants` | Récupérer la liste des étudiants |
| POST | `/api/etudiants` | Ajouter un étudiant |
| GET | `/api/etudiants/{id}` | Consulter un étudiant |
| PUT | `/api/etudiants/{id}` | Modifier un étudiant |
| DELETE | `/api/etudiants/{id}` | Supprimer un étudiant |

## 9.1 Exemple de création d'un étudiant

Requête :

```http
POST /api/etudiants
Content-Type: application/json
```

Exemple de corps JSON :

```json
{
  "nom": "Faye",
  "prenom": "Gana",
  "email": "gana@example.com",
  "niveau": "Master 2"
}
```

*Les champs exacts à envoyer doivent respecter le schéma `EtudiantRequest` du contrat OpenAPI.*

## 9.2 Exemple de consultation

```http
GET /api/etudiants
```

L'API retourne une liste d'étudiants au format JSON.

# 10. Validation du contrat

La validation permet de détecter les erreurs dans la spécification avant de lancer la génération du code.

Le projet utilise **Redocly CLI**.

La commande de validation est :

```bash
npx @redocly/cli lint openapi.yaml
```

Cette étape permet notamment de vérifier :

- La structure du document.
- La cohérence des définitions.
- Les références entre les composants.
- Les erreurs de spécification.
- Le respect des règles de validation configurées.

La validation constitue une étape importante du pipeline automatisé.

# 11. Mock Server avec Beeceptor

## 11.1 Présentation

[Beeceptor](https://beeceptor.com/) est utilisé comme serveur simulé afin de reproduire le comportement d'une API REST.

Il permet au frontend de communiquer avec des endpoints simulés et de recevoir des réponses JSON avant que le backend réel soit disponible.

**Mock Server du projet :**

[https://oas657b0154f8ac.free.beeceptor.com](https://oas657b0154f8ac.free.beeceptor.com)

## 11.2 Fonctionnement

Le fonctionnement est organisé comme suit :

1. Définition du contrat OpenAPI.
2. Configuration des règles de simulation dans Beeceptor.
3. Exposition des endpoints simulés.
4. Connexion du frontend React au Mock Server.
5. Envoi des requêtes HTTP.
6. Réception des réponses JSON.
7. Remplacement du serveur simulé par le backend réel.

## 11.3 Pourquoi utiliser Beeceptor ?

L'utilisation de Beeceptor présente plusieurs avantages :

- Développer le frontend sans attendre le backend.
- Tester les appels HTTP.
- Vérifier la structure des réponses JSON.
- Faciliter le travail en parallèle.
- Préparer l'intégration avec le backend réel.

**Important :** Beeceptor est utilisé comme outil de simulation. Il ne contient pas la logique métier du backend Spring Boot.

# 12. Automatisation avec GitHub Actions

Le processus de génération et de publication est automatisé grâce à GitHub Actions.

Le workflow principal est défini dans :

```text
.github/workflows/generate.yml
```

## 12.1 Déroulement du workflow

Le workflow repose sur un job principal nommé `generate-code`.

Il exécute successivement les étapes suivantes :

1. Récupération du dépôt.
2. Préparation de l'environnement.
3. Validation du contrat avec Redocly.
4. Génération du client TypeScript.
5. Génération des modèles Java.
6. Génération du squelette serveur Java.
7. Construction des packages.
8. Attribution d'une version dynamique.
9. Publication sur GitHub Packages.

La publication est conditionnée par le type d'événement déclencheur. Elle n'est notamment pas exécutée sur les Pull Requests.

## 12.2 Versionnement dynamique

Les packages utilisent une version dynamique basée sur les informations d'exécution du workflow.

Exemple :

```text
1.1.14-build.1
```

Cette organisation permet de distinguer les différentes générations et tentatives de publication.

## 12.3 Accès aux exécutions

Les résultats des workflows sont consultables ici :

[Voir les exécutions GitHub Actions](https://github.com/ganafaye/api-etudiants/actions)

# 13. Génération et distribution des packages

À partir du contrat OpenAPI, trois artefacts principaux sont générés.

## 13.1 Package serveur : api-etudiants-server

**Technologie :** Java / Spring / Maven

Ce package représente un squelette de serveur généré automatiquement à partir du contrat.

Il fournit une base de code correspondant aux opérations définies dans OpenAPI.

Il est important de distinguer cet artefact du backend métier Spring Boot développé dans le dépôt d'intégration.

## 13.2 Package modèles : api-etudiants-models

**Technologie :** Java / Maven

Ce package contient les modèles Java générés à partir du contrat.

Il permet notamment de partager les structures de données entre les composants Java.

Il est consommé par le backend Spring Boot du projet.

## 13.3 Package client : @ganafaye/api-etudiants-client

**Technologie :** TypeScript / npm

Ce package contient le client HTTP et les modèles TypeScript générés.

Il est utilisé par le frontend React pour communiquer avec l'API.

## 13.4 Synthèse des artefacts

| Package | Écosystème | Utilisation |
|---|---|---|
| `api-etudiants-server` | Maven / Java | Squelette de serveur généré |
| `api-etudiants-models` | Maven / Java | Modèles Java réutilisables |
| `@ganafaye/api-etudiants-client` | npm / TypeScript | Client HTTP utilisé par React |

La génération et la publication permettent de réutiliser les mêmes définitions de données dans plusieurs applications sans recopier manuellement les modèles.

# 14. Intégration React et Spring Boot

Le dépôt d'intégration met en pratique la consommation des packages produits par le dépôt principal.

## 14.1 Frontend React

Le frontend utilise le package :

```text
@ganafaye/api-etudiants-client
```

Ce client facilite les appels HTTP vers les endpoints de l'API et permet d'utiliser les modèles TypeScript générés.

## 14.2 Backend Spring Boot

Le backend Spring Boot utilise le package :

```text
api-etudiants-models
```

Il implémente les opérations de l'API et réutilise les modèles Java générés.

Le stockage des étudiants est réalisé en mémoire à l'aide de :

```java
ConcurrentHashMap<Long, Etudiant>
AtomicLong
```

**Le backend de cette démonstration ne repose pas sur une base de données.**

## 14.3 Transition entre Beeceptor et Spring Boot

L'intégration est réalisée en deux phases.

**Phase 1 — Simulation**

```text
React → Beeceptor → Réponses JSON simulées
```

Le frontend peut être développé et testé indépendamment du backend.

**Phase 2 — Backend réel**

```text
React → API REST → Spring Boot
```

Le frontend est ensuite connecté au backend réellement implémenté.

Cette organisation illustre l'intérêt de l'approche API-First pour faciliter le développement parallèle.

# 15. Tests et résultats

Les tests ont permis de vérifier les principales opérations CRUD du backend Spring Boot.

## 15.1 Résultats des tests HTTP

| Opération | Résultat attendu | Résultat obtenu |
|---|---|---|
| Récupération de la liste | 200 OK | Réussi |
| Création d'un étudiant | 201 Created | Réussi |
| Consultation par identifiant | 200 OK | Réussi |
| Consultation d'un identifiant inexistant | 404 Not Found | Réussi |
| Modification d'un étudiant | 200 OK | Réussi |
| Suppression d'un étudiant | 204 No Content | Réussi |
| Consultation après suppression | 404 Not Found | Réussi |

## 15.2 Documentation interactive

Le backend expose également les ressources de documentation suivantes :

- Swagger UI : interface interactive permettant d'explorer et de tester les endpoints.
- `/v3/api-docs` : document de description de l'API généré par Springdoc.

Ces ressources facilitent la vérification du comportement de l'API.

# 16. Installation et utilisation

Le projet est organisé en deux dépôts. Il faut donc distinguer la récupération du contrat et la récupération des applications d'intégration.

## 16.1 Cloner le dépôt principal

```bash
git clone https://github.com/ganafaye/api-etudiants.git
cd api-etudiants
```

Le dépôt principal contient le contrat OpenAPI et les fichiers associés à la chaîne de génération.

## 16.2 Vérifier le contrat

Il est possible de lancer la validation localement avec :

```bash
npx @redocly/cli lint openapi.yaml
```

## 16.3 Consulter le workflow

<img width="502" height="268" alt="image" src="https://github.com/user-attachments/assets/2e17c600-db3f-41ca-9412-5bae19ffd8d2" />

Accéder à :

Les exécutions permettent de suivre les étapes de validation, de génération, de construction et de publication.

## 16.4 Cloner le dépôt d'intégration

```bash
git clone https://github.com/ganafaye/api-etudiants-integration.git
cd api-etudiants-integration
```

Le dépôt d'intégration contient les applications React et Spring Boot.

Les instructions de lancement propres à chaque application sont à consulter dans leur documentation et leurs fichiers de configuration.

**Prérequis généraux :**

- Java 21.
- Maven.
- Node.js et npm.
- Accès aux packages GitHub nécessaires.
- Configuration des accès au registre GitHub Packages lorsque cela est requis.




## 17.1 Architecture globale

<img width="1536" height="1024" alt="Architecture API-first _ Simulation et intégration" src="https://github.com/user-attachments/assets/98f5f914-0b58-4844-91dd-2cee3a3008a1" />

*Figure 1 — Vue d'ensemble de l'architecture API-First.*

## 17.2 Contrat OpenAPI

<img width="430" height="404" alt="image" src="https://github.com/user-attachments/assets/b53eceba-37dd-44d7-8e48-47fdd13c636e" />

*Figure 2 — Structure du contrat OpenAPI dans le fichier openapi.yaml.*

## 17.3 Validation Redocly

<img width="443" height="353" alt="image" src="https://github.com/user-attachments/assets/b4e6b6a5-912b-4dce-8a64-de2fc08535dd" />

*Figure 3 — Résultat de la validation du contrat avec Redocly CLI.*

## 17.4 Mock Server Beeceptor

<img width="980" height="490" alt="image" src="https://github.com/user-attachments/assets/52eda2a9-10b6-406b-8843-e67a1c28d4d6" />

*Figure 4 — Configuration du serveur simulé et des endpoints.*

## 17.5 Pipeline GitHub Actions

<img width="901" height="592" alt="image" src="https://github.com/user-attachments/assets/54c3b4be-a97c-4ab7-807a-c7bfdf3249c3" />

*Figure 5 — Exécution du workflow de génération et de publication.*

## 17.6 Génération des packages

<img width="980" height="494" alt="image" src="https://github.com/user-attachments/assets/0d941466-cc65-4cfb-9fe9-be80abbf30d7" />

*Figure 6 — Génération des composants serveur, modèles et client.*

## 17.7 Publication GitHub Packages

![GitHub Packages](docs/images/github-packages.png)

*Figure 7 — Packages publiés dans GitHub Packages.*

## 17.8 Frontend React

<img width="1293" height="594" alt="WhatsApp Image 2026-12-08 at 12 35 54" src="https://github.com/user-attachments/assets/ee8220be-2434-4305-9608-fb39116d5e62" />


*Figure 8 — Interface de l'application React.*

## 17.9 Backend Spring Boot
<img width="980" height="492" alt="image" src="https://github.com/user-attachments/assets/e2eb9f68-a3f1-481a-8623-10782692ae6b" />

*Figure 9 — Backend Spring Boot et intégration des modèles générés.*

## 17.10 Swagger UI

<img width="729" height="387" alt="image" src="https://github.com/user-attachments/assets/ee841e5a-55ea-4b87-ab07-e1fddd062abe" />


*Figure 10 — Documentation interactive des endpoints de l'API.*

## 17.11 Tests CRUD

![Tests CRUD](docs/images/tests-crud.png)

*Figure 11 — Résultats des tests des opérations CRUD.*

# 18. Limites et perspectives

## 18.1 Limites

Certaines limites ont été identifiées au cours de la réalisation :

- La qualité du code généré dépend directement de la qualité du contrat OpenAPI.
- Le code généré nécessite une intégration dans le contexte réel de l'application.
- La compatibilité entre les versions des packages doit être maîtrisée.
- Le backend de démonstration utilise actuellement un stockage en mémoire.
- Beeceptor ne remplace pas l'implémentation métier du backend.

## 18.2 Perspectives

Plusieurs améliorations pourraient être envisagées :

- Ajouter des tests automatisés de contrat.
- Renforcer les tests d'intégration frontend/backend.
- Mettre en place une gestion avancée de compatibilité des versions.
- Améliorer le contrôle qualité du pipeline CI/CD.
- Ajouter une véritable couche de persistance au backend.
- Étendre la génération à d'autres API et à d'autres langages.

# 19. Ressources et liens utiles

## Ressources du projet

| Ressource | Lien |
|---|---|
| Dépôt principal | [GitHub — api-etudiants](https://github.com/ganafaye/api-etudiants) |
| Dépôt d'intégration | [GitHub — api-etudiants-integration](https://github.com/ganafaye/api-etudiants-integration) |
| Contrat OpenAPI | [openapi.yaml](https://github.com/ganafaye/api-etudiants/blob/main/openapi.yaml) |
| Documentation API | [GitHub Pages](https://ganafaye.github.io/api-etudiants/) |
| GitHub Actions | [Workflows](https://github.com/ganafaye/api-etudiants/actions) |
| Mock Server | [Beeceptor](https://oas657b0154f8ac.free.beeceptor.com) |
| Présentation | [Présentation interactive](https://presentation-projet.ai.studio/) |

## Documentation des technologies

- [OpenAPI Specification](https://spec.openapis.org/oas/v3.0.3)
- [Redocly CLI](https://redocly.com/docs/cli)
- [OpenAPI Generator](https://openapi-generator.tech/)
- [GitHub Actions](https://docs.github.com/en/actions)
- [GitHub Packages](https://docs.github.com/en/packages)
- [Beeceptor](https://beeceptor.com/docs/)
- [React](https://react.dev/)
- [TypeScript](https://www.typescriptlang.org/docs/)
- [Spring Boot](https://docs.spring.io/spring-boot/index.html)
- [Maven](https://maven.apache.org/guides/)

# 20. Auteurs

Projet réalisé dans le cadre du cours de Développement Web Avancé.

**Université Alioune Diop de Bambey**  
**Master 2 — Systèmes d'Information**

| Auteur | Contribution |
|---|---|
| Gana FAYE | Conception, spécification, génération et intégration |
| Ibrahima Khalil DIOP | Conception et réalisation du projet |

---

*Projet universitaire — Conception et mise en œuvre d'une approche API-First.*
