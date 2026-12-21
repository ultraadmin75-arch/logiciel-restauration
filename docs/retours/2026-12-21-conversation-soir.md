# Conversation du 21 décembre 2026, 19 h – 21 h : correctif, module Menu, click & collect, livraison, offre

Chaque demande de la conversation est une ligne de cette liste. Une ligne n'est cochée qu'une fois faite dans le prototype et testée.

## Correctif : Listes créées (Achats & stocks)

- [x] Garder la liste actuelle, avec l'intitulé « Toutes les listes de courses » au lieu de « Liste de courses »
- [x] Ajouter une carte par fournisseur, intitulée « Liste + nom du fournisseur » en haut à gauche
- [x] Même affichage que la carte actuelle : « Confier à » et « Ouvrir en magasin »
- [x] Ajouter l'option « Supprimer cette liste »

## Module Livraison

- [x] Livraison = un module à part : approvisionnement logistique et/ou livraison client en interne (un livreur peut aussi faire les courses)
- [x] L'associé détaillera plus tard : le module reste « à découvrir », décrit mais pas construit
- [x] Les plateformes de livraison (Uber Eats, Deliveroo) ne sont pas ce module

## Module Menu : toutes les interfaces client

- [x] Le module Menu rassemble tous les outils d'interface client : affiche papier, affichage digital, borne, plateformes digitales (click & collect, site, appli)
- [x] Ajouter l'interface click & collect, détaillée par nous
- [x] Le click & collect est connecté au module caisse
- [x] La fiche passerelle est la fiche client
- [x] Un client qui commande remplit ses informations et crée en même temps sa fiche client
- [x] La fiche client est connectée au module Fidélité
- [x] « Site et Google » passe dans le module Menu (ce n'est plus un module à part)

## Offre (réponses de l'équipe)

- [x] Le site n'est pas une option payante : il est compris dans les frais de mise en place (setup)
- [x] Rémunération : un abonnement mensuel (MRR) et des frais de mise en place, qui servent surtout à rémunérer les partenaires commerciaux indépendants
- [x] Les frais de mise en place sont justifiés par la création et la personnalisation du site
- [x] Le site comprend : l'inscription à la carte de fidélité, la roue (avis Google), les QR codes à poser sur les tables et vers la caisse, menant à une page dédiée, et surtout le click & collect (pas de commission de 10 à 30 % comme sur Uber)
- [x] Pas de marketing pour l'instant : un projet épuré de A à Z

## Comment c'est fait

- **Listes créées** : la liste complète s'appelle « Toutes les listes de courses » ; en dessous, une carte « Liste + fournisseur » par fournisseur, chacune avec « Confier à », « Ouvrir en magasin » et « Supprimer cette liste » (avec confirmation, sans toucher au stock). Une liste de fournisseur confiée apparaît chez la personne ; les produits non trouvés partent dans une nouvelle liste confiée à la même personne.
- **Module Livraison** : renommé « Livraison et approvisionnement » (livraison client en interne, tournées, livreur qui fait aussi les courses), à découvrir, en attente du détail de l'associé. Les plateformes externes ne sont plus un module.
- **Module Menu** (ancien Carte & menus) : 6 outils — Plats et menus, Écran d'affichage, Affiche papier, Borne de commande, Click & collect, Site, QR codes et fidélité. C'est un module plus grand que la règle de 3 à 5 outils : à valider avec l'associé (on peut regrouper Borne et Click & collect).
- Les modules « Commande en ligne » et « Site & fiche Google » ont disparu : ils sont dans le module Menu.
- **Click & collect** : le client choisit ses plats (les plats épuisés sont grisés), une heure de retrait, son nom et son téléphone, et coche la fidélité. La commande part en cuisine, est encaissée (paiement en ligne simulé), retire le stock et crée ou met à jour la **fiche client**. Côté restaurant : liste des commandes (Reçue → En préparation → Prête → Retirée) et « commission économisée » par rapport à une plateforme (25 % par défaut, réglable).
- **Borne** : même parcours sur place ou à emporter, paiement par carte simulé ; appareil « Borne d'entrée » sans connexion.
- **Site, QR codes et fidélité** : aperçu du site (horaires, carte à jour, commande), inscription à la fidélité, roue, bouton « Laisser un avis Google », 3 QR codes (tables, caisse, commande à emporter), adresse du site et horaires.
- **Fiche client** (nouveau type) : onglets Infos de base, Toutes les infos, Menu (commandes), Caisse (visites, total), Fidélité (points, à découvrir). Elle est la passerelle entre le site, la caisse et la fidélité.
- **Compte** : abonnement mensuel + section « Mise en place (une fois) » qui liste ce qu'elle comprend. Nouveau document `docs/offre.md`.

## Roue (décision de l'équipe, 21 h 28)

- [x] L'avis Google est une condition obligatoire : sans avis, impossible de tourner la roue (pas de bouton « continuer sans avis »)
- [x] On demande juste un avis, sans demander de note : le client met ce qu'il veut
- [x] Le message : laissez un avis et tentez de gagner un cadeau
- [x] Parcours : 1. laisser son avis (ouvre la page d'avis Google du restaurant) → 2. inscription à la fidélité (nom, téléphone, accord) → 3. roue, un tour par visite
- [x] Demande d'avis aussi après un click & collect retiré (SMS préparé, lien vers la roue) et par les QR codes sur les tables
- Limite technique : Google ne confirme pas qu'un avis a été publié ; l'étape 1 est validée quand le client ouvre la page d'avis.
- Risque noté et assumé par l'équipe : les règles de Google interdisent les contreparties aux avis ; des avis peuvent être supprimés par Google.
