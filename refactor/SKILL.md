---
description: Refactorise du code de manière sûre. Analyse les dépendances, applique les changements, vérifie les tests, et crée un commit atomique.
disable-model-invocation: true
allowed-tools: Bash(git *) Bash(npm *) Bash(python *) Bash(pip *) Bash(node *) Bash(make *)
---

## Code à refactoriser

$ARGUMENTS

## Instructions

1. **Avant de commencer** :
   - Vérifiez l'état git (`git status`, `git diff`)
   - Assurez-vous que les tests passent avant le refactoring
   - Créez une branche si nécessaire

2. **Analyse** :
   - Identifiez le code cible et ses dépendances
   - Comprenez le comportement actuel
   - Repérez les patterns existants du projet

3. **Refactoring** :
   - Appliquez les changements de manière incrémentale
   - Respectez les conventions du projet
   - Ne changez PAS le comportement externe
   - Gardez le diff minimal et focused

4. **Validation** :
   - Relancez les tests — ils doivent tous passer
   - Vérifiez les types (si applicable)
   - Testez manuellement si possible

5. **Commit** :
   - Un commit atomique par refactor logique
   - Message : `refactor: description concise`
   - Si le refactoring est complexe, decomposez en plusieurs commits
