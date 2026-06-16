---
description: Génère une visualisation interactive de la structure du codebase. Utile pour explorer un nouveau repo, comprendre l'architecture, ou identifier les gros fichiers.
allowed-tools: Bash(python *) Bash(python3 *)
---

# Codebase Visualizer

Générez une vue arbre interactive HTML qui montre la structure du projet avec des dossiers réductibles.

## Instructions

1. Scannez le répertoire courant pour construire l'arbre
2. Pour chaque fichier : nom, taille, extension
3. Pour chaque dossier : taille totale, nombre de fichiers
4. Générez un fichier HTML autonome avec :
   - Sidebar avec résumé (fichiers, dossiers, taille totale, types)
   - Barres de répartition par type de fichier (top 8 par taille)
   - Arbre réductible avec couleurs par extension
5. Ouvrez le fichier dans le navigateur

## Format de sortie

Nom du fichier : `codebase-map.html` dans le répertoire courant.

Utilisez Python 3 avec uniquement les bibliothèques standard ( pathlib, json, webbrowser, html, collections ).
