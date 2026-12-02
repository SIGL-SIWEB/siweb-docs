---
layout: "default"
title: "Stack et starter proposés"
section: "developpement"
status: "Proposition"
owner: "Tech lead SiWeb"
reviewed: "2026-10-19"
reference: "Proposition Express testée localement le 19 octobre 2026"
verification: "Génération, contrôles et conteneur isolés ; adoption et plateforme non approuvées"
---

# Stack et starter proposés

Cette base Express est préparée à la demande de l'équipe. Elle attend la décision du tech lead avant de devenir la règle des nouveaux services. Elle ne modifie ni le runtime ni le framework des services existants.

## Une base concrète à évaluer

| Élément | Proposition vérifiée |
| --- | --- |
| Runtime / gestionnaire | Node 24.22.0 / npm 11.19.1 |
| Langage / HTTP | TypeScript 5.9.3 strict, modules NodeNext / Express 5.3.0 |
| Authentification | JOSE 6.2.12, JWT RS256, issuer/audience/expiration/sujet et scope vérifiés |
| Qualité | ESLint 9.39.5, typescript-eslint 8.71.2, tests natifs Node sur le JavaScript compilé |
| Livraison locale | Docker multi-stage, runtime non-root, dépendances de production seulement ; image de base épinglée par digest |
| Données | Aucun SQL, stockage ou queue imposé sans besoin |

Le lockfile, `.nvmrc`, la configuration et le Dockerfile dans le [starter source](https://github.com/SIGL-SIWEB/local-environment/tree/main/templates/backend-service) font autorité sur les fichiers exécutables (accès privé). Les versions et leur support sont à revoir lors d'une mise à jour, d'une alerte de sécurité et avant chaque passation. [Node 24 est une branche LTS](https://nodejs.org/en/about/previous-releases) ; les anciennes configurations Node 18/20 appellent une décision de migration distincte. Lire les [changements Express 5](https://expressjs.com/en/guide/migrating-5.html) avant de migrer une API Express 4.

Le starter sépare construction de l'application, configuration, vérification JWT et démarrage/arrêt du processus. Une route de démonstration teste validation, permissions et erreurs. Les [repères backend](patterns/backend.md), [API](patterns/api.md) et [tests](patterns/testing.md) définissent les attentes partagées ; les contrats et commandes du service restent dans son dépôt.

## Créer une instance locale

Depuis un checkout propre du dépôt source à une révision relue contenant le starter :

```sh
SIWEB_SOURCE_SHA="$(git rev-parse HEAD)"
python3 scripts/create-service.py example-api ../example-api --revision "$SIWEB_SOURCE_SHA"
cd ../example-api
npm ci
npm run verify
```

Utiliser Node/npm de la proposition pour ces commandes. Le nom doit être en minuscules avec tirets, au plus 63 caractères ; la destination ne doit pas exister. Le générateur ne crée ni dépôt distant ni dépôt Git, n'installe rien et ne change aucun sous-module. Il exclut dépendances, sorties compilées, `.git`, caches et environnements réels. `TEMPLATE_SOURCE.json` conserve le SHA fourni et une empreinte du contenu source. Un aperçu depuis des sources non committées ne certifie pas cette révision.

Suivre ensuite le README généré et sa configuration fictive. Les tests signent des jetons éphémères et utilisent HTTP loopback ; aucun serveur d'identité, SQL, email ou bucket réel n'est requis. Les sondes du conteneur ne prouvent pas qu'un utilisateur réel peut se connecter. Le port hôte Compose 3100 est local et reste à vérifier pour tout ajout à la composition commune.

## Maintenir les contrôles et les instances

Le CI du starter vérifie une instance générée depuis le lockfile puis construit et exerce son image sans publication. Son Dockerfile exécute `npm run verify` avant de produire le runtime ; un test volontairement en échec a empêché la production de l'image dans l'exercice local.

Le workflow partagé existant `reusable-backend.yml` propose `strict-checks: true`, `run-tests: true`, `node-version-exact: '24.22.0'` et `test-command: 'npm test'`. Le mode strict refuse l'absence de tests et attend l'audit avant de publier. Ses sorties comprennent `image-digest`, et l'image porte le SHA source. Les consommateurs doivent épingler le **SHA complet relu du workflow**, vérifier l'accès Actions entre dépôts privés et les règles de publication de l'environnement. Le mode historique reste compatible ; son audit ne devient pas bloquant automatiquement. Ce workflow peut publier sur les branches de livraison : son adoption exige la revue du [contrat de livraison](deployment.md), pas un copier-coller pour tester.

Une correction du modèle profite aux futures générations. Pour une instance existante, ouvrir un PR qui applique les changements utiles, conserve son métier, vérifie les différences et met à jour sa provenance de migration ; ne pas écraser le dépôt avec le générateur. Une mise à jour du workflow partagé exige aussi un PR qui change le SHA épinglé et répète les contrôles du service.

## Décision et exceptions

Le tech lead doit accepter les versions/conventions, le rattachement de l'identité, la maintenance et les conditions de mise à jour. Une exception indique le besoin, le rôle responsable, la vérification de remplacement et son déclencheur de réexamen ; elle reste dans la décision du service. Les services historiques conservent leur tooling pour cette livraison, sans être certifiés conformes à cette proposition.

Un parcours métier connecté avec comptes/données synthétiques approuvés, le déploiement nonproduction et la reprise avec SiOps restent à exercer. Le [parcours nouveau service](new-service.md) et l'[exercice de transmission](../transmission/acceptation.md) organisent ces acceptations.


---

Source de cette publication : [révision `fff014c96a9d8b8400e87fe31c012e0035cd1697`](https://github.com/SIGL-SIWEB/local-environment/blob/fff014c96a9d8b8400e87fe31c012e0035cd1697/docs/developpement/stack.md). [Modifier la source](https://github.com/SIGL-SIWEB/local-environment/edit/main/docs/developpement/stack.md) (accès au dépôt privé requis).
