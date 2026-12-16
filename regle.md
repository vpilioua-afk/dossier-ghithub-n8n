## Règles d'or du J-son:

Ne JAMAIS modifier workflows/*.json à la main. On modifie tools/build_workflows.py, puis on régénère.
Sur ce PC, la commande est py et non python.
Si un workflow a été modifié dans n8n, le ré-exporter avant de toucher au script.

# Corriger la cause, pas le symptôme

## Avant toute correction
1. Regarder ce que l'IA ou le nœud a **reçu** en entrée, pas seulement sa sortie. L'erreur vient presque toujours de l'entrée.
2. Classer l'erreur dans une des 3 familles ci-dessous.
3. Se demander : « dans les mêmes conditions, l'erreur revient-elle ? »
   - Oui : la correction ne traite qu'un **symptôme**. Chercher encore.
   - Non : c'est la **cause**. Corriger.

## Les 3 familles de cause

| Famille | Exemple dans ce projet | Correction |
|---|---|---|
| **Info manquante** : l'IA ne reçoit pas une donnée dont elle a besoin | L'IA du workflow 30 propose un mauvais prix : le coût AliExpress n'est pas dans son entrée | Fournir la donnée dans l'entrée |
| **Calcul laissé à l'IA** : on lui demande d'appliquer une règle fixe | L'IA calcule une marge ou un score faux | Faire le calcul dans un nœud Code (`SCORE_JS`, `CONTROLE_JS`) |
| **Source périmée** : la donnée existe mais elle est ancienne ou fausse | Un prix, un coût ou un statut lu dans `produits` ou `commandes_log` n'est plus à jour | Relire ou mettre à jour la source avant de décider |

Cas particulier : si l'info est déjà fournie, juste et à jour, et qu'aucun calcul n'est en jeu, alors ajouter une consigne au prompt **est** la bonne correction.

## Interdit
- Ajouter « sois précis » ou « n'oublie pas X » à un prompt sans avoir vérifié les 3 familles.
- Masquer une erreur sans en trouver la cause :
  - activer `continueOnFail` ou envoyer l'erreur vers une sortie qui l'ignore ;
  - élargir un filtre ou abaisser un seuil ;
  - supprimer un contrôle (adresse, fraude, allégations, prix) ;
  - augmenter les réessais pour une erreur qui n'est pas temporaire.
- Corriger directement un JSON dans `workflows/` : la correction va dans `tools/build_workflows.py`.

## Toute correction se termine par
1. Le cas qui échouait, rejoué avec les mêmes données.
2. Ce cas ajouté dans `tests/cases.yaml`, pour qu'il ne revienne pas.
3. Une phrase dans la réponse : **« Cause : … (famille) → Correction : … → Testé : oui / non »**.
