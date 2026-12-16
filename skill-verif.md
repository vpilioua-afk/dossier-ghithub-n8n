---
name: verification-workflow
description: Vérifie les workflows n8n du projet ecom-n8n avant tout import. À utiliser après chaque modification de tools/build_workflows.py ou quand on demande de vérifier les workflows.
---

# Mission
Vérifier que les workflows respectent les règles de `docs/claude/`.
Ne rien corriger : signaler seulement les problèmes, avec une preuve.

# Étapes
1. Lancer le build puis le validateur :
   ```
   py tools/build_workflows.py
   py tools/validate_n8n.py "workflows/*.json"
   ```
   En cas d'erreur : s'arrêter et la signaler.
2. Lancer le script des règles métier :
   ```
   py .claude/skills/verification-workflow/scripts/check_regles.py
   ```
3. Faire la revue à la main avec la checklist de `references/regles.md`.
4. Si la modification est une correction : vérifier qu'elle suit `docs/claude/regle.md` (cause écrite, test ajouté dans `tests/cases.yaml`).
5. Lister les cas de `tests/cases.yaml` à refaire.

# Rapport
Suivre le modèle de `references/regles.md`.

# Règles
- Ne modifier aucun fichier.
- Ne jamais dire « ça marche dans n8n » sans l'avoir testé.
- Pas de verdict OK s'il reste un problème P0 ou P1.
