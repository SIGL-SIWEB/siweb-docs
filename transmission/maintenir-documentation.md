---
layout: "default"
title: "Maintenir et publier la documentation"
section: "transmission"
status: "Brouillon"
owner: "SiWeb"
reviewed: "2026-10-19"
reference: "Racine ece6952 ; validation et provenance de la livraison de continuité"
verification: "Tests du staging et préparation locale ; publication distante à vérifier après intégration"
description: "Modifier, vérifier, publier et récupérer la documentation."
---

# Maintenir et publier la documentation

## Modifier au bon endroit

Éditer `local-environment/docs/` dans le dépôt privé. Le dépôt public `SIGL-SIWEB/siweb-docs` est un miroir de publication ; il ne doit pas recevoir de modifications manuelles des chapitres.

Pour une page existante, corriger le texte et les métadonnées dans la même contribution que le changement applicatif. Pour une nouvelle page publique, relire le contenu, l’ajouter à l’allowlist de `scripts/stage-docs-site.py`, puis à son groupe dans `docs/_data/navigation.json`.

## Navigation et métadonnées

La navigation JSON est lue par Jekyll et validée avec la bibliothèque standard Python. Chaque chapitre publié, sauf l’accueil, apparaît une seule fois. Les chemins `path` désignent les sources Markdown ; `url` désigne le résultat Jekyll (`.html`, ou `/section/` pour un index). Voir la [documentation Jekyll des données](https://jekyllrb.com/docs/datafiles/).

Conserver les chemins des pages existantes. Les assets et liens du layout utilisent le filtre [relative_url](https://jekyllrb.com/docs/liquid/filters/) pour fonctionner sous `/siweb-docs`.

Les métadonnées de chaque chapitre indiquent : `title`, `section`, `status`, `owner`, `reviewed`, `reference` et `verification`. Mettre à jour la preuve de vérification, pas seulement la date. Les sujets non écrits restent des lignes **À rédiger** sur les pages de section, sans lien vers un fichier absent.

## Vérifier avant publication

Depuis la racine du dépôt source :

```bash
python3 -m unittest discover -s scripts -p 'test_*.py' -v
python3 scripts/stage-docs-site.py --revision "$(git rev-parse HEAD)" /tmp/siweb-docs-check
```

Le staging contrôle les fichiers autorisés, leurs liens locaux, la navigation et les références de templates/assets. Les liens Markdown inline, les définitions de liens par référence et les attributs HTML `href` sont vérifiés avant toute écriture ; un lien local vers une page privée est rejeté. Les URLs HTML avec un chemin littéral filtré par `relative_url` sont vérifiables ; les expressions dynamiques de lien ne le sont pas et sont refusées. Il ne publie rien. Vérifier ensuite le rendu Jekyll et ses liens sous le base path ; contrôler une page longue et le menu sur écran étroit.

Le SHA fourni doit contenir exactement 40 caractères hexadécimaux minuscules. Le staging ajoute à chaque copie Markdown un lien vers cette révision source et un lien d'édition du fichier autoritatif ; les fichiers sources et les assets ne sont pas modifiés. Cette révision de publication ne remplace pas la référence métier ni la preuve de vérification du chapitre.

Un aperçu local peut inclure des changements non committés : son SHA indique alors la base choisie, pas un instantané certifié. En CI, les deux étapes de staging reçoivent `GITHUB_SHA` depuis le checkout testé. Le contrôle de révision conserve le refus des publications dépassées et distingue une erreur d'accès d'un ancien commit.

## Chaîne de publication

1. Ouvrir une PR de documentation dans `local-environment` et attendre les contrôles.
2. Intégrer la modification sur `main` après revue.
3. `publish-docs.yml` prépare le sous-ensemble autorisé, vérifie la révision source et synchronise le miroir public.
4. `pages.yml` dans `siweb-docs` construit Jekyll et déploie GitHub Pages.
5. Contrôler l’accueil, la navigation et les pages modifiées sur le [site public](https://sigl-siweb.github.io/siweb-docs/).

Une branche seule ne met pas à jour Pages. Le pipeline documentaire est distinct du déploiement des applications.

Le dépôt public est une sortie générée : les administrateurs doivent restreindre les modifications directes des chapitres et confirmer le propriétaire de son workflow Pages. Le répertoire `.github` du miroir est délibérément préservé par la synchronisation ; ses changements sont relus avec ce propriétaire, pas écrasés par une publication. Ces droits et ce propriétaire restent à confirmer dans le registre privé ; cette procédure ne modifie aucun paramètre GitHub.

## En cas d’échec

Consulter d’abord le workflow source : fichier absent, lien vers une page privée, navigation incohérente ou problème de synchronisation. S’il réussit, consulter le workflow Pages du miroir : construction Jekyll puis déploiement. Corriger dans la source et republier ; éviter une correction manuelle du miroir qui serait écrasée à la prochaine synchronisation.

Pour revenir à une version documentaire précédente, préparer une PR qui rétablit les changements concernés dans la source, passer les contrôles et republier. Ne pas rétablir les changements applicatifs indépendants. Les problèmes d’accès à la publication se traitent avec les responsables du dépôt et les procédures privées.

## Ce qui reste privé

Inventaire détaillé, feuille de route interne, proposition d’architecture, anciens plans et procédures d’accès production ne font pas partie de l’allowlist publique. Ne pas copier de credentials ou de valeurs réelles de `.env` dans les chapitres ; indiquer leur emplacement géré.

Le registre des responsabilités, les inventaires d'accès et les bilans annuels nominatifs restent également privés par défaut. Une nouvelle rubrique publique de transmission demande une revue fichier par fichier ; ne pas publier un dossier entier par motif de chemin.


---

Source de cette publication : [révision `fff014c96a9d8b8400e87fe31c012e0035cd1697`](https://github.com/SIGL-SIWEB/local-environment/blob/fff014c96a9d8b8400e87fe31c012e0035cd1697/docs/transmission/maintenir-documentation.md). [Modifier la source](https://github.com/SIGL-SIWEB/local-environment/edit/main/docs/transmission/maintenir-documentation.md) (accès au dépôt privé requis).
