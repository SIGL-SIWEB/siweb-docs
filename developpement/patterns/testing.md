---
layout: "default"
title: "Tests, isolation et preuves"
section: "developpement"
status: "Brouillon"
owner: "SiWeb"
reviewed: "2026-10-19"
reference: "Absences e9206dc7 ; scripts et preuves datés dans la matrice de vérification"
verification: "Lecture des sources ; tests applicatifs non exécutés pour ce guide"
---

# Tests, isolation et preuves

## Choisir une preuve du comportement

Un test protège un résultat observable : calcul, transition, contrôle d'accès, contrat ou effet externe. Pour un correctif comportemental, reproduire d'abord le défaut par un test puis vérifier sa correction. Ne pas tester la simple présence d'une phrase dans un guide ou d'une méthode dans un fichier.

| Type de contrôle | Ce qu'il prouve | Limite |
| --- | --- | --- |
| Unitaire | Règle métier avec entrées et résultat contrôlés. | Ne certifie pas SQL, HTTP ou les permissions réelles. |
| Contrat / permissions HTTP | Entrées/réponses et refus via la chaîne testée. | Un bypass d'authentification réduit ce qui est prouvé. |
| Intégration | Comportement avec SQL, stockage ou dépendances de test identifiées. | Nécessite des données jetables et un périmètre explicite. |
| Parcours utilisateur | Résultat visible entre front, identité et API. | Doit préciser comptes, rôles, environnement et dépendances. |
| Lint / compilation | Conformité statique et possibilité de construire. | Ne valide pas le parcours métier. |

## Exemple de lecture

Dans [Absences à e9206dc7](https://github.com/SIGL-SIWEB/absence_back/tree/e9206dc7b638d519c1922f8f448cd810915b6883/tests) (accès requis), `tests/absence/studentGetOwnAbsences.test.ts` et les tests d'attendance sont des points d'entrée pour comprendre les cas existants. Lire aussi `tests/setup.ts` et `globalTeardown.ts` avant d'exécuter : vérifier les doubles d'identité, la base et les effets de nettoyage. Leur nom ne certifie pas la couverture des permissions.

## Préparer puis exécuter

Suivre la [validation locale](../validation-locale.md) et la [configuration](../configuration.md). Confirmer des fixtures synthétiques, les destinations réelles et la portée d'un reset de base. Garder les emails, jobs, stockage et API amont dans le périmètre de test convenu.

La [matrice par dépôt](../../agents/verification.md) conserve les commandes existantes. Vérifier leurs versions/prérequis au commit travaillé et employer un mode non interactif approprié. Ne pas recopier une nouvelle matrice de commandes ici.

Dans la PR, fournir commit, commande exacte, prérequis, dépendances simulées/réelles, résultat et limites. Un contrôle non exécuté ou déjà en échec reste signalé ; ne pas désactiver une règle ou un test pour obtenir un indicateur vert.


---

Source de cette publication : [révision `fff014c96a9d8b8400e87fe31c012e0035cd1697`](https://github.com/SIGL-SIWEB/local-environment/blob/fff014c96a9d8b8400e87fe31c012e0035cd1697/docs/developpement/patterns/testing.md). [Modifier la source](https://github.com/SIGL-SIWEB/local-environment/edit/main/docs/developpement/patterns/testing.md) (accès au dépôt privé requis).
