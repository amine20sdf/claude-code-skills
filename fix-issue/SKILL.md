---
description: Résout un issue GitHub en analysant le problème, implémentant la correction, écrivant les tests, et créant un commit.
disable-model-invocation: true
allowed-tools: Bash(gh *) Bash(git *) Bash(npm *) Bash(python *) Bash(pip *) Bash(node *)
---

## Issue à résoudre

$ARGUMENTS

## Instructions

1. **Récupérer l'issue** :
   - Lisez la description et les commentaires avec `gh issue view $ARGUMENTS`
   - Comprenez les exigences et le comportement attendu

2. **Analyser le problème** :
   - Identifiez les fichiers concernés
   - Repérez le bug ou le comportement incorrect
   - Comprenez le contexte architectural

3. **Implémenter la correction** :
   - Écrivez le minimum de code nécessaire
   - Suivez les conventions du projet
   - Ne refactorez pas au-delà du nécessaire

4. **Tests** :
   - Écrivez un test qui reproduit le bug (si applicable)
   - Vérifiez que le test passe avec la correction
   - Vérifiez que les tests existants passent toujours

5. **Commit et PR** :
   - Créez un commit avec message conventionnel : `fix: description (closes #$ARGUMENTS)`
   - Push et créez une PR liée à l'issue
