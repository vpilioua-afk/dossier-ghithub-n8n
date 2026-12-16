# Sécurité (non négociable)

- Publier un produit ou passer une commande AliExpress exige **toujours** une validation Telegram (« Send and Wait ») en amont.
- Un produit est créé en **DRAFT**, jamais en ACTIVE. Seul `10_tool_publier_produit` le passe en ACTIVE, après validation.
- Le serveur MCP (70) ne publie pas, ne paie pas et ne supprime pas. `changer_statut_produit` n'accepte que `candidat` et `a_lancer`.
- Aucun secret dans les fichiers : tout va dans les credentials n8n. Ne jamais afficher une clé, même partiellement.
- Données clients : le strict minimum dans les logs, les tables et les messages Telegram (pas d'adresse complète, d'email ni de téléphone).
- Hors périmètre, à ne pas automatiser : ads, remboursements, SAV client, suppression de produits ou de commandes.
