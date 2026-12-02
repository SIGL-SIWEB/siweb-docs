---
layout: "default"
title: "Exercer la reprise du projet"
section: "transmission"
status: "Brouillon"
owner: "PO + tech lead"
reviewed: "2026-10-19"
reference: "Plan de continuité approuvé ; procédures courantes liées ci-dessous"
verification: "Exercice défini ; validation par une équipe entrante non réalisée"
---

# Exercer la reprise du projet

L'exercice vérifie qu'une équipe peut reprendre SiWeb sans la mémoire de ses prédécesseurs. Il utilise les guides courants et un environnement de test convenu avec SiOps. Il ne demande ni secrets de production dans un document, ni intervention sur les données réelles.

## Préparer l'exercice

Le PO choisit un parcours représentatif et ses exemples d'acceptation. Le tech lead fixe les révisions de référence et les contrôles attendus. SiOps confirme l'environnement nonproduction, les accès, le périmètre des données jetables et la procédure de récupération.

Un développeur qui n'a pas réalisé le parcours suit les seules références écrites. Un observateur consigne les questions, interventions orales, résultats et durées. Une aide indispensable non documentée devient une lacune avec responsable et prochaine action ; elle n'est pas masquée par un résultat final réussi.

## Parcours à vérifier

| Étape | Référence | Preuve à conserver |
| --- | --- | --- |
| Installer et démarrer | [Démarrage](../developpement/demarrage.md), [configuration](../developpement/configuration.md), [validation locale](../developpement/validation-locale.md) | Révisions, runtime, fixture, accès de test et résultat du premier démarrage. |
| Comprendre un parcours | [Architecture](../architecture/services.md), [catalogue des services](../services/index.md) | Trajet front → identité → API → données ; propriétaire de chaque donnée et effets externes. |
| Faire un petit changement | [Contribution](../developpement/contribution.md), [vérification](../agents/verification.md) | Exemples d'acceptation, diff relu, commandes/résultats et documentation mise à jour. |
| Livrer puis revenir en arrière | [Guide de livraison](../developpement/deployment.md) et runbook du service | Nonproduction, commit/image/configuration, parcours nominal/refus, retour arrière et limites de migration. |
| Diagnostiquer | [Dépannage](../exploitation/depannage.md) et runbook | Incident préparé, traces utiles, dépendance identifiée et relais opérationnel. |
| Récupérer | Procédure privée validée avec SiOps | Restauration représentative sur données jetables et contrôles d'intégrité observés. |
| Transférer les responsabilités | Registre privé des responsabilités et accès | Vérification avec les comptes entrants, propriétaire pérenne et renouvellement des automatisations. |

La restauration et le retour à une image précédente sont deux exercices distincts. Ne pas conclure à une récupération des données après une simple relance du conteneur.

## Décision de passation

Le PO accepte le contexte et les résultats métier ; le tech lead accepte la compréhension du système, les contrôles et les procédures ; le référent pérenne confirme la continuité administrative. Les personnes et preuves restent dans le bilan privé.

Un accès essentiel absent, un secret dépendant d'un compte sortant sans relais ou une récupération non maîtrisée empêche la clôture. Une lacune non critique peut être acceptée explicitement avec un responsable entrant et une action datée. Ne pas qualifier la passation de réussie avant l'exercice.

## Pendant l'année

Mettre à jour les guides avec les changements, puis répéter la partie de l'exercice affectée par une nouvelle dépendance ou procédure. Mettre à jour et vérifier les comptes de revue dans les CODEOWNERS de chaque dépôt avant de retirer les accès sortants. Le bilan annuel référence ces guides à leurs révisions remises ; il ne les copie pas. Voir [maintenir la documentation](maintenir-documentation.md).


---

Source de cette publication : [révision `fff014c96a9d8b8400e87fe31c012e0035cd1697`](https://github.com/SIGL-SIWEB/local-environment/blob/fff014c96a9d8b8400e87fe31c012e0035cd1697/docs/transmission/acceptation.md). [Modifier la source](https://github.com/SIGL-SIWEB/local-environment/edit/main/docs/transmission/acceptation.md) (accès au dépôt privé requis).
