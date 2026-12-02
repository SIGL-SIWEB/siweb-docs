---
layout: "default"
title: "Contribuer au projet"
section: "developpement"
status: "Brouillon"
owner: "SiWeb"
reviewed: "2026-10-19"
reference: "Règles de contribution approuvées ; racine ece6952 ; références de services datées dans leurs fiches"
verification: "Revue documentaire ; comptes de revue des pilotes confirmés, protections et parcours applicatif à confirmer"
---

# Contribuer au projet

Chaque changement part d'un ticket Linear et suit le [flow de travail](workflow.md), du triage à la production.

## Responsabilités de l'équipe

Chaque équipe annuelle comprend un PO, un tech lead et trois ou quatre développeurs. Le PO définit les priorités, les règles métier et les exemples d'acceptation ; le tech lead définit les standards et arbitre les changements techniques sensibles. Les développeurs investiguent, implémentent, testent, documentent et relisent les changements.

L'auteur reste responsable de comprendre et vérifier le code produit avec Claude Code ou Codex. Une réponse d'agent ne constitue pas une preuve de test ou de validation métier.

## Un sujet prêt à démarrer

La demande précise le problème, l'utilisateur et son rôle, le comportement attendu, les exclusions de périmètre et des exemples d'acceptation observables. L'investigation identifie les dépôts touchés, producteurs/consommateurs, contraintes de données et questions ouvertes. Une règle métier incertaine est soumise au PO avant d'être transformée en comportement.

Un correctif local suit une investigation courte. Un nouveau service, une évolution de contrat, de schéma ou de droits exige une décision technique et un ordre d'intégration explicites. Utiliser le [guide de nouveau service](new-service.md) et les [repères de code](patterns/backend.md).

## Relecture et définition de terminé

Une contribution est prête à être intégrée lorsque :

- les exemples d'acceptation sont satisfaits ou les limites restantes sont explicites ;
- l'auteur a relu le diff et fournit les commandes, résultats, prérequis et contrôles non exécutés selon la [matrice de vérification](../agents/verification.md) ;
- les régressions pertinentes couvrent le comportement, notamment les permissions et l'accès aux données d'un autre utilisateur ou d'une autre promotion ;
- contrats, configuration, documentation et fiche d'exploitation touchés sont mis à jour dans leurs sources autoritatives ;
- le tech lead a relu la PR vers `dev` (vers `main` pour `local-environment`, voir le [flow de travail](workflow.md)), avec une attention particulière aux frontières de service, contrats API, schémas, permissions, nouvelles dépendances de production et configuration de livraison (label « Revue tech lead ») ; un développeur peut relire en complément ;
- les changements multi-dépôts sont disponibles aux révisions indiquées, les contrôles requis réussissent, et l'ordre de livraison est décrit.

Le PO valide le résultat en préprod, à partir de la section « Tester en préprod » et des exemples d'acceptation du ticket, puis le passe en Validé PO. La mise en production est une décision distincte du PO, décrite à l'étape « Livrer » du [flow de travail](workflow.md) ; la validation du code ne vaut pas autorisation de déploiement. Suivre aussi le [guide de livraison](deployment.md). Les règles de relecture doivent être configurées dans chaque dépôt pour être imposées automatiquement ; ce guide ne prouve pas que ces protections sont déjà activées.

Les `.github/CODEOWNERS` proposés dans les dépôts pilotes listent les développeurs et le tech lead comme relecteurs possibles. La liste des personnes reste dans le registre privé ; chaque fichier CODEOWNERS porte la configuration exécutable de son dépôt. Ces motifs ne détectent pas toutes les évolutions sensibles : l'auteur identifie les catégories ci-dessus dans sa PR. Plusieurs propriétaires d'un même chemin ne signifient pas que tous doivent approuver, et l'approbation d'un développeur ne remplace pas celle du tech lead exigée par le flow. Si le tech lead est l'auteur, il porte la décision technique et un autre développeur relit le changement.

Les demandes automatiques utilisent le CODEOWNERS de la branche cible et ne sont pas envoyées pour une PR en brouillon. Les comptes sont à renouveler à chaque passation ; les exigences d'approbation restent une configuration distincte des protections. Voir la [référence GitHub sur CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners).

## Modifier un service

Les répertoires de services sont des sous-modules : chaque service possède son historique, ses dépendances et ses vérifications. Faire la modification dans le dépôt du service, exécuter ses contrôles documentés, puis intégrer la révision voulue en mettant à jour le pointeur du sous-module dans `local-environment`. Une modification non poussée dans le dépôt du service ne peut pas être récupérée par les autres contributeurs.

Le front `intra` suit la même règle. Les commandes de test, lint et build varient selon le dépôt ; vérifier son `package.json` et son README plutôt que de supposer qu'une commande racine les exécute tous.

Un changement de pointeur doit être accompagné d'une vérification des contrats, de la configuration et des commandes communes. La présence d'un service dans un checkout de travail ne signifie pas que `local-environment/main` enregistre déjà cette version.

## Livrer une application et passer le relais à SiOps

SiWeb maintient le code, les tests, les Dockerfiles et les contrats de configuration. SiOps exploite l'infrastructure. Pour une livraison, documenter l'image produite, les variables requises, les migrations éventuelles, les contrôles applicatifs et les conditions de retour arrière, puis confirmer avec SiOps le mécanisme de déploiement de l'environnement concerné.

Les workflows des services aux commits enregistrés et le workflow réutilisable du dépôt racine n'ont pas tous le même périmètre. Vérifier celui effectivement appelé par le service ; ne pas déduire de la présence du workflow partagé que tous les services l'utilisent. Les détails de la plateforme et des accès restent dans la documentation privée appropriée.

## Maintenir la documentation

`local-environment` contient la vue d'ensemble et les procédures transversales. Lorsqu'une commande, une dépendance entre services ou une procédure change, mettre à jour la page correspondante dans la même pull request. Pour un contrat ou un modèle propre à un service, modifier d'abord la documentation du service et ajouter ici un lien ou un résumé utile à l'intégration.

Les pages publiées sur le site sont choisies explicitement par `scripts/stage-docs-site.py`. Les plans et spécifications de `docs/superpowers/` sont des archives de travail ; ils ne sont pas publiés. Après intégration sur `main`, `.github/workflows/publish-docs.yml` vérifie les pages puis synchronise le dépôt public `SIGL-SIWEB/siweb-docs`. Son workflow Pages construit et déploie le site. Ce dépôt ne doit pas être édité à la main. La synchronisation utilise une clé de déploiement limitée à ce dépôt public, conservée dans les secrets GitHub Actions du dépôt source.

Le README privé donne accès à l'inventaire, à la feuille de route et aux procédures de production non publiées. Ajouter une page de référence publique exige de modifier ensemble la liste de publication et la navigation après revue de son contenu. Un lien local depuis une page publiée doit lui-même cibler une page autorisée.

Avant de proposer une modification documentaire, exécuter le validateur de copie et de liens :

```bash
python3 scripts/stage-docs-site.py --revision "$(git rev-parse HEAD)" /tmp/siweb-docs-check
python3 -m unittest discover -s scripts -p 'test_*.py' -v
```

Cette commande est exécutée depuis la racine du dépôt source. Elle ne publie rien ; elle prépare seulement les pages autorisées dans le dossier indiqué. Une prévisualisation avec des modifications non committées peut différer de la révision fournie ; seule la publication depuis le checkout CI de cette révision atteste sa provenance. La procédure et les limites de publication sont maintenues dans le [guide documentaire](../transmission/maintenir-documentation.md).

Sources vérifiées à `571938d` : `.gitmodules`, `package.json`, scripts de validation, workflows documentaire et partagé du dépôt source, workflows des services aux commits enregistrés.

[Retour à l'index](../index.md)


---

Source de cette publication : [révision `fff014c96a9d8b8400e87fe31c012e0035cd1697`](https://github.com/SIGL-SIWEB/local-environment/blob/fff014c96a9d8b8400e87fe31c012e0035cd1697/docs/developpement/contribution.md). [Modifier la source](https://github.com/SIGL-SIWEB/local-environment/edit/main/docs/developpement/contribution.md) (accès au dépôt privé requis).
