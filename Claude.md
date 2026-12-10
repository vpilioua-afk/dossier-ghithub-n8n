# Projet d'automatisation de rapport 

## Contexte : 

Mon ami travaille dans entreprise vend du matériel de **pesage, étiquetage, détection de métaux, contrôle visuel et rayons X**. Il fait des **installations, mises en service, du SAV et des vérifications métrologiques légales**. 
Et il passe un temps fou à rédiger des rapports après chaque intervention sur une appli mobile qui s'appelle Bizerba. L'objectif est de créer un worklow n8n qui automatisera toute la rédaction des rapports...
Et possiblement créer un MCP pour le connecter à Bizerba. 

### Ce que contient le rapport : 
- rapport de travail : Type d'intervention (menu), type d'erreur (menu : mécanique, électronique, pneumatique…), 3 interrupteurs (exclusion garantie, erreur répétitive, pas de nouvelle intervention). Si une nouvelle intervention est nécessaire, il faut choisir la raison parmi 14.
- Texte de rapport : Statut avant, mesures réalisées, raison de la panne, statut après, recommandations, essais attestés par le client, puis une phrase de décharge fixe.
- prestations : Une ligne par prestation (déplacement, main d'œuvre client, prép. matériel, atelier, accessoires…), avec date et heure de début et de fin, heures et détails. Il y a des alertes s'il manque le déplacement, la main d'œuvre ou les heures d'arrivée et de départ.
- Opérations, Appareils de location, remarques, sales opportunity : Pas encore vu en détail
- Signature : celle du client 
