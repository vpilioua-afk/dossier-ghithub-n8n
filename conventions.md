# Conventions

- Réutiliser les fonctions du script (`config`, `shopify_gql`, `tg_send`, `tg_approve`, `dt`, `exec_wf`, `setn`, `ifn`) au lieu de recréer des nœuds à la main.
- Les sous-workflows 10, 11 et 12 renvoient toujours `{success, data, error, next_step}`.
- AliExpress se branche uniquement dans le workflow 11, en gardant ce contrat. Les autres workflows ne changent pas.
- Statuts autorisés : uniquement ceux listés dans le README. Un nouveau statut impose de mettre le README à jour.
- Une seule version de l'API Shopify : la constante `API` du script.
- Marqueurs à remplacer après import : `ID_…` (IDs de workflows) et `CHOISIR_TABLE_…` (Data Tables). Garder ce format.
- Les noms de nœuds sont référencés par `$('Nom')` : renommer un nœud impose de mettre à jour toutes ses références.
- Calculs et règles fixes : dans du code (nœud Code). L'IA ne sert qu'au jugement : identifier un produit, donner un avis, rédiger.
