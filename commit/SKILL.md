---
description: Crée un commit git avec un message conventionnel et structuré. Vérifie l'état, stage les fichiers pertinents, et génère un message de qualité.
disable-model-invocation: true
allowed-tools: Bash(git add *) Bash(git commit *) Bash(git status *) Bash(git diff *) Bash(git log *)
---

## État actuel du dépôt

!`git status`

## Diff staged

!`git diff --cached`

## Diff non staged

!`git diff`

## Derniers commits

!`git log --oneline -5`

## Instructions

1. Analysez les changements (staged et unstaged)
2. Si des fichiers sensibles sont présents (.env, credentials, clés API), ALERTEZ l'utilisateur et refusez de les stage
3. Stagez les fichiers pertinents avec `git add` (jamais de `git add -A` ou `git add .`)
4. Générez un message de commit au format conventionnel :
   - `feat:` nouvelle fonctionnalité
   - `fix:` correction de bug
   - `refactor:` refactoring sans changement de comportement
   - `docs:` documentation
   - `test:` ajout/mise à jour de tests
   - `chore:` maintenance, dépendances, config
   - `perf:` amélioration de performance
   - `style:`格式, whitespace, etc.
5. Le message doit être concis (1ère ligne < 72 chars), en anglais, et décrire le POURQUOI pas le QUOI
6. Exécutez le commit avec le message généré
7. Vérifiez le statut après le commit
