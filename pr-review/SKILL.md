---
description: Review approfondie d'une PR ou d'un diff. Vérifie la correction, la sécurité, la performance, et la maintenabilité. Propose des fixes concrets.
context: fork
agent: Explore
---

## Instructions

Analysez le code modifié en profondeur. Pour chaque fichier changé :

1. **Bugs potentiels** : logic errors, race conditions, null dereferences, off-by-one
2. **Sécurité** : injection, XSS, secrets exposés, validation manquante aux frontières
3. **Performance** : N+1 queries, allocations inutiles, algorithmes sous-optimaux
4. **Maintenabilité** : code dupliqué, complexité excessive, nommage unclear
5. **Tests** : cas manquants, assertions faibles, couverture insuffisante
6. **Convention du projet** : respect des patterns existants, style cohérent

Pour chaque finding :
- Indiquez le fichier et la ligne exacte
- Expliquez le problème en 1-2 phrases
- Proposez la correction concrète (code fix)

Classez par priorité : CRITICAL > HIGH > MEDIUM > LOW

Terminez par un résumé : nombre de findings par sévérité, et une recommandation globale (approve / request changes / needs discussion).
