---
layout: "default"
title: "Repères et responsabilités backend"
section: "developpement"
status: "Brouillon"
owner: "SiWeb"
reviewed: "2026-10-19"
reference: "Scolarité 5978411d ; Notes 72754d94 ; conventions de contribution approuvées"
verification: "Lecture des sources aux révisions citées ; pas de migration de framework"
---

# Repères et responsabilités backend

Ces repères aident à suivre les responsabilités existantes. Ils ne sélectionnent pas un framework ou une version pour tous les dépôts. Le tech lead doit enregistrer la stack cible et ses exceptions avant de livrer le starter.

## Suivre un parcours existant

Dans [Scolarité à 5978411d](https://github.com/SIGL-SIWEB/scolarite_back/tree/5978411da47e5826d375b66f6d208f0ded178772/src) (accès au dépôt requis), lire `index.ts`, `app.ts`, puis les routes, contrôleurs, services et modèles du parcours concerné. `app.ts` assemble les routes, l'authentification/configuration et les dépendances ; son initialisation peut préparer le stockage et le transport email. Importer/démarrer l'application n'est donc pas équivalent à un test isolé.

La [fiche Scolarité](../../services/scolarite.md) conserve la référence de ce service. Pour une modification réelle, vérifier les mêmes responsabilités au commit travaillé avant d'appliquer cet exemple.

## Responsabilités à préserver

| Partie | Responsabilité | Point de relecture |
| --- | --- | --- |
| Route / contrôleur HTTP | Entrées, identité, validation, statut et réponse. | Vérification des droits côté API et du périmètre de la ressource. |
| Logique métier | Calculs, transitions, règles et orchestration. | Exemples approuvés par le PO, résultats et effets attendus. |
| Accès aux données/intégrations | Requêtes, transactions, fichiers et appels externes. | Source de vérité, échecs partiels, nettoyage et limites d'accès. |
| Initialisation | Configuration, connexion, démarrage et arrêt. | Effets déclenchés avant une requête et isolation des essais. |

Suivre la structure du service existant. N'ajouter une couche ou un dépôt abstrait que si une responsabilité réelle le nécessite. Une petite évolution ne justifie pas une réorganisation générale.

## Fichiers générés

Dans [Notes à 72754d94](https://github.com/SIGL-SIWEB/note_back/blob/72754d94bed4727e802a2fc74cf302c18d6b8375/tsoa.json) (accès requis), TSOA utilise les contrôleurs sources, génère le contrat et les routes sous `build/`, et référence `src/authentication.ts`. Modifier les sources et employer la commande de génération déclarée ; ne pas corriger durablement une route générée.

Pour le comportement attendu et sa preuve, suivre les repères [API](api.md) et [tests](testing.md). La [matrice de vérification](../../agents/verification.md) reste la source des commandes par dépôt.


---

Source de cette publication : [révision `fff014c96a9d8b8400e87fe31c012e0035cd1697`](https://github.com/SIGL-SIWEB/local-environment/blob/fff014c96a9d8b8400e87fe31c012e0035cd1697/docs/developpement/patterns/backend.md). [Modifier la source](https://github.com/SIGL-SIWEB/local-environment/edit/main/docs/developpement/patterns/backend.md) (accès au dépôt privé requis).
