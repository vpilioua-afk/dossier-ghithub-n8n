                                  ##Contexte du projet E-commerce :
                                  
13 workflows n8n ont été créer pour un projet e-commerce shopify. Qui fera quasiment tout à la place du commercant avec une validation humaine bien sûr.

voici le but de chaque workflow du premier au dernier :

10_tool_creer_produit_brouillon	: Créer un produit Shopify en brouillon
10	10_tool_publier_produit	: Publier le produit sur la boutique
10	10_tool_rechercher_commande :	Lire une commande Shopify
10	10_tool_marquer_expediee	: Marquer une commande expédiée, avec le numéro de suivi
11	11_tool_fournisseur	: Parler au fournisseur (devis, commande, suivi). Aujourd'hui en mode stub : rien n'est commandé pour de vrai
12	12_tool_boutique_donnees :	Lire et modifier les tables produits et commandes_log
20	20_recherche_produits	: Chaque jour à 7 h, trouver des produits sur TikTok et Meta
30	30_scoring_produits	: Chaque jour à 8 h, noter les produits (règles 60 % + IA 40 %), puis envoyer le top 5 sur Telegram
40	40_fiche_produit	: L'IA rédige la fiche, elle est créée en brouillon, puis publiée seulement après validation Telegram
50	50_commandes	: Contrôler l'adresse et la fraude, demander la validation Telegram, commander chez le fournisseur, puis suivre l'expédition toutes les 2 h
60	60_admin	: Ajouter tags et note sur chaque commande, puis bilan Telegram à 21 h
70	70_mcp_boutique	Serveur MCP : 5 outils pour que Claude lise et pilote la boutique
90	90_error_handler :	Alerte Telegram quand un workflow plante
