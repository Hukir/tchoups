# tchoups

Famille d'opérateurs TouchDesigner **TCHOUPS** : sections et modules réutilisables (layout section : text COMP + icône Material Design Icons + page Settings).

## Contenu

- `tchoups.tox` : le composant famille (TDFam v1.0.1). Il lit les opérateurs dans `ops/`.
- `ops/` : un `.tox` par opérateur. Ajouter un `.tox` ici l'ajoute à la famille.
- `LICENSE-TDFam`, `NOTICE` : licence Apache-2.0 de TDFam, à garder avec le composant.

## Utiliser dans un projet

1. Cloner ce dépôt (par ex. dans `Documents/Derivative/tchoups`).
2. Dans le projet TD, créer une Base COMP (par ex. dans `/CORE/UTILS`), mettre `External .tox` sur `tchoups.tox` du clone et activer `Enable External .tox`. Le dossier des opérateurs (`Opfolder`) est calculé à partir de ce chemin : `<dossier de tchoups.tox>/ops`.
3. Sur la page Family, activer `Install`. `Install On Start` est déjà actif pour les ouvertures suivantes.
4. La famille TCHOUPS apparaît dans le menu TAB.

Pour mettre à jour : `git pull`, puis recharger le composant (Re-Init Network).

## Ajouter un opérateur

1. Construire la section dans TD, la sauvegarder en `.tox` dans `ops/` (nom en minuscules, `_` entre les mots).
2. Dans `tchoups.tox`, pulser `Ensure Manifests`.
3. Commit + push.

Built with TDFam, an open-source TouchDesigner operator-family framework created by Lyell Hintz / dotsimulate and Dan Molnar / function.str.
