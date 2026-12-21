# Retour de l'associé — 21 décembre 2026, 22 h : la carte validée, note sur la proposition 10

Chaque demande est une ligne de cette liste. Une ligne n'est cochée qu'une fois faite dans le prototype et testée.

## La carte « 11 modules deviennent 7 mondes » est validée (« je valide ton re-modeling des modules »)

- [x] 7 modules, un par monde : Salle & encaissement, Cuisine & hygiène, Menu & commandes clients, Achats & stocks, Équipe & accès, Clients & fidélité, Finance
- [x] Salle & encaissement réunit Caisse et Réservations : nouvel outil « Plan de salle et réservations » (plan des tables, réservations du jour, arrivée, annulation, table libérée, nouvelle réservation qui propose la plus petite table libre et crée la fiche client)
- [x] Cuisine & hygiène réunit Écran cuisine et HACCP : nouvel outil « Relevés HACCP et DLC » (températures par équipement avec plage, DLC à 3 jours, historique, alerte sur l'Accueil si hors plage ou si le relevé du jour manque)
- [x] Menu & commandes clients : écran d'affichage et affiche papier réunis en un outil « Affichage écran et papier » (5 outils au lieu de 6)
- [x] Menu & commandes clients reprend la livraison client : « Click & collect et livraison » (choix retrait ou livraison, adresse, livreur de l'équipe, statuts En livraison puis Livrée, demande d'avis après livraison)
- [x] Achats & stocks reprend l'approvisionnement : « Listes créées et tournées »
- [x] Équipe & accès : nouvel outil « Planning et pointage » (planning de la semaine modifiable, heures prévues, pointage du jour avec retard ou avance) ; bouton « Pointer mon arrivée / mon départ » sur chaque poste pour les comptes nominatifs
- [x] Clients & fidélité (Fidélité + Campagnes) et Finance restent « à découvrir », avec leur nouvelle description
- [x] Le module Livraison et approvisionnement, Réservations, HACCP et Campagnes disparaissent comme modules séparés
- [x] Bibliothèque des fiches : chaque fiche a un onglet par monde (onglets hygiène et livraison fondus dans Cuisine & hygiène et Menu)
- [x] Bibliothèque des fiches : chaque fiche indique les écrans qui l'utilisent, en tout et onglet par onglet (« Écrans de Cuisine & hygiène qui utilisent cette fiche »), et la liste des fiches indique les écrans qui s'en servent

## Note sur la suite de la proposition 10

- [x] Pour chaque ligne, un bouton « Détail » tout à droite
- [x] Le clic ouvre les informations de ceux qui ont renseigné les pertes : une ligne affichée = un acteur (qui, quand, combien, motif)
- [x] Le système se compile quand on regarde à la semaine ou au mois : choix Aujourd'hui, 7 derniers jours, 30 derniers jours, une ligne par produit
- [x] Le détail est conservé aussi dans l'archivage, sur un mois roulant
- [x] Passé ce délai, le détail n'est plus disponible : on garde juste les informations (totaux par mois et par produit, motifs, nombre de déclarations)
- [x] Durée réglable (réglage du module Cuisine & hygiène : « Détail des pertes conservé », 30 jours par défaut)

## Hors développement

- « La personnalisation dépend du client » : à voir dans le volet commercial, rien à faire dans le prototype.

## Interprétations à valider

- La note parle de « chaque ligne » et des « pertes » : elle est appliquée à l'outil Pertes et casse. Si elle visait aussi les Listes créées (qui a fait quelles courses), il faut le dire.
- Les prix mensuels des 7 modules dans l'onglet Compte sont des exemples.

## Contrôles

- Tests automatiques : modules, réservations, HACCP et alertes, pertes (détail et archives), affichage, livraison, planning, pointage, fiches.
- Contrôle d'affichage : 369 écrans, aucun chevauchement.
