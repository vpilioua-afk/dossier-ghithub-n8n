# nom : vérification-workflow
## description : Vérifie les workflows n8n du projet ecom-n8n avant tout import. À utiliser après chaque modification de tools/build_workflows.py ou quand on demande de vérifier les workflows.

# mission : une phrase pour dire que tu vérifies que les workflows respectent les règles de docs/claude/, et une phrase pour dire que tu ne corriges rien et que tu signales seulement.

# Etapes : une ligne par étape, dans l'ordre :

lancer le build puis le validateur (tu as les 2 commandes dans ton README) ;
lancer ton script check_regles.py ;
faire la revue à la main avec la checklist de references/regles.md ;
si c'est une correction : vérifier qu'elle suit regle.md (cause écrite, test ajouté) ;
lister les cas de tests/cases.yaml à refaire.

# rapport : renvoyer vers le modèle qui est dans references/regles.md.

# Règles : Ne modifier aucun fichier.
Ne jamais dire « ça marche dans n8n » sans l'avoir testé.
Pas de verdict OK s'il reste un problème P0 ou P1.
