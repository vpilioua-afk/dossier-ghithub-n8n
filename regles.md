# Référence : règles et rapport

## Règles vérifiées par le script

| Règle | Ce qu'elle vérifie | Gravité si cassée |
|---|---|---|
| R1 | Publier un produit ou commander chez AliExpress passe toujours par une validation Telegram (« Send and Wait ») avant | P0 |
| R2 | Le serveur MCP (70) n'appelle que `ID_12_boutique_donnees` et `ID_10_rechercher_commande` | P0 |
| R3 | Les produits sont créés en DRAFT, jamais en ACTIVE | P0 |
| R4 | Les outils 10, 11 et 12 renvoient `{success, data, error, next_step}` | P1 |

## À vérifier à la main

- [ ] Une validation Telegram sans réponse sous 24 h ne déclenche rien toute seule.
- [ ] Une commande reçue deux fois n'est traitée qu'une fois (nœud « Déjà traitée ? »).
- [ ] Un nouveau statut est ajouté dans la liste du README.
- [ ] Un nœud renommé a toutes ses références `$('Nom')` à jour.
- [ ] Les calculs (score, marge, prix) sont faits dans du code, pas par l'IA.
- [ ] Rien d'hors périmètre : ads, remboursements, SAV, suppressions.
- [ ] Aucune erreur masquée : `continueOnFail`, seuil abaissé, contrôle supprimé.

## Gravité

- **P0** : de l'argent dépensé ou un produit publié sans validation, un secret exposé.
- **P1** : une règle importante cassée, des doublons ou des pertes de données possibles.
- **P2** : un comportement fragile, un test manquant.
- **P3** : un détail de lisibilité ou de documentation.

## Modèle de rapport

```
Verdict : OK / À CORRIGER / BLOQUÉ

Vérifié : build · validateur · script · revue à la main (statique seulement)

Problèmes :
- [P?] fichier › nœud : ce qui est faux → correction proposée

Tests à refaire : <id des cas de tests/cases.yaml>

Non vérifié : <ce qui demande n8n ou Shopify>
```

- **OK** : aucun P0 ni P1.
- **À CORRIGER** : au moins un P1 ou un P2.
- **BLOQUÉ** : au moins un P0, ou le build ou le validateur échoue.
