---
layout: "default"
title: "Préparer et vérifier une livraison"
section: "exploitation"
status: "Brouillon"
owner: "SiWeb + SiOps"
reviewed: "2026-10-19"
reference: "Racine ece6952 ; observations des workflows de services datées dans leurs fiches"
verification: "Lecture de configuration ; aucun déploiement ni retour arrière exécuté"
---

# Préparer et vérifier une livraison

Ce chapitre est un contrat de préparation et de preuve, pas un runbook de production certifié. Les commandes de plateforme, accès, révisions déployées et procédures de récupération doivent être confirmés avec SiOps avant une opération.

## Mécanismes observés et limites

Les workflows de services examinés dans les [fiches applicatives](../services/index.md) construisent/publient des images et comprennent un relais vers le dépôt d'infrastructure SiOps. Les workflows racines `reusable-backend.yml` et `reusable-frontend.yml`, présents à `ece6952`, assurent des contrôles et la publication d'images ; ils ne constituent pas une preuve de déploiement sur un cluster. L'adoption de ces workflows par chaque service reste à vérifier.

Leurs jobs de publication dépendent du job de vérification applicative ; l'audit est un autre job. Cela ne prouve donc pas que l'audit bloque la publication. Les tests peuvent aussi être désactivés par les paramètres. Examiner les jobs et leurs dépendances au commit réellement appelé, sans assimiler le libellé du workflow à une garantie.

La proposition backend de cette livraison ajoute un mode `strict-checks` qui exige les tests et conditionne l'image à la réussite de l'audit, ainsi qu'une sortie digest et un label de révision. Voir la [stack et la maintenance des workflows](stack.md). Le comportement historique reste compatible pour les consommateurs qui ne l'activent pas ; le frontend n'est pas migré. Le PR pilote Stages raccorde sa livraison à ses propres tests/audit dans le même lancement ; sa vérification GitHub et ses vulnérabilités préexistantes restent à traiter avant acceptation.

Depuis `8b420e3`, le workflow backend propose aussi un mode opt-in `single-image` : l'image n'est construite que sur `dev`, puis le job `promote` recopie le même digest sous le tag `<env>-<sha>` lors du merge vers `preprod`/`main`, sans reconstruction. Combiné à `strict-checks`, seule la construction sur `dev` attend l'audit ; la promotion réutilise cette image déjà contrôlée et ne relance pas l'audit. Aucun exercice de promotion ni configuration ImageUpdater côté SiOps n'a été vérifié dans cette livraison.

Le starter a été vérifié en conteneur local sans réseau externe : configuration manquante refusée, santé/disponibilité, accès anonyme refusé, utilisateur non-root et arrêt SIGTERM. Un test volontairement en échec empêche la construction de l'image. Cet exercice ne prouve ni la publication au registre ni le déploiement ou le rollback de plateforme. L'accès au dépôt d'infrastructure n'a pas pu être vérifié avec l'identité locale ; ses chemins ne sont connus que par référence dans les workflows applicatifs.

Le workflow racine de promotion ouvre des PR entre branches ; il ne fusionne ni ne déploie. Le site vitrine possède un hébergement distinct : consulter sa [fiche](../services/site-vitrine.md), sans lui appliquer la procédure des API.

## Informations attendues avant une livraison

| Sujet | Preuve à fournir | Responsable |
| --- | --- | --- |
| Résultat métier | Exemples d'acceptation et résultat attendu après livraison. | PO + développeur |
| Source et contrôles | Commit du service, exécution des contrôles requis et limites connues. | Développeur ; revue tech lead pour les changements sensibles |
| Artefact | Référence immuable de l'image et lien vers le commit/exécution qui l'a produite. Un tag mobile seul ne suffit pas. | SiWeb |
| Configuration | Noms de variables, contraintes, références de secrets, dépendances, routage et sondes de santé. Jamais leurs valeurs secrètes. | SiWeb + SiOps |
| Infrastructure | Révision de configuration, environnement cible, ressources/stockage et procédure effectivement appliquée. | SiOps avec SiWeb |
| Données | Propriétaire, compatibilité avant/après, migration, sauvegarde et limites de récupération. | SiWeb + SiOps |
| Reprise | Critères d'arrêt, image de retour, conditions de migration et vérifications après reprise. | SiWeb + SiOps |

Le développeur trace l'ordre des changements entre service, consommateurs, configuration et pointeurs de sous-modules. Le tech lead examine la compatibilité et les exceptions. La règle d'autorisation de livraison et les personnes habilitées sont confirmées avec les responsables de l'environnement.

## Vérification à exercer en nonproduction

1. Introduire un contrôle volontairement en échec dans un exercice isolé et vérifier qu'il bloque le chemin de livraison de cette révision. Un ancien contrôle vert d'un autre commit n'est pas recevable.
2. Déployer l'image issue de la révision contrôlée et rapprocher son digest, son commit et la révision de configuration.
3. Vérifier santé et disponibilité, un parcours autorisé, un accès refusé et le comportement lors de l'indisponibilité d'une dépendance.
4. Revenir à l'image documentée puis vérifier le parcours. Exercer séparément une restauration avec données jetables lorsque des données persistantes sont concernées.
5. Consigner environnement, date, exécutant, résultats, limites et interventions non documentées dans le runbook du service.

Changer l'image n'annule pas une migration SQL ni une suppression de fichier. Une opération irréversible exige sa propre procédure de récupération et son autorisation. Les permissions et secrets de production ne sont pas nécessaires à cet exercice.

## Après validation

Le runbook du service conserve les commandes vérifiées et références de plateforme. Le présent guide conserve uniquement les exigences transversales. La [transmission](../transmission/index.md) reprend les preuves et les lacunes ; aucune copie de runbook n'est maintenue dans un bilan annuel.


---

Source de cette publication : [révision `fff014c96a9d8b8400e87fe31c012e0035cd1697`](https://github.com/SIGL-SIWEB/local-environment/blob/fff014c96a9d8b8400e87fe31c012e0035cd1697/docs/developpement/deployment.md). [Modifier la source](https://github.com/SIGL-SIWEB/local-environment/edit/main/docs/developpement/deployment.md) (accès au dépôt privé requis).
