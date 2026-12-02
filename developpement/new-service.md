---
layout: "default"
title: "Créer un service"
section: "developpement"
status: "Brouillon"
owner: "SiWeb"
reviewed: "2026-10-19"
reference: "Plan de continuité approuvé ; racine ece6952"
verification: "Starter Express vérifié localement ; adoption et déploiement pilote à confirmer"
---

# Créer un service

Ce guide organise les décisions et preuves nécessaires. Une [proposition Express et son starter](stack.md) sont vérifiés localement ; leur adoption reste une décision du tech lead et le parcours de plateforme doit être exercé avec SiOps.

## 1. Justifier la frontière

Le développeur décrit le besoin et les consommateurs avec le PO. Avec le tech lead, expliquer pourquoi une extension d'un service existant ne suffit pas : responsabilité distincte, autonomie de livraison, contraintes d'accès ou d'exploitation. Nommer le propriétaire des données et le service qui fait autorité. Éviter une nouvelle base, file ou couche d'abstraction sans besoin.

**Résultat attendu :** décision courte, exemples d'acceptation, périmètre, dépendances et rôle responsable. Conserver cette décision dans la documentation du service ; le catalogue central la référence sans la recopier.

## 2. Choisir une base vérifiée

Le tech lead confirme les versions runtime/outils, framework, tests et conventions API applicables. Examiner la [stack proposée, la génération et sa maintenance](stack.md), puis les [repères backend](patterns/backend.md), [API](patterns/api.md) et [tests](patterns/testing.md). Une instance indépendante a été générée et vérifiée depuis un lockfile propre ; cela ne valide pas encore les intégrations métier de votre futur service.

Le dépôt du service doit fournir les commandes, prérequis et limites de ses tests ; sa configuration exemple indique des variables et valeurs fictives. Ses instructions d'agent doivent fonctionner en clone autonome, sans dépendre d'un parent `local-environment`.

## 3. Développer et vérifier

Implémenter un parcours représentatif avec validation, permissions, logique métier et erreurs observables. Séparer les tests isolés et ceux qui nécessitent SQL, identité, fichiers ou autres services. Lire la [configuration](configuration.md) avant tout démarrage : un nom de commande ou un mode `test` ne prouve pas l'absence d'effets externes.

**Résultat attendu :** exemple nominal et refus d'accès vérifiés, contrôles documentés, contrats et consommateurs identifiés. Suivre les [critères de contribution](contribution.md).

## 4. Intégrer à l'environnement commun

Si le service rejoint la composition commune, mettre à jour explicitement son pointeur Git, les lanceurs nécessaires, Compose, les variables et le consommateur frontend. Vérifier les ports hôte et conteneur, ainsi que les dépendances réellement nécessaires. Lire la [carte des services](../architecture/services.md) plutôt que choisir un port déjà attribué.

Publier la révision de service avant d'intégrer son pointeur. Ne pas mettre à jour d'autres sous-modules pour les aligner sur leurs branches courantes.

## 5. Préparer la livraison avec SiOps

Suivre le [guide de livraison](deployment.md) : image vérifiée et immuable, configuration, références de secrets, routage, santé, ressources, stockage et migrations. Identifier les changements dans le dépôt d'infrastructure et leurs relecteurs avec SiOps.

**Résultat attendu :** procédure relue, ordre de livraison, conditions d'échec et reprise. Un nouveau dépôt, workflow ou secret ne prouve pas que l'environnement est prêt.

## 6. Prouver la reprise

Exercer d'abord en nonproduction : requête représentative, refus d'accès, dépendance indisponible, retour à l'image précédente et récupération de données jetables si nécessaire. Consigner les limites de rollback des migrations.

Le service conserve sa fiche d'exploitation, ses contrats et ses règles métier. Ajouter une entrée et un lien au [catalogue](../services/index.md), sans maintenir une deuxième copie de sa référence. La future équipe doit pouvoir répéter l'exercice depuis ces sources.


---

Source de cette publication : [révision `fff014c96a9d8b8400e87fe31c012e0035cd1697`](https://github.com/SIGL-SIWEB/local-environment/blob/fff014c96a9d8b8400e87fe31c012e0035cd1697/docs/developpement/new-service.md). [Modifier la source](https://github.com/SIGL-SIWEB/local-environment/edit/main/docs/developpement/new-service.md) (accès au dépôt privé requis).
