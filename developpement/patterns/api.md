---
layout: "default"
title: "Contrats, validation et permissions API"
section: "developpement"
status: "Brouillon"
owner: "SiWeb"
reviewed: "2026-10-19"
reference: "Conventions de contribution approuvées ; références de services dans leurs fiches"
verification: "Repères de relecture ; contrats et matrice des droits à valider par parcours"
---

# Contrats, validation et permissions API

## Contrat et consommateurs

Identifier le service producteur et tous les consommateurs d'un endpoint avant de changer ses entrées, sorties, erreurs ou permissions. Le contrat versionné et les exemples résident dans le dépôt du producteur. La documentation centrale pointe vers cette référence ; elle ne maintient pas un deuxième schéma.

Vérifier la source du contrat : Notes utilise un générateur, tandis que d'autres services décrivent leurs routes différemment. Voir les [repères backend](backend.md). Ne pas uniformiser leurs générateurs à l'occasion d'un simple correctif.

## Validation et droits

L'API contrôle les types/contraintes d'entrée, l'identité, l'action autorisée et le périmètre de la ressource. Masquer un bouton dans le front ne protège pas un endpoint. Un token valide ne prouve pas le droit de modifier une autre personne ou une autre promotion.

Pour une route qui modifie une ressource, écrire avec le PO et le responsable du service les exemples suivants :

| Cas | Attente à fixer dans le contrat du service |
| --- | --- |
| Utilisateur autorisé, entrée valide, ressource dans son périmètre | Effet métier et réponse nominale. |
| Identité absente/invalide ou rôle insuffisant | Refus observable, aucune modification de données ou effet externe. |
| Ressource appartenant à un autre utilisateur/périmètre | Refus selon la politique du service, aucune modification hors périmètre. |
| Entrée invalide | Erreur documentée, absence de modification partielle. |
| Ressource absente ou dépendance indisponible | Réponse documentée et stratégie d'échec/reprise adaptée. |

Conserver les statuts et formats d'erreur compatibles avec le contrat existant, ou traiter leur changement comme une évolution explicite. Ne pas imposer un nouveau code HTTP global sans décision et revue des consommateurs.

## Données et effets partiels

Pour une opération SQL + stockage/email, définir le résultat lorsque la deuxième étape échoue. La transaction SQL ne rend pas une suppression d'objet ou un email réversible. Documenter nettoyage, reprise, répétition et vérification ; ne pas journaliser les tokens ou contenus sensibles pour diagnostiquer.

La preuve attendue est décrite dans les [repères de tests](testing.md). Les rôles et règles métier propres à un module restent dans sa [fiche et son dépôt](../../services/index.md).


---

Source de cette publication : [révision `fff014c96a9d8b8400e87fe31c012e0035cd1697`](https://github.com/SIGL-SIWEB/local-environment/blob/fff014c96a9d8b8400e87fe31c012e0035cd1697/docs/developpement/patterns/api.md). [Modifier la source](https://github.com/SIGL-SIWEB/local-environment/edit/main/docs/developpement/patterns/api.md) (accès au dépôt privé requis).
