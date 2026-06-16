---
description: Résume les changements non commités et signale les risques. Utilise quand l'utilisateur demande ce qui a changé, veut un message de commit, ou demande de reviewer le diff.
---

## Changements actuels

!`git diff HEAD`

## Staged changes

!`git diff --cached`

## Fichiers non suivis

!`git status --short`

## Instructions

1. Résumez les changements en 2-3 bullet points clairs
2. Listez les risques potentiels :
   - Error handling manquant
   - Valeurs hardcodées
   - Tests qui nécessitent une mise à jour
   - Sécurité (secrets, injection, etc.)
   - Performance
3. Si le diff est vide, dites qu'il n'y a pas de changements non commités
4. Proposez un message de commit conventionnel (type: description)
