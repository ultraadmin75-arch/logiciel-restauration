# Logiciel restaurant — architecture complète par familles et blocs

Version du 20 décembre 2026

Le logiciel restaurant compte 15 familles et 76 blocs réutilisables (les transformers), construits à partir du meilleur de plus de 40 éditeurs américains et mondiaux. Chaque bloc a sa fiche et la liste complète de ses fonctionnalités ; ce document remplace la version précédente, organisée par briques isolées.

## Principes

Le patron voit des familles qui contiennent des rubriques ; nous construisons des blocs. Chaque rubrique à l’écran est un bloc (un transformer) qu’on développe une fois, qu’on active seul, qu’on vend seul et qu’on réutilise dans d’autres niches.

| Niveau | Ce que c’est | Ce qu’en voit le patron | Exemple |
| --- | --- | --- | --- |
| Famille | Regroupement de blocs proches, vendable en pack | Une entrée du menu | Achats, stocks & marge |
| Bloc (transformer) | Unité développée une fois, activable et vendable seule | Une rubrique de la famille | Factures & lecture automatique |
| Fonctionnalité | Ce que fait le bloc | Un bouton, un écran, un réglage | Alerte de hausse de prix fournisseur |

**La fiche de chaque bloc**

Chaque bloc est décrit sur la même ligne, suivie de la liste de ses fonctionnalités :

- **Rôle** : ce que le bloc règle pour le patron, en une phrase.
- **Faces** : Admin (le patron dans le châssis), Poste (un appareil dédié à l’équipe : caisse, écran cuisine, borne, téléphone serveur), Client (site, QR code, application).
- **Priorité** : MVP (nécessaire pour vendre l’offre d’entrée), V1 (premier produit complet), V2 (approfondissement), Niche (certains types d’établissement seulement).
- **Friction** : Faible (s’active seul), Moyenne (réglage ou matériel simple), Forte (reprise de données, matériel, formation).
- **Impact** : l’indicateur que le bloc fait bouger : chiffre d’affaires, marge, fréquence de visite, temps, pertes, conformité.
- **Inspiré de** : les éditeurs qui font le mieux ce bloc aujourd’hui.
- **Réutilisé par** : les autres niches du catalogue qui peuvent reprendre le bloc.

**Règles de construction**

- Un bloc ne crée jamais sa propre copie d’un client, d’un produit, d’une commande, d’un paiement ou d’un employé : il utilise les objets partagés du châssis.
- Un bloc ne connaît aucun pays : tout ce qui dépend d’une loi locale passe par un pack pays (famille 12).
- Un bloc ne connaît aucune niche : le vocabulaire et les réglages par défaut viennent du dictionnaire et de la recette de la niche.
- Une spécificité de niche est d’abord une option d’un bloc existant ; elle ne devient un bloc que si l’essentiel de sa logique lui est propre.

**Le gabarit commun à tous les blocs**

Côté admin, chaque bloc s’ouvre sur les quatre mêmes onglets, affichés en haut de la page du bloc (la navigation du châssis reste en place) :

1. **Tableau de bord du bloc** : les indicateurs propres au bloc. Le patron choisit lesquels remontent sur l’Accueil du châssis et lesquels sont visibles selon le rôle de chaque utilisateur.
2. **Interfaces** : la liste nommée des sorties du bloc (« Écran d’affichage n°1 », « Affiche du menu du jour », « Création des menus »), chacune active sur des appareils et pour des utilisateurs précis, renommable, avec un bouton pour en ajouter. Le bloc en propose par défaut ; le patron en ajoute ou en retire.
3. **Fiches** : les données du bloc sous forme de fiches, avec création, familles et sous-familles libres, import, vue d’ensemble en arborescence et champs affichés ou masqués pour toutes les fiches d’une famille.
4. **Réglages** : description du bloc, utilisateurs autorisés, notice et tutoriels partageables, réglages internes.

Côté équipe, l’utilisateur d’un poste arrive directement sur son interface, sans passer par ces onglets.

**Chaque fiche sait où elle sert.** Une fiche partagée (ingrédient, client, produit) affiche la liste des éléments qui l’utilisent (les menus contenant cet ingrédient) et la liste des blocs qui peuvent l’exploiter, y compris ceux que le client n’a pas encore activés, avec un accès à leur notice.

## Famille 0 — Châssis

Le châssis porte les objets partagés et l’infrastructure de toutes nos niches. Il n’est jamais vendu seul : il est inclus dans chaque abonnement.

### Bloc 0.1 — Compte & établissements

**Rôle** : décrire l’entreprise, ses sites et leurs horaires · **Faces** : Admin · **Priorité** : MVP · **Friction** : Faible · **Impact** : base du multi-sites · **Inspiré de** : Toast, Zenoti · **Réutilisé par** : toutes les niches

- Fiche entreprise : raison sociale, identifiants légaux, logo, coordonnées
- Un ou plusieurs établissements, chacun avec adresse, fuseau horaire, devise et langue
- Horaires d’ouverture par jour et par service, fermetures exceptionnelles, jours fériés
- Groupes d’établissements (région, enseigne, franchise)
- Sélecteur d’établissement en haut de chaque écran, vue groupe consolidée
- Deux niveaux de réglages visuellement distincts : groupe et établissement

### Bloc 0.2 — Utilisateurs, rôles & accès

**Rôle** : chacun voit et fait uniquement ce qui le concerne · **Faces** : Admin, Poste · **Priorité** : MVP · **Friction** : Faible · **Impact** : contrôle, fraude interne réduite · **Inspiré de** : Toast, Fresha, Famly, Procore · **Réutilisé par** : toutes les niches

- Rôles modèles fournis par niche (patron, manager, serveur, cuisine, comptable)
- Droits case par case, séparés entre voir, modifier et valider
- Périmètre par établissement
- Code PIN à 4 chiffres pour s’identifier sur un appareil partagé
- Validation par un manager pour les actions sensibles (remise, annulation, remboursement)
- Double authentification pour l’accès admin
- Journal des actions : qui, quoi, quand, sur quel appareil
- Accès invité pour le comptable ou un consultant, limité et temporaire

* Le patron règle les droits une fois par rôle, puis attribue à chaque personne un rôle et les appareils sur lesquels elle peut se connecter
* Historique des connexions par personne et par appareil (heures, durée), exploitable par le pointage si le patron l’active

### Bloc 0.3 — Appareils & postes

**Rôle** : transformer n’importe quelle tablette en caisse, écran cuisine ou borne en 30 secondes · **Faces** : Admin, Poste · **Priorité** : MVP · **Friction** : Faible · **Impact** : installation sans technicien · **Inspiré de** : Toast, Square · **Réutilisé par** : toutes les niches avec un comptoir ou un atelier

- Appairage par QR code, appareil verrouillé sur un rôle (mode kiosque)
- Liste des appareils avec leur état : en ligne, batterie, dernière synchro, version
- Mode hors ligne : ventes et commandes enregistrées puis resynchronisées
- Imprimantes, tiroirs-caisses, balances, terminaux de paiement associés à un poste
- Mises à jour à distance et redémarrage à distance
- Remplacement d’un appareil en panne sans perte de réglages

* Un appareil n’affiche que les modules qui lui sont attribués : la caisse ne montre que la caisse, l’écran cuisine que la cuisine
* Écran de connexion du poste : uniquement les personnes autorisées sur cet appareil, sous forme de boutons à leur nom, puis code personnel à 4 chiffres
* Dans une grande structure, seuls les salariés planifiés aujourd’hui sur ce poste apparaissent, pour garder une liste courte
* Changement d’utilisateur en un geste pendant le service, chaque vente et chaque action rattachée à la bonne personne
* Verrouillage automatique après une période d’inactivité réglable
* Connexion possible par badge sans contact en option
* Connexion qui fonctionne aussi hors ligne

### Bloc 0.4 — Accueil, alertes & assistant

**Rôle** : le rituel du matin du patron, puis le fil des choses à traiter · **Faces** : Admin (web et application patron) · **Priorité** : MVP · **Friction** : Faible · **Impact** : temps de pilotage, réactivité · **Inspiré de** : Shopify, Jobber, Owner, Toast IQ · **Réutilisé par** : toutes les niches

- Briefing du jour : chiffres de la veille, réservations et commandes prévues, météo, alertes
- Quatre à six indicateurs choisis par le patron, widgets fournis par chaque bloc actif
- Liste « À traiter » : avis sans réponse, commande bloquée, facture à valider, rupture
- Post-its et notes épinglées
- Notifications dans l’application, push et SMS selon la gravité
- Recherche globale (clients, commandes, produits, factures) avec raccourci clavier
- Assistant IA en langage naturel, qui répond sur toutes les données et agit sur demande
- Application patron mobile avec actions rapides : rembourser, mettre en rupture, fermer un canal

### Bloc 0.5 — Réglages, dictionnaire & aide

**Rôle** : tout est prêt par défaut et tout reste modifiable · **Faces** : Admin · **Priorité** : MVP · **Friction** : Faible · **Impact** : onboarding sans paramétrage · **Inspiré de** : Glofox (dictionnaire), ROLLER (aide par écran), Famly · **Réutilisé par** : toutes les niches

- Réglages en cascade : défaut de la niche, puis établissement, puis appareil ou personne
- Bouton « revenir aux réglages par défaut » partout
- Dictionnaire de termes propre à chaque niche, modifiable par le client
- Assistant de démarrage guidé par étapes, avec barre de progression
- Aide liée à l’écran ouvert : tutoriel, vidéo courte, notice partageable
- Chat d’assistance avec un assistant IA, puis un humain

### Bloc 0.6 — Abonnement, modules & parrainage

**Rôle** : faire grandir le panier du client depuis l’intérieur du produit · **Faces** : Admin · **Priorité** : MVP · **Friction** : Faible · **Impact** : revenu par client · **Inspiré de** : Toast (page Produits), Shopify, ROLLER · **Réutilisé par** : toutes les niches

- Page Modules : blocs actifs, blocs disponibles grisés avec notice et démonstration
- Activation en un clic, essai gratuit d’un bloc pendant une période définie
- Offres de modules contextuelles, là où le besoin apparaît
- Packs par famille à prix réduit
- Factures de l’abonnement, moyen de paiement, historique
- Parrainage entre restaurateurs : lien, suivi des filleuls, gains

### Bloc 0.7 — Données & intégrations

**Rôle** : importer l’existant, exporter librement, se connecter aux autres outils · **Faces** : Admin · **Priorité** : MVP pour l’import, V2 pour le reste · **Friction** : Moyenne · **Impact** : lève la peur de changer de logiciel · **Inspiré de** : Toast, Deliverect, Olo · **Réutilisé par** : toutes les niches

- Import de clients, produits et historique depuis un fichier ou un ancien logiciel
- Exports CSV et Excel de tous les tableaux
- API ouverte et webhooks
- Place de marché d’intégrations (comptabilité, paie, fournisseurs, livraison)
- Connexion des données à un assistant IA externe
- Consentements et droits des clients selon la loi applicable (RGPD en Europe)
- Sauvegardes et reprise après incident

* Types de fiches personnalisés créés par le client (par exemple « dépenses exceptionnelles »), avec familles, sous-familles et champs libres
* Pour chaque fiche, liste des éléments et des blocs qui l’utilisent

## Famille 1 — Vitrine & acquisition

Cette famille fait venir des clients et les fait arriver sur les canaux du restaurant plutôt que sur ceux des plateformes. C’est l’entrée de l’offre de premier appel.

### Bloc 1.1 — Site web du restaurant

**Rôle** : un site qui transforme les visiteurs en commandes et en réservations · **Faces** : Client, Admin · **Priorité** : MVP · **Friction** : Faible · **Impact** : commandes directes, image de marque · **Inspiré de** : Owner, Popmenu, BentoBox · **Réutilisé par** : toutes les niches B2C

- Site généré automatiquement à partir de la carte, des photos et de la fiche Google
- Thèmes à la marque : couleurs, logo, typographies, domaine personnalisé
- Boutons d’action toujours visibles : commander, réserver, appeler, itinéraire
- Carte interactive avec photos, allergènes et avis par plat
- Pages par établissement pour les groupes
- Pages locales par quartier ou ville desservie, pensées pour le référencement
- Page événements avec vente de places
- Boutique en ligne : cartes cadeaux, produits dérivés, épicerie, coffrets
- Page recrutement reliée au bloc Recrutement
- Formulaires de privatisation et de traiteur reliés aux blocs concernés
- Accessibilité aux personnes handicapées, rapidité d’affichage sur mobile
- Modifications sans compétence technique, depuis le téléphone
- Mesure des visites, des conversions et des sources de trafic

### Bloc 1.2 — Présence locale & référencement

**Rôle** : être trouvé sur Google, les cartes et les moteurs IA, avec des informations toujours justes · **Faces** : Admin · **Priorité** : MVP · **Friction** : Faible · **Impact** : visibilité, appels et itinéraires · **Inspiré de** : Owner, Olo, Slice, Ovation · **Réutilisé par** : toutes les niches B2C

- Synchronisation de la fiche Google : horaires, horaires exceptionnels, carte, photos, liens
- Boutons Commander et Réserver sur la fiche Google
- Synchronisation des annuaires : Apple Plans, Bing, TripAdvisor, Yelp et annuaires locaux
- Suivi du classement sur les recherches clés (« pizza près de moi »)
- Publications Google programmées : nouveautés, offres, événements
- Réponse aux questions posées sur la fiche Google
- Données structurées pour être cité par les assistants IA et les moteurs de recherche
- Alerte quand une information est modifiée par un tiers sur une fiche

### Bloc 1.3 — Publicité & réseaux sociaux

**Rôle** : acheter de nouveaux clients sans agence · **Faces** : Admin · **Priorité** : V2 · **Friction** : Moyenne · **Impact** : nouveaux clients, coût d’acquisition · **Inspiré de** : Toast Advertising, Popmenu, SpotOn · **Réutilisé par** : toutes les niches B2C

- Campagnes Google et Meta lancées depuis l’admin, avec budget plafonné
- Audiences construites depuis le fichier clients (clients similaires, clients inactifs)
- Publications sociales proposées par l’IA à partir des plats, des avis et des événements
- Calendrier de publication multi-réseaux
- Mesure du chiffre d’affaires réellement généré par chaque campagne

### Bloc 1.4 — Annuaires & places de marché

**Rôle** : être présent sur les applications où les clients cherchent un restaurant, sans en dépendre · **Faces** : Admin · **Priorité** : V2 · **Friction** : Moyenne · **Impact** : visibilité, nouveaux clients · **Inspiré de** : TheFork, Resy, Toast Local, Fresha · **Réutilisé par** : niches avec plateformes de réservation

- Connexion aux applications de réservation et de commande grand public
- Disponibilités et carte synchronisées
- Coût par client acquis via chaque application
- Conversion des clients venus d’une application vers le fichier du restaurant

## Famille 2 — Carte & offre

La carte est le carrefour du logiciel : tous les canaux la lisent, la cuisine l’exécute, les stocks la décrémentent. Elle est saisie une seule fois et déclinée par canal, par horaire et par site.

### Bloc 2.1 — Carte & produits

**Rôle** : une seule carte pour tous les canaux · **Faces** : Admin · **Priorité** : MVP · **Friction** : Moyenne, réduite par l’import IA · **Impact** : zéro double saisie, erreurs de commande · **Inspiré de** : Toast, Square, Deliverect · **Réutilisé par** : boulangeries, commerces de bouche, cavistes, buvettes de loisirs

- Import de la carte par IA depuis une photo, un PDF ou un site existant
- Hiérarchie : cartes, catégories, produits, groupes d’options, options
- Options obligatoires ou facultatives, minimum et maximum, prix par option
- Options en langage naturel (« sans », « à part », « bien cuit ») pour une saisie rapide
- Formules et menus composés (entrée-plat-dessert, menu burger, menu enfant)
- Configurateur de produit : moitié-moitié, taille, base, cuisson, composition libre
- Produits au poids ou au volume, avec balance connectée
- Photos, descriptions, badges (végétarien, épicé, fait maison, nouveauté)
- Allergènes réglementaires et régimes par produit, propagés depuis les recettes
- Taux de taxe par produit et par mode de consommation (fourni par le pack pays)
- Carte multilingue avec traduction automatique
- Duplication de produits et modifications en masse
- Aperçu de la carte telle qu’elle apparaît sur chaque canal

### Bloc 2.2 — Disponibilité & publication

**Rôle** : la bonne carte, au bon moment, sur le bon canal · **Faces** : Admin, Poste · **Priorité** : MVP · **Friction** : Faible · **Impact** : annulations, avis négatifs, cannibalisation · **Inspiré de** : Toast, Otter, Deliverect, Square · **Réutilisé par** : toutes les niches qui vendent un catalogue

- Cartes par service (midi, soir, brunch, happy hour) et par jour
- Visibilité d’un produit par canal : sur place, à emporter, livraison, borne, plateformes
- Rupture en un clic depuis la caisse, l’écran cuisine ou l’application patron, retirée partout
- Retour automatique en vente le lendemain ou à une heure choisie
- Rupture automatique quand un ingrédient tombe à zéro en stock
- Quantités limitées (« 20 parts de tarte du jour »), décomptées en direct
- Publication programmée d’une nouvelle carte ou de nouveaux prix
- Carte mère pour un groupe, variantes locales de prix et de produits
- Historique des versions de la carte

### Bloc 2.3 — Prix & promotions

**Rôle** : protéger la marge et remplir les heures creuses · **Faces** : Admin, Client · **Priorité** : V1 · **Friction** : Faible · **Impact** : marge, remplissage · **Inspiré de** : Deliverect, Toast, Square, Fresha · **Réutilisé par** : toutes les niches qui vendent

- Prix différents par canal pour absorber les commissions des plateformes
- Prix différents par établissement
- Promotions programmées : jour, créneau, produit, canal, montant minimum
- Codes promo à usage unique ou limité, suivis par campagne
- Offres « un acheté, un offert », remise sur le deuxième, menu à prix fixe
- Prix d’heures creuses et prix dynamiques selon l’affluence
- Arrondis de prix et prix psychologiques proposés automatiquement
- Simulation de l’effet d’un changement de prix sur la marge

### Bloc 2.4 — Suggestions & ventes additionnelles

**Rôle** : augmenter le ticket moyen sur chaque canal · **Faces** : Client, Poste · **Priorité** : V1 · **Friction** : Faible · **Impact** : ticket moyen · **Inspiré de** : Bite (Bite Lift), Olo, Owner, Toast · **Réutilisé par** : toutes les niches qui vendent

- Suggestions associées à un produit (boisson, accompagnement, dessert)
- Montée en gamme proposée (« passez en grande taille »)
- Suggestions personnalisées selon l’historique du client, l’heure et la météo
- Suggestions identiques sur la borne, le site, l’application et la caisse
- Rappel au serveur des suggestions à proposer
- Mesure du chiffre d’affaires généré par chaque suggestion
- Test de plusieurs suggestions pour garder la meilleure

### Bloc 2.5 — Affichage & supports de carte

**Rôle** : produire tous les supports de la carte depuis les mêmes fiches, sans graphiste · **Faces** : Poste (écrans muraux), Admin · **Priorité** : V1 · **Friction** : Faible · **Impact** : temps, supports toujours à jour, ventes des produits mis en avant · **Inspiré de** : proposition de l’associé (module Menus), Toast, Popmenu · **Réutilisé par** : boulangeries, cafés, loisirs, commerces

- Écrans d’affichage numérotés, chacun avec sa sélection de menus, sa mise en page et son arrière-plan
- Mise à jour directe des écrans connectés, export par clé USB ou fichier pour les autres
- Affiches papier ou numériques (menu du jour, ardoise, offre spéciale) générées par IA selon des consignes simples
- Carte imprimable et carte en ligne par QR code
- Modification d’un prix depuis un support répercutée sur la fiche et sur tous les canaux
- Historique des dernières éditions et idées de mise en page proposées

## Famille 3 — Commandes

Toutes les commandes, quel que soit le canal, deviennent le même objet et suivent le même parcours jusqu’à la cuisine. Ajouter un canal revient à ajouter une face, pas un logiciel.

### Bloc 3.1 — Commande en ligne directe

**Rôle** : vendre à emporter et en livraison sans commission · **Faces** : Client, Admin · **Priorité** : MVP · **Friction** : Faible · **Impact** : marge récupérée sur les plateformes, fichier clients · **Inspiré de** : Owner, Olo, Toast, Innovorder · **Réutilisé par** : boulangeries, traiteurs, fermes, cavistes

- Commande à emporter, en livraison, programmée pour plus tard
- Créneaux de retrait limités selon la capacité réelle de la cuisine
- Orientation automatique vers l’établissement ouvert le plus proche
- Paiement en un clic sans création de compte, portefeuilles mobiles
- Compte client facultatif avec adresses et moyens de paiement mémorisés
- Recommande en un clic (« comme la dernière fois »)
- Suivi de la commande en temps réel par page de suivi et SMS
- Retrait au comptoir, en casier ou sur le parking (le client signale son arrivée)
- Minimum de commande, frais de service, frais et zones de livraison
- Pourboire en ligne pour l’équipe ou le livreur
- Relance automatique des paniers abandonnés
- Pause des commandes en ligne en cas de rush, avec message au client
- Commande depuis Google, Instagram et un lien partageable

### Bloc 3.2 — Commande à table & au comptoir par QR code

**Rôle** : laisser le client commander et recommander depuis son téléphone · **Faces** : Client, Poste · **Priorité** : V1 · **Friction** : Faible · **Impact** : ticket moyen, besoin en personnel · **Inspiré de** : sunday, me&u, Toast, Innovorder · **Réutilisé par** : bars, cafés, loisirs, campings, hôtels

- QR code par table, par zone ou au comptoir
- Commande en plusieurs fois sur une seule note de table
- Commande groupée : chacun ajoute ses plats depuis son téléphone
- Appel du serveur et demande d’addition depuis la table
- Paiement à la fin ou à chaque commande, au choix du restaurant
- Le serveur garde la main : validation des commandes si le restaurant le souhaite
- Version au comptoir : le client commande et est appelé quand c’est prêt
- Capture du contact et inscription à la fidélité en passant

### Bloc 3.3 — Borne & caisse libre-service

**Rôle** : absorber les pics d’affluence et vendre plus à chaque commande · **Faces** : Poste (borne) · **Priorité** : Niche (fast-food, cafés, loisirs) · **Friction** : Moyenne sur tablette, Forte sur borne dédiée · **Impact** : ticket moyen, file d’attente, coût du personnel · **Inspiré de** : Bite, Innovorder, Grubbrr, Mashgin · **Réutilisé par** : loisirs, cinémas, stades, cantines

- Borne sur tablette du marché ou sur borne dédiée, aux couleurs du restaurant
- Parcours multilingue, gros boutons, accessibilité
- Suggestions personnalisées par IA à chaque étape
- Identification du client par téléphone ou QR fidélité, propositions selon son historique
- Paiement par carte intégré ou paiement au comptoir
- Numéro de commande ou chevalet de table
- Mode attente : vidéos promotionnelles quand personne ne commande
- Reconnaissance des plats par caméra (plateau posé, addition calculée) pour les self-services

### Bloc 3.4 — Téléphone & IA vocale

**Rôle** : ne plus perdre un seul appel, même en plein rush · **Faces** : Poste, Admin · **Priorité** : V1 · **Friction** : Faible · **Impact** : commandes et réservations récupérées, temps du personnel · **Inspiré de** : Owner AI Phone, Loman, Slang AI, Popmenu, SoundHound, Presto · **Réutilisé par** : toutes les niches qui reçoivent des appels

- Écran de commande téléphonique identique au comptoir et au web
- Identification de l’appelant : fiche client et dernières commandes affichées
- Agent vocal IA disponible 24 h/24 qui prend la commande complète avec options et suppléments
- Paiement pendant l’appel ou lien de paiement par SMS
- Prise de réservation par l’agent vocal, reliée au cahier de réservation
- Réponses aux questions fréquentes (horaires, parking, allergènes, privatisations)
- Transfert vers un humain selon des règles
- Plusieurs langues
- Statistiques : appels reçus, manqués, convertis, chiffre d’affaires généré

### Bloc 3.5 — Traiteur, groupes & précommandes

**Rôle** : capter les grosses commandes planifiées · **Faces** : Client, Admin · **Priorité** : V1 · **Friction** : Faible · **Impact** : paniers élevés, CA hors service · **Inspiré de** : Owner, Olo Catering, Deliverect Direct, BentoBox, Caterease · **Réutilisé par** : traiteurs, boulangeries, salles de réception

- Carte traiteur séparée, quantités par nombre de personnes
- Délai de préparation minimal par produit (24 h, 48 h)
- Devis en ligne, acompte, solde, signature électronique
- Commandes de fêtes (bûches, galettes, gâteaux) avec date de retrait
- Comptes entreprises avec facturation mensuelle
- Commandes récurrentes (plateaux du lundi pour une entreprise)
- Bon de préparation et bon de livraison imprimables
- Location de matériel et personnel de service ajoutés au devis

### Bloc 3.6 — Application à la marque

**Rôle** : être sur l’écran d’accueil du téléphone des meilleurs clients · **Faces** : Client · **Priorité** : V2 · **Friction** : Moyenne · **Impact** : fréquence de commande · **Inspiré de** : Owner, Thanx, Toast · **Réutilisé par** : toutes les niches B2C

- Application iOS et Android aux couleurs du restaurant, sans développement
- Commande, réservation, fidélité, cartes cadeaux au même endroit
- Notifications push ciblées
- Carte de fidélité aussi disponible dans le portefeuille du téléphone, sans application
- Invitation à télécharger l’application après une commande en salle

### Bloc 3.7 — Drive

**Rôle** : servir la file de voitures le plus vite possible · **Faces** : Poste · **Priorité** : Niche · **Friction** : Forte · **Impact** : débit du drive · **Inspiré de** : Toast Drive-Thru, Presto, SoundHound · **Réutilisé par** : fast-food uniquement

- Écran de prise de commande optimisé pour la vitesse
- Écran de confirmation pour le client
- Prise de commande vocale par IA
- Chronométrage de chaque voiture et alertes de lenteur

## Famille 4 — Salle & réservations

Réservation, liste d’attente, plan de salle et caisse partagent le même état de chaque table. C’est ce partage qui supprime les ressaisies entre l’accueil, la salle et la caisse, et qui permet de reconnaître chaque client à table.

### Bloc 4.1 — Réservations

**Rôle** : remplir la salle sans commission et sans tables vides · **Faces** : Client, Poste (tablette d’accueil), Admin · **Priorité** : V1 · **Friction** : Faible · **Impact** : couverts, taux d’absence, fichier clients · **Inspiré de** : SevenRooms, Toast Tables, Resy, Tock, Zenchef, OpenTable · **Réutilisé par** : campings, loisirs, padel, salles événementielles, salons

- Widget de réservation sur le site, la fiche Google, Instagram, sans frais par couvert
- Cahier de réservation par jour et par service, saisie rapide au téléphone
- Règles de capacité : couverts par créneau, taille de groupe, durée de repas par taille
- Politique anti-absence au choix : gratuite, empreinte bancaire, acompte, prépaiement
- Règles différentes selon le jour, le service, la taille du groupe ou l’événement
- Confirmation, rappel et demande de reconfirmation automatiques par SMS et e-mail
- Annulation et modification en libre-service par le client
- Frais d’absence prélevés en un clic selon la politique acceptée
- Synchronisation avec les applications de réservation, sans double réservation
- Fermeture des créneaux en ligne quand la salle est pleine, ouverture de la liste d’attente
- Statistiques : taux d’absence, couverts par canal, délai moyen de réservation

### Bloc 4.2 — Liste d’attente

**Rôle** : servir les clients sans réservation sans les perdre · **Faces** : Client, Poste · **Priorité** : V1 · **Friction** : Faible · **Impact** : couverts supplémentaires · **Inspiré de** : SevenRooms, Toast Tables, Yelp Guest Manager · **Réutilisé par** : salons, loisirs, services publics de proximité

- Inscription en ligne ou sur place, temps d’attente estimé automatiquement
- SMS quand la table est prête, réponse du client pour confirmer ou annuler
- Position dans la file visible sur le téléphone du client
- Proposition d’un verre au bar ou de la carte en attendant
- Statistiques : temps d’attente réel, abandons

### Bloc 4.3 — Plan de salle & service

**Rôle** : faire tourner les tables et servir sans erreur · **Faces** : Poste (téléphone serveur, tablette d’accueil, caisse), Admin · **Priorité** : V1 · **Friction** : Moyenne · **Impact** : rotation des tables, ticket moyen, erreurs · **Inspiré de** : SevenRooms, Square, Toast, Resy · **Réutilisé par** : salles événementielles, bowlings, karaokés

- Plan de salle par zone (salle, terrasse, bar, étage), modifiable par glisser-déposer
- Statut de chaque table en direct : réservée, installée, en commande, plat servi, addition, libre
- Placement proposé automatiquement selon la taille du groupe et la durée prévue
- Sections attribuées aux serveurs, répartition équitable des tables
- Fiche client à table : allergies, occasion, nombre de visites, dépenses, préférences
- Commande par siège et envoi des plats par service (entrées, plats, desserts)
- Transferts et fusions de tables et de notes
- Chronomètre par table, alerte quand une table attend trop
- Vue d’ensemble pour le maître d’hôtel sur tablette

### Bloc 4.4 — Expériences, événements & privatisations

**Rôle** : vendre autre chose qu’une table : une expérience, une soirée, une salle · **Faces** : Client, Admin · **Priorité** : V2 · **Friction** : Faible · **Impact** : CA événementiel, ticket moyen, trésorerie · **Inspiré de** : Tock, SevenRooms, BentoBox, Tripleseat · **Réutilisé par** : domaines viticoles, salles de réception, loisirs

- Expériences prépayées : table du chef, menu dégustation, cours de cuisine, brunch
- Billetterie d’événements avec places limitées et paliers de prix
- Options à ajouter à la réservation : champagne, gâteau, décoration
- Demande de privatisation en ligne, devis, acompte, contrat signé
- Menu de groupe choisi à l’avance, liste des allergies des convives
- Calendrier des événements et des salles privatisables

### Bloc 4.5 — Nuit, bars & carrés VIP

**Rôle** : sécuriser et maximiser la dépense d’une soirée · **Faces** : Client, Poste · **Priorité** : Niche · **Friction** : Faible · **Impact** : CA par soirée, impayés · **Inspiré de** : Tablelist, SevenRooms, SpotOn · **Réutilisé par** : clubs, salles de concert, bowlings

- Guest-list par promoteur, entrées scannées à la porte
- Réservation de carrés avec minimum de consommation et acompte
- Notes ouvertes préautorisées sur la carte bancaire
- Interface en mode sombre pour la salle
- Suivi des meilleurs clients de la nuit pour les relances

## Famille 5 — Caisse & paiements

La caisse enregistre, le paiement encaisse : deux blocs distincts. On peut ainsi vendre le paiement à table ou le paiement en ligne à un restaurant qui garde sa caisse actuelle, puis lui vendre la caisse plus tard.

### Bloc 5.1 — Caisse

**Rôle** : encaisser vite, sans erreur et dans les règles · **Faces** : Poste (caisse fixe, téléphone ou terminal portable), Admin · **Priorité** : V1 · **Friction** : Forte (changement de caisse, formation, certification) · **Impact** : rapidité, contrôle, conformité · **Inspiré de** : Toast, Square, SpotOn, Lightspeed, Slice · **Réutilisé par** : boulangeries, cafés, bars, commerces, loisirs

- Écran de vente configurable par poste : grille de produits, favoris, recherche, scan
- Modes de service : sur place, à emporter, livraison, comptoir, table
- Saisie rapide au comptoir pour enchaîner les commandes
- Remises, offerts, annulations et retours avec motif et validation manager
- Notes ouvertes, notes en attente, réouverture d’une note clôturée
- Partage de note par article, par siège, en parts égales
- Plusieurs moyens de paiement sur une même note
- Ticket imprimé, par SMS ou par e-mail, au choix du client
- Fond de caisse, ouverture, comptage, écarts justifiés, clôture de service
- Fonctionnement hors ligne avec resynchronisation
- Mode sombre pour les bars et les salles tamisées
- Certification fiscale de la caisse fournie par le pack pays (NF525 en France)
- Journal inaltérable de toutes les opérations

### Bloc 5.2 — Paiements

**Rôle** : accepter tous les moyens de paiement et suivre chaque euro jusqu’au compte bancaire · **Faces** : Poste, Client, Admin · **Priorité** : MVP pour le paiement en ligne, V1 pour le reste · **Friction** : Moyenne · **Impact** : conversion, coût du paiement, trésorerie · **Inspiré de** : Toast, Square, Olo Pay, Stripe · **Réutilisé par** : toutes les niches

- Paiement en ligne : carte, portefeuilles mobiles, paiement sans compte
- Terminal de paiement intégré à la caisse, sans ressaisie du montant
- Paiement sur le téléphone du serveur, sans terminal
- Liens de paiement envoyés par SMS ou e-mail (acompte, solde, commande téléphonique)
- Empreinte bancaire, préautorisation et acompte
- Pourboire proposé au paiement, montants suggérés configurables
- Moyens de paiement locaux fournis par le pack pays (titres-restaurant en France)
- Remboursements totaux ou partiels, avoirs
- Versements sur le compte bancaire, détail des frais par transaction
- Rapprochement automatique ventes, encaissements et virements reçus
- Détection de la fraude et réponse automatique aux contestations
- Prélèvement pour les abonnements et les comptes entreprises

### Bloc 5.3 — Paiement à table

**Rôle** : supprimer l’attente de l’addition · **Faces** : Client, Poste · **Priorité** : V1 · **Friction** : Faible · **Impact** : rotation des tables, pourboires, avis Google · **Inspiré de** : sunday, Toast, Zenchef · **Réutilisé par** : bars, cafés, hôtels, loisirs

- QR code sur la table ou sur le ticket, relié à la note de la table
- Partage de la note par article, par personne ou montant libre, y compris une bouteille partagée
- Pourboire en un geste, montants présélectionnés
- Ticket numérique et inscription à la fidélité après le paiement
- Invitation à laisser un avis juste après le paiement
- Fermeture automatique de la table en caisse quand tout est payé
- Aucun frais facturé au client final (les frais cachés sont critiqués chez certains concurrents)

### Bloc 5.4 — Cartes cadeaux & avoirs

**Rôle** : encaisser aujourd’hui des ventes de demain · **Faces** : Client, Poste, Admin · **Priorité** : V1 · **Friction** : Faible · **Impact** : trésorerie, nouveaux clients · **Inspiré de** : Toast, Square, BentoBox, Paytronix · **Réutilisé par** : toutes les niches B2C

- Cartes cadeaux numériques vendues en ligne, envoi programmé avec message
- Cartes physiques activées en caisse
- Utilisation en caisse, en ligne et à la borne
- Solde consultable par le client, rechargement
- Offres saisonnières (« 50 € achetés, 10 € offerts »)
- Ventes aux entreprises en volume
- Suivi des soldes non utilisés et de leur traitement comptable

## Famille 6 — Cuisine & production

La cuisine reçoit une seule file de commandes, tous canaux confondus, et sa capacité réelle pilote les délais annoncés en ligne. La production en amont (mise en place, fabrication par lots) se planifie à partir des ventes prévues.

### Bloc 6.1 — Écran cuisine

**Rôle** : chaque poste voit ce qu’il doit faire, dans l’ordre, au bon moment · **Faces** : Poste · **Priorité** : MVP en version tickets imprimés, V1 en écran · **Friction** : Moyenne · **Impact** : erreurs, temps de préparation, papier · **Inspiré de** : Toast, Square, Lightspeed, Owner, Crunchtime · **Réutilisé par** : boulangeries, traiteurs, bars à cocktails, ateliers

- Tickets imprimés par poste pour démarrer sans écran
- Écran cuisine affichant les commandes de tous les canaux, avec le canal et l’heure promise
- Routage par poste : chaud, froid, grill, pâtisserie, bar ; chaque poste ne voit que ses articles
- Statuts : nouveau, en cours, prêt, récupéré ; changement en un toucher ou par commande au pied
- Couleurs selon le temps écoulé, alerte de retard
- Vue de synthèse : total des articles à lancer (12 frites, 8 burgers)
- Envoi par service : les plats sont lancés quand le serveur l’ordonne
- Écran de passe pour le chef, qui vérifie et envoie les commandes complètes
- Allergies et modifications mises en évidence
- Rappel d’une commande déjà terminée
- Mesure des temps de préparation par plat, par poste et par heure

### Bloc 6.2 — Rythme & capacité

**Rôle** : ne jamais promettre ce que la cuisine ne peut pas tenir · **Faces** : Admin, Poste · **Priorité** : V1 · **Friction** : Faible · **Impact** : retards, annulations, avis négatifs · **Inspiré de** : Otter, Slice, Toast · **Réutilisé par** : boulangeries, traiteurs, ateliers

- Capacité par créneau en nombre de commandes ou d’articles
- Délai annoncé ajusté automatiquement selon la charge réelle
- Fermeture temporaire des créneaux en ligne ou d’une plateforme en cas de surcharge
- Ajustement manuel du délai minute par minute depuis l’écran cuisine
- Commandes programmées lancées au bon moment selon leur heure de retrait

### Bloc 6.3 — Préparation & production

**Rôle** : préparer la bonne quantité, ni plus ni moins · **Faces** : Poste (tablette cuisine), Admin · **Priorité** : V2, Niche pour la production centrale · **Friction** : Moyenne · **Impact** : gaspillage, ruptures, qualité constante · **Inspiré de** : Restaurant365 (Smart Prep), Lineup.ai, Nory, Apicbase, Crunchtime · **Réutilisé par** : boulangeries, traiteurs, ateliers alimentaires

- Liste de mise en place du jour calculée à partir des ventes prévues par produit
- Plan de production par lot pour les boulangeries et les traiteurs
- Fiches de fabrication avec photos et dressage, affichées en cuisine
- Étiquettes de préparation : nom, date, date limite, allergènes, préparateur
- Décrémentation du stock des ingrédients à chaque production
- Production centrale : commandes des points de vente vers la cuisine centrale, bons de livraison
- Suivi des invendus et des pertes de production

### Bloc 6.4 — Écrans clients

**Rôle** : informer le client sans mobiliser l’équipe · **Faces** : Poste (écran mural, écran client de caisse) · **Priorité** : Niche · **Friction** : Moyenne · **Impact** : file au comptoir, appels, transparence · **Inspiré de** : Toast (Order Ready Boards), Lightspeed, Innovorder · **Réutilisé par** : boulangeries, loisirs, services avec file d’attente

- Écran « commande prête » avec numéros ou prénoms
- SMS « c’est prêt » envoyé au moment où la commande sort
- Écran client face à la caisse : articles, total, pourboire, inscription fidélité
- Écrans de carte numériques mis à jour depuis la carte (prix, ruptures, offres)

## Famille 7 — Livraison & plateformes

Les plateformes restent un canal d’acquisition utile. Le but est de les gérer sans effort, d’en mesurer le coût réel et de faire basculer leurs clients vers la commande directe.

### Bloc 7.1 — Centre des plateformes

**Rôle** : toutes les plateformes sur un seul écran et une seule carte · **Faces** : Poste, Admin · **Priorité** : V1 · **Friction** : Moyenne · **Impact** : commandes manquées, temps, erreurs · **Inspiré de** : Otter, Deliverect, Slice · **Réutilisé par** : boulangeries, épiceries fines, fleuristes

- Commandes de toutes les plateformes dans la même file que les commandes directes
- Acceptation et impression automatiques, envoi direct en cuisine et en caisse
- Carte, prix, horaires et ruptures synchronisés sur toutes les plateformes
- Pause d’une plateforme pendant un rush sans fermer les autres
- Surveillance des vitrines : alerte si une plateforme affiche le restaurant fermé par erreur
- Promotions de plateformes programmées aux heures creuses
- Marge réelle par plateforme : commissions, promotions et remboursements déduits
- Contestation des remboursements et des erreurs facturées par les plateformes
- Bascule vers la commande directe : code promo et lien imprimés dans chaque sac

### Bloc 7.2 — Livraison

**Rôle** : livrer les commandes directes sans dépendre d’une plateforme · **Faces** : Client, Poste (application livreur), Admin · **Priorité** : V1 pour la livraison à la demande, Niche pour les livreurs maison · **Friction** : Faible à Moyenne · **Impact** : marge sur la livraison, délais tenus · **Inspiré de** : Owner, Toast Delivery Services, Deliverect Dispatch, Onfleet, Slice · **Réutilisé par** : fleuristes, épiceries, pressings, coursiers

- Zones dessinées sur une carte, frais et minimum par zone
- Coursier tiers commandé automatiquement, choisi selon le prix, le délai et la zone
- Livreurs maison : application, regroupement de commandes, tournées optimisées
- Suivi du livreur en temps réel pour le client
- Paiement à la porte par lecteur de carte mobile
- Preuve de livraison par photo
- Gestion des incidents : retard, commande abîmée, remboursement partiel

### Bloc 7.3 — Marques virtuelles

**Rôle** : vendre plusieurs enseignes depuis la même cuisine · **Faces** : Admin · **Priorité** : Niche · **Friction** : Faible · **Impact** : CA par cuisine · **Inspiré de** : Otter, Deliverect · **Réutilisé par** : dark kitchens, traiteurs

- Plusieurs marques avec leur propre carte, logo et vitrine en ligne
- Toutes les commandes dans la même cuisine, identifiées par marque
- Ingrédients partagés entre marques pour le stock et le coût matière
- Rentabilité par marque et par plateforme

## Famille 8 — Clients & fidélité

Le fichier clients se construit tout seul à chaque commande, réservation et paiement, en ligne comme en salle. La fidélité sert à identifier le client autant qu’à le récompenser.

### Bloc 8.1 — Fichier clients

**Rôle** : une fiche unique par client, enrichie automatiquement · **Faces** : Admin, Poste (fiche à table et en caisse) · **Priorité** : MVP · **Friction** : Faible · **Impact** : ciblage, service personnalisé, valeur client · **Inspiré de** : SevenRooms, Thanx, Olo, Toast · **Réutilisé par** : toutes les niches B2C

- Fiche unifiée : commandes en ligne et en salle, réservations, paiements, avis, fidélité
- Indicateurs : visites, dépense totale, panier moyen, dernière visite, canal et plats préférés
- Étiquettes automatiques par règles : habitué, nouveau, à risque, gros panier, avis négatif
- Étiquettes libres : allergie, préférence de table, amateur de vin
- Notes des serveurs nettoyées et standardisées par IA
- Segmentation par récence, fréquence et montant
- Liste des habitués qui décrochent, avec action proposée
- Fusion automatique des doublons (même téléphone, même carte bancaire)
- Vue multi-établissements pour les groupes
- Export et suppression sur demande du client, selon la loi applicable

### Bloc 8.2 — Capture & identification

**Rôle** : reconnaître le client à chaque passage, surtout en salle où il reste anonyme · **Faces** : Client, Poste · **Priorité** : MVP pour la capture en ligne, V1 en salle · **Friction** : Faible · **Impact** : taille du fichier, part du CA identifiée · **Inspiré de** : Thanx (carte bancaire liée), Owner (inscription à la caisse), sunday · **Réutilisé par** : toutes les niches B2C

- Capture du prénom, du téléphone, de l’e-mail et du consentement à la commande
- Inscription en caisse : le serveur saisit le numéro, le client reçoit son lien par SMS
- Ticket numérique par SMS ou e-mail au lieu du papier
- QR code sur la table, le ticket ou le comptoir avec un avantage à la clé
- Reconnaissance du client par sa carte bancaire, sans application ni carte de fidélité
- Date d’anniversaire demandée contre une récompense
- Wi-Fi invité contre e-mail et consentement
- Taux de capture mesuré par établissement, par canal et par employé

### Bloc 8.3 — Programme de fidélité

**Rôle** : donner une raison concrète de revenir plus souvent · **Faces** : Client, Poste, Admin · **Priorité** : V1 · **Friction** : Faible · **Impact** : fréquence de visite, part des ventes fidélisées · **Inspiré de** : Thanx, Paytronix, Punchh, Owner, Toast · **Réutilisé par** : toutes les niches B2C

- Modèles au choix : points, carte à tampons, cagnotte en euros, paliers
- Valable en ligne, en salle, à la borne et sur l’application
- Récompenses autres que des remises : accès prioritaire, plat secret, expérience
- Récompenses ciblées par client plutôt que des remises génériques
- Carte de fidélité dans le portefeuille du téléphone, sans application
- Porte-monnaie prépayé avec bonus au rechargement
- Parrainage client : le parrain et le filleul sont récompensés
- Gestion de la dette de fidélité (points non utilisés) et de son coût
- Mesure du CA généré par les membres par rapport aux non-membres

### Bloc 8.4 — Abonnements & clubs

**Rôle** : transformer les habitués en revenu récurrent · **Faces** : Client, Admin · **Priorité** : Niche · **Friction** : Faible · **Impact** : revenu récurrent, fréquence · **Inspiré de** : Commerce7 (club vin), Paytronix, Fresha · **Réutilisé par** : domaines viticoles, microbrasseries, cafés, salles de sport

- Formules mensuelles : café illimité, menus du midi, club des membres
- Prélèvement automatique, pause et résiliation en libre-service
- Avantages membres appliqués automatiquement en caisse et en ligne
- Envois périodiques (coffret, bouteilles) avec choix du membre

## Famille 9 — Marketing & réputation

Le marketing tourne seul : des parcours automatiques couvrent l’essentiel, l’IA prépare le reste, et chaque euro généré est mesuré. La réputation se travaille en amont, en rattrapant les clients mécontents avant qu’ils publient.

### Bloc 9.1 — Campagnes

**Rôle** : envoyer le bon message au bon client, sur le bon canal · **Faces** : Admin · **Priorité** : V1 · **Friction** : Faible · **Impact** : ventes immédiates, fréquence · **Inspiré de** : SevenRooms, Owner, Toast, SpotOn · **Réutilisé par** : toutes les niches B2C

- Campagnes SMS, e-mail, WhatsApp et notifications push
- Éditeur simple avec modèles prêts par occasion (Saint-Valentin, fête des mères, nouvelle carte)
- Ciblage par segment, étiquette, établissement, plat commandé
- Lien de commande ou de réservation intégré à chaque message
- Offres d’heures creuses envoyées quand l’activité prévue est faible
- Test de deux versions d’un message
- Respect des consentements, désinscription en un clic, plafonds d’envoi
- Chiffre d’affaires attribué à chaque campagne

### Bloc 9.2 — Parcours automatiques

**Rôle** : faire revenir les clients sans y penser · **Faces** : Admin · **Priorité** : V1 · **Friction** : Faible · **Impact** : taux de retour, fréquence · **Inspiré de** : Thanx, Owner, SevenRooms, Popmenu · **Réutilisé par** : toutes les niches B2C

- Bibliothèque de parcours prêts à activer
- Bienvenue après la première commande ou visite
- Deuxième visite encouragée dans les 30 jours
- Relance des clients inactifs selon leur rythme habituel
- Anniversaire et date d’inscription
- Panier abandonné en ligne
- Remerciement après un avis positif
- Parcours déclenchés par les achats en salle autant qu’en ligne

### Bloc 9.3 — Avis & réputation

**Rôle** : plus d’avis, une meilleure note, des réponses rapides · **Faces** : Admin, Client · **Priorité** : MVP · **Friction** : Faible · **Impact** : note Google, visibilité locale · **Inspiré de** : sunday, Owner, Ovation, SevenRooms, Popmenu · **Réutilisé par** : toutes les niches B2C

- Demande d’avis envoyée au bon moment après le repas, la commande ou le paiement
- Tous les clients invités à publier : le tri des avis est interdit par Google
- Boîte de réputation : Google, TripAdvisor, plateformes de livraison au même endroit
- Réponses rédigées par IA dans le ton du restaurant, à valider
- Alerte immédiate sur un avis négatif
- Thèmes récurrents détectés par IA (attente, plats froids, bruit)
- Avis rattachés au plat, au serveur, à l’établissement
- Comparaison avec les concurrents du quartier

### Bloc 9.4 — Retours clients & rattrapage

**Rôle** : savoir ce que pense le client moyen et rattraper le mécontent avant qu’il parte · **Faces** : Client, Admin · **Priorité** : V1 · **Friction** : Faible · **Impact** : clients récupérés, note moyenne, qualité · **Inspiré de** : Ovation, Thanx, Famly · **Réutilisé par** : toutes les niches B2C

- Questionnaire de deux questions par SMS ou QR code après chaque visite
- Alerte au manager en temps réel sur un retour négatif
- Réponse directe au client par SMS, avec geste commercial en deux clics
- Suivi des clients récupérés et de la valeur sauvée
- Questionnaires longs pour tester un nouveau plat ou après une ouverture
- Tableau des irritants par établissement, par service, par canal

### Bloc 9.5 — Agent marketing IA

**Rôle** : un responsable marketing qui travaille seul pour le restaurant · **Faces** : Admin · **Priorité** : V2 · **Friction** : Faible · **Impact** : CA marketing, temps du patron · **Inspiré de** : Toast IQ Grow, Popmenu, SpotOn Marketing Assist, Thanx AI · **Réutilisé par** : toutes les niches B2C

- Calendrier marketing du mois proposé par l’IA, à valider en un clic
- Messages, visuels et publications rédigés dans le ton du restaurant
- Audiences construites automatiquement à partir des données clients
- Ajustement selon les résultats des campagnes précédentes
- Rapport mensuel en langage clair

## Famille 10 — Achats, stocks & marge

La marge se joue entre la facture fournisseur et l’assiette. Ces sept blocs relient prix d’achat, recettes, ventes et inventaires pour montrer chaque jour où part l’argent.

**La chaîne de données, de l’achat à la décision.** Chaque mouvement de marchandise laisse une trace, ce qui permet au logiciel de dire où part l’argent :

1. **Entrée** : facture lue, courses validées ou réception contrôlée ; le stock augmente et le prix d’achat se met à jour.
2. **Coût** : le prix d’achat recalcule le coût de revient de chaque ingrédient, plat et menu.
3. **Vente** : chaque vente (caisse, en ligne, plateforme) retire du stock les ingrédients de la recette.
4. **Perte** : chaque perte déclarée retire du stock avec un motif (casse, péremption, offert, erreur).
5. **Contrôle** : l’inventaire réel est comparé au stock théorique ; ce qui manque sans motif est signalé (trois salades lundi, deux vendues, zéro mercredi : une salade a disparu).
6. **Décision** : hit-parade, nanar-parade, alertes de coût et de pertes.
7. **Réassort** : liste de courses et commandes calculées sur la couverture voulue, puis retour à l’étape 1.

Les ruptures remontent automatiquement à la carte (bloc 2.2) et les coûts au compte de résultat quotidien (bloc 12.3).

**Saisir partout, analyser au même endroit.** Chaque saisie se fait là où le geste a lieu : le cuisinier met un produit à zéro depuis l’écran cuisine, le serveur déclare un offert à la caisse, le patron valide ses courses en magasin. Toutes ces saisies mettent à jour les mêmes fiches. Les calculs de recoupement (écarts, pertes, marge) sont réunis dans le tableau de bord du patron, dans le bloc 10.7.

**Une analyse qui s’adapte à la taille.** Un grand établissement fait des inventaires complets et obtient des écarts précis au centime. Un petit restaurant qui compte seulement ses 20 produits les plus chers obtient quand même une alerte fiable : « il y a un problème sur les pertes » ou « sur la marge appliquée ». Le logiciel indique toujours le niveau de précision de chaque chiffre.

### Bloc 10.1 — Catalogue matière

**Rôle** : la référence unique de tout ce que le restaurant achète · **Faces** : Admin · **Priorité** : V1 · **Friction** : Moyenne, réduite par la création automatique depuis les factures · **Impact** : base du coût matière · **Inspiré de** : MarketMan, MarginEdge, Apicbase · **Réutilisé par** : toutes les niches qui achètent et stockent

- Articles et ingrédients créés automatiquement à partir des factures lues
- Unités d’achat, de stock et d’utilisation, avec conversions (carton, kilo, portion)
- Plusieurs fournisseurs par article, avec leurs références et leurs prix
- Rapprochement d’un même produit vendu sous des noms différents par plusieurs fournisseurs
- Familles d’achat (viande, boissons, emballages, entretien) pour les budgets
- Allergènes et informations nutritionnelles à la source
- Codes-barres

* Fiches fournitures non alimentaires (emballages, entretien, petit matériel) et fiches dépenses exceptionnelles
* Prix d’achat enregistré hors taxe avec son taux, pour un coût de revient juste
* Pour chaque ingrédient, liste des plats et menus qui l’utilisent

### Bloc 10.2 — Achats & fournisseurs

**Rôle** : commander juste, au bon prix, et vérifier ce qui arrive · **Faces** : Admin, Poste (téléphone à la réception) · **Priorité** : V2 · **Friction** : Moyenne · **Impact** : coût d’achat, ruptures, argent récupéré · **Inspiré de** : MarketMan, Restaurant365 (Smart Ordering), Nory, MarginEdge · **Réutilisé par** : toutes les niches qui achètent

- Fiches fournisseurs : contacts, jours de livraison, minimum de commande, franco de port
- Bons de commande envoyés par e-mail, SMS, portail ou échange de données avec le fournisseur
- Commande suggérée selon le stock, les ventes prévues et les délais
- Validation par le patron au-delà d’un montant
- Comparaison des prix d’un même produit entre fournisseurs
- Réception sur téléphone : quantités, état, température, réceptions partielles
- Avoirs à réclamer générés automatiquement en cas d’écart
- Suivi des délais et des litiges par fournisseur
- Budgets d’achat par famille, alerte de dépassement

* Réception contrôlée : quantités livrées pointées contre le bon de commande et la facture, produit par produit
* Détection des colis manquants par recoupement (facturé, non reçu ou non retrouvé à l’inventaire), même quand la livraison n’a pas été pointée
* Réclamation au fournisseur ou à la centrale d’achat préparée automatiquement, avec les preuves (bon de livraison, facture, comptage)
* Suivi des réclamations : envoyées, acceptées, refusées, avoirs reçus et montant récupéré dans l’année

### Bloc 10.3 — Factures & lecture automatique

**Rôle** : ne plus jamais saisir une facture · **Faces** : Admin, Poste (photo à la livraison) · **Priorité** : V1 · **Friction** : Faible · **Impact** : temps, hausses de prix repérées, comptabilité à jour · **Inspiré de** : MarginEdge, Toast xtraCHEF, MarketMan · **Réutilisé par** : toutes les niches qui achètent

- Factures reçues par photo, e-mail transféré, PDF ou facture électronique
- Lecture ligne par ligne : produit, quantité, prix unitaire, taxes
- Vérification humaine des lignes douteuses pour une précision totale
- Rapprochement commande, réception et facture
- Alerte de hausse de prix unitaire, chiffrée sur les plats concernés
- Détection des doublons et des erreurs de calcul
- Factures à payer, échéances, paiement des fournisseurs depuis le logiciel
- Envoi au logiciel comptable avec le bon plan comptable

### Bloc 10.4 — Inventaire & comptages

**Rôle** : savoir ce qu’il y a en stock et ce que ça vaut · **Faces** : Poste (téléphone, tablette), Admin · **Priorité** : V2 · **Friction** : Moyenne · **Impact** : temps d’inventaire, valeur du stock fiable · **Inspiré de** : Restaurant365, MarketMan, MarginEdge, Nory · **Réutilisé par** : toutes les niches qui stockent

- Zones de stockage (chambre froide, réserve, cave, bar) avec l’ordre de comptage
- Comptage sur téléphone par scan, à la voix ou par photo
- Inventaires complets et inventaires tournants sur quelques produits
- Stock théorique en temps réel, décrémenté par les ventes et les productions
- Seuils d’alerte et stock minimum par produit
- Transferts entre établissements
- Valorisation au coût moyen pondéré, premier entré premier sorti ou dernier prix
- Suivi des dates limites avec alerte avant péremption

* Mise à jour rapide du stock depuis n’importe quel poste où la fiche apparaît (« il n’y en a plus » en cuisine met le produit à zéro et le signale en rupture)
* Inventaire bilan annuel valorisé : valeur du stock théorique comparée à la valeur du stock réel
* Mode simplifié pour les petites structures : comptage des seuls produits clés, choisis par le logiciel selon leur valeur et leur risque

### Bloc 10.5 — Recettes & coût de revient

**Rôle** : connaître le coût exact de chaque plat, en continu · **Faces** : Admin, Poste (fiche en cuisine) · **Priorité** : V1 · **Friction** : Forte, réduite par la recette générée par IA · **Impact** : prix de vente justes, marge · **Inspiré de** : MarketMan, MarginEdge, Apicbase, Toast xtraCHEF · **Réutilisé par** : boulangeries, traiteurs, ateliers (sous forme de nomenclatures)

- Fiches recettes avec ingrédients, quantités, photos et étapes
- Sous-recettes (sauces, fonds, pâtes) utilisables dans plusieurs plats
- Pertes de parage et de cuisson, rendement
- Coût de revient mis à jour automatiquement à chaque nouvelle facture
- Coût matière et coût boisson en euros et en pourcentage du prix de vente
- Prix de vente conseillé pour une marge cible
- Recette proposée par IA à partir du nom du plat et du stock, à ajuster
- Allergènes et valeurs nutritionnelles calculés et transmis à la carte
- Recettes partagées entre établissements pour un groupe

### Bloc 10.6 — Pertes & offerts

**Rôle** : séparer la perte subie du vrai coût matière · **Faces** : Poste, Admin · **Priorité** : V1 · **Friction** : Faible · **Impact** : pertes mesurées puis réduites · **Inspiré de** : MarketMan, Restaurant365, Nory · **Réutilisé par** : toutes les niches avec des denrées

- Déclaration en deux touches avec motif : péremption, erreur cuisine, offert client, repas du personnel, casse, vol
- Photo facultative, auteur et heure enregistrés
- Valeur de chaque perte au coût de revient
- Invendus de fin de journée, avec proposition de vente à prix réduit
- Classement des pertes par produit, motif, poste et employé

* Valeur totale des pertes par jour, semaine et mois, avec un seuil d’alerte (par exemple 150 € par jour)
* Taux de perte par ingrédient, rattaché aux plats qui l’utilisent (un fromage acheté pour un seul sandwich peu vendu)

### Bloc 10.7 — Contrôle de marge

**Rôle** : montrer où la marge se perd et quoi faire · **Faces** : Admin · **Priorité** : V2 · **Friction** : Faible une fois les recettes en place · **Impact** : coût matière réduit, coulage détecté · **Inspiré de** : MarketMan, MarginEdge, Restaurant365 · **Réutilisé par** : toutes les niches avec des denrées

- Écart entre consommation théorique (ventes × recettes) et consommation réelle (inventaires), par produit
- Coût matière théorique et réel par période
- Classement des plats selon marge et popularité : stars, énigmes, chevaux de labour, poids morts
- Action proposée pour chaque plat : monter le prix, mettre en avant, revoir la recette, retirer
- Simulation de prix et de recettes sur la marge globale
- Plus fortes hausses de prix du mois et leur effet
- Alerte quand le coût matière dépasse un seuil

* Hit-parade et nanar-parade sur trois niveaux : ingrédients, plats, menus
* Règle pour les meilleures ventes : stock sécurisé avec des jours de couverture en plus, alerte de rupture récurrente (la feta en rupture chaque jour à 10 h)
* Règle pour les nanars : aller à la rupture, retirer le produit ou l’ingrédient qui ne sert qu’à lui
* Manque à gagner des ruptures : ventes perdues estimées pendant l’indisponibilité d’un produit
* Écart inexpliqué distingué des pertes déclarées : ce qui n’a pas de motif signale un vol ou un oubli

- Écart théorique contre réel (AvT) : consommation théorique (ventes multipliées par les recettes) comparée à la consommation réelle (inventaires), par produit, en quantité et en valeur
- Chiffre d’affaires théorique des marchandises achetées comparé au chiffre d’affaires réel (5 000 € achetés devaient rapporter 15 000 €, la caisse en montre 10 000 € : il manque 5 000 €)
- Pistes d’explication proposées pour chaque écart : ventes non enregistrées, pertes non déclarées, prix ou portions non respectés, vol, colis manquant, erreur de saisie
- Comparaison des écarts d’une période à l’autre, pour voir si une action a fonctionné

### Bloc 10.8 — Liste de courses

**Rôle** : ne rien oublier et acheter la juste quantité quand le patron fait ses courses lui-même (grossiste, marché) · **Faces** : application patron et salarié (mode courses), Admin · **Priorité** : V1 · **Friction** : Faible · **Impact** : oublis, erreurs de quantité, ruptures, temps · **Inspiré de** : proposition de l’associé (commande automatique en magasin), Restaurant365, MarketMan · **Réutilisé par** : boulangeries, snacks, food trucks, petits commerces

- Liste urgente : produits sous le seuil ou en rupture
- Liste automatique calculée sur la couverture voulue (deux ou trois jours selon le rythme des courses), les ventes prévues et le stock théorique
- Listes manuelles et modèles (« liste du lundi »), créés et modifiés librement
- Tri par magasin ou fournisseur, puis par rayon
- Mode « en magasin » : le produit est coché quand il est pris, la quantité et le prix payé sont ajustés
- Validation de la liste : entrée en stock et achat enregistrés sans saisir de facture, ticket photographié et rapproché ensuite
- Bascule d’un produit entre courses et commande fournisseur
- Meilleures ventes sécurisées avec une marge de stock, nanars exclus automatiquement

## Famille 11 — Équipe

Le personnel est, avec la matière, le premier poste de coût. Ces blocs couvrent tout le parcours du salarié, du recrutement à la paie, et relient les heures travaillées aux ventes. Toutes les règles de droit du travail viennent du pack pays.

### Bloc 11.1 — Planning

**Rôle** : le bon nombre de personnes au bon moment, en quelques minutes · **Faces** : Admin, application salarié · **Priorité** : V1 · **Friction** : Faible · **Impact** : coût du travail, temps du manager · **Inspiré de** : 7shifts, SpotOn Teamwork, Lineup.ai, Nory, Skello · **Réutilisé par** : toutes les niches qui emploient

- Planning par glisser-déposer, modèles réutilisables, copie de la semaine précédente
- Besoin en personnel calculé à partir des ventes, réservations et commandes prévues, au quart d’heure
- Planning généré automatiquement selon les disponibilités, les compétences et le budget
- Coût du planning comparé au chiffre d’affaires prévu
- Alertes de conformité : durées maximales, repos, pauses, majorations (règles du pack pays)
- Disponibilités, congés et absences saisis par les salariés
- Échanges de services entre salariés, validés par le manager
- Publication et notification de chaque changement par push ou SMS
- Planning multi-établissements et personnel partagé

### Bloc 11.2 — Pointage & temps

**Rôle** : des heures réelles fiables, sans triche · **Faces** : Poste (caisse ou tablette), application salarié, Admin · **Priorité** : V1 · **Friction** : Faible · **Impact** : heures payées en trop, heures supplémentaires · **Inspiré de** : Homebase, 7shifts, Toast · **Réutilisé par** : toutes les niches qui emploient

- Badgeuse sur la caisse ou une tablette, avec code PIN et photo pour éviter le pointage pour un collègue
- Pointage sur téléphone limité à l’adresse de l’établissement
- Blocage des pointages trop en avance
- Pauses enregistrées et contrôlées
- Heures prévues comparées aux heures réelles, retards et dépassements signalés
- Alerte avant le passage en heures supplémentaires
- Ratio coût du travail sur ventes en direct pendant le service
- Validation des feuilles de temps par le manager

### Bloc 11.3 — Paie & pourboires

**Rôle** : des variables de paie justes sans ressaisie · **Faces** : Admin, application salarié · **Priorité** : V1 pour l’export, V2 pour les pourboires · **Friction** : Faible · **Impact** : temps de paie, erreurs, confiance de l’équipe · **Inspiré de** : 7shifts, Toast, SpotOn Teamwork, Skello, Combo · **Réutilisé par** : toutes les niches qui emploient

- Variables de paie : heures, majorations, primes, repas, absences, calculées selon la convention
- Export vers le logiciel de paie ou le cabinet comptable, ou paie intégrée selon le pays
- Répartition des pourboires selon des règles (salle, cuisine, points par poste)
- Historique des pourboires visible par chaque salarié
- Avance sur salaire à la demande là où la loi le permet
- Bulletins de paie et documents accessibles dans l’application salarié

### Bloc 11.4 — Recrutement & intégration

**Rôle** : recruter vite dans un métier à fort turnover · **Faces** : Client (page carrières), Admin, application salarié · **Priorité** : V2 · **Friction** : Faible · **Impact** : délai de recrutement, coût d’embauche · **Inspiré de** : Homebase, 7shifts, Harri, Owner · **Réutilisé par** : toutes les niches qui emploient

- Annonces pré-rédigées par poste, diffusées sur les sites d’emploi et la page carrières
- Candidatures centralisées, tri, notes, prise de rendez-vous
- Présélection des candidats par appel vocal IA
- Dossier d’embauche en ligne : documents, signature, déclarations préparées
- Le nouveau salarié est ajouté au planning, au pointage et aux groupes de discussion dès son premier jour

### Bloc 11.5 — Formation

**Rôle** : rendre un nouveau salarié opérationnel rapidement · **Faces** : application salarié, Admin · **Priorité** : V2 · **Friction** : Faible · **Impact** : temps de formation, erreurs, qualité constante · **Inspiré de** : 7shifts, Crunchtime · **Réutilisé par** : toutes les niches qui emploient

- Modules courts sur la carte, la caisse, l’hygiène et le service, créés par IA à partir des données du restaurant
- Quiz sur la carte et les allergènes
- Parcours d’intégration par poste
- Suivi de la progression et des certificats obligatoires

### Bloc 11.6 — Communication & tâches d’équipe

**Rôle** : remplacer les groupes de messagerie personnels et les cahiers · **Faces** : application salarié, Poste, Admin · **Priorité** : V1 · **Friction** : Faible · **Impact** : oublis, temps de coordination · **Inspiré de** : Homebase, 7shifts, Restaurant365, Crunchtime · **Réutilisé par** : toutes les niches qui emploient

- Messagerie d’équipe par établissement et par poste, avec accusés de lecture
- Annonces importantes à confirmer par chaque salarié
- Cahier de liaison entre services et entre managers
- Listes de tâches d’ouverture, de fermeture et de nettoyage, cochées et horodatées
- Performance par salarié : ventes, ticket moyen, suggestions vendues, retours clients
- Challenges d’équipe sur un produit ou un indicateur

## Famille 12 — Finance & conformité

Cette famille transforme l’activité en chiffres comptables justes et porte les packs pays : tout ce qui dépend d’une loi locale y est isolé, pour que les autres blocs restent identiques dans tous les pays.

### Bloc 12.1 — Clôtures & comptabilité

**Rôle** : une comptabilité à jour sans ressaisie · **Faces** : Admin, accès comptable · **Priorité** : V1 · **Friction** : Faible · **Impact** : honoraires comptables, temps, erreurs · **Inspiré de** : Restaurant365, MarginEdge, Toast · **Réutilisé par** : toutes les niches

- Clôture de service, de journée et de mois, totaux par moyen de paiement et par taux de taxe
- Écritures de ventes, encaissements, achats et taxes générées automatiquement
- Plan comptable paramétrable, correspondances prêtes pour les logiciels comptables courants
- Rapprochement bancaire des encaissements, des commissions et des virements des plateformes
- Accès direct et limité pour l’expert-comptable
- Archivage légal des ventes et des pièces

### Bloc 12.2 — Facturation & facture électronique

**Rôle** : facturer les clients professionnels et recevoir les factures fournisseurs au format légal · **Faces** : Admin · **Priorité** : V1 · **Friction** : Moyenne · **Impact** : conformité, délai de paiement · **Inspiré de** : éditeurs de facturation européens · **Réutilisé par** : toutes les niches avec des clients professionnels

- Devis, factures, avoirs et acomptes pour le traiteur, les entreprises et les privatisations
- Facture électronique émise et reçue via la plateforme exigée par le pays
- Transmission des données de vente exigées par l’administration, selon le pays
- Relances automatiques des impayés
- Paiement des factures par lien

### Bloc 12.3 — Compte de résultat quotidien & trésorerie

**Rôle** : connaître sa rentabilité chaque jour, pas un mois plus tard · **Faces** : Admin, application patron · **Priorité** : V2 · **Friction** : Faible une fois les factures et le pointage en place · **Impact** : décisions rapides sur les coûts · **Inspiré de** : MarginEdge (compte de résultat quotidien), Restaurant365, SpotOn Profit Assist, Nory · **Réutilisé par** : toutes les niches

- Compte de résultat maîtrisable chaque jour : ventes, coût matière, coût du travail, coût principal
- Budgets par famille de dépenses avec suivi en direct
- Trésorerie prévisionnelle sur 30 à 90 jours : encaissements, factures à payer, salaires, taxes
- Explication par IA des écarts (« pourquoi mon coût matière a-t-il augmenté cette semaine ? »)
- Comparaison entre établissements et avec l’année précédente

### Bloc 12.4 — Multi-sites & franchise

**Rôle** : piloter un réseau comme un seul restaurant · **Faces** : Admin (niveau groupe) · **Priorité** : V2 · **Friction** : Moyenne · **Impact** : cohérence, temps du siège · **Inspiré de** : Toast, Zenoti, Tekmetric, Crunchtime · **Réutilisé par** : toutes les niches en réseau

- Carte, prix, rôles, modèles et réglages poussés du siège vers les sites
- Exceptions locales autorisées ou verrouillées par le siège
- Tableau de bord comparant tous les sites
- Redevances de franchise calculées sur le chiffre d’affaires
- Facturation entre la cuisine centrale et les points de vente
- Transferts de stock et de personnel entre sites

### Bloc 12.5 — Packs pays

**Rôle** : rendre le produit conforme dans chaque pays sans toucher aux autres blocs · **Faces** : invisible pour le client, activé selon le pays de l’établissement · **Priorité** : MVP pour le pays de lancement · **Friction** : Faible pour le client · **Impact** : droit de vendre dans un pays · **Réutilisé par** : toutes les niches

Chaque pack remplit les mêmes emplacements standard ; les blocs appellent l’emplacement sans savoir quel pays répond. Les exemples étrangers sont indicatifs et à vérifier avant chaque lancement.

| Emplacement | Ce que le pack fournit | Exemple France | Exemples ailleurs |
| --- | --- | --- | --- |
| Certification de caisse | Inaltérabilité, signature, archivage des ventes | NF525 | Dispositifs de sécurité fiscale en Allemagne, caisse télétransmise en Italie |
| Taxes | Taux et règles par produit et mode de consommation | TVA 5,5 / 10 / 20 % | Taxe de vente par État et par ville aux États-Unis |
| Moyens de paiement locaux | Moyens propres au pays et leur rapprochement | Titres-restaurant dématérialisés | Moyens dominants de chaque marché |
| Facture électronique | Format, plateforme d’échange, transmission des données | Réception obligatoire depuis septembre 2026, émission en septembre 2027 pour les PME ([economie.gouv.fr](https://economie.gouv.fr/actualites/facturation-electronique-entre-entreprises-coup-denvoi-de-la-reforme)) | Formats nationaux |
| Droit du travail | Conventions, durées, majorations, variables de paie | Conventions HCR, restauration rapide, boulangerie | Heures supplémentaires et pauses par État aux États-Unis |
| Pourboires | Règles de partage et de déclaration | Pourboire facultatif | Partage réglementé aux États-Unis |
| Mentions de la carte | Allergènes, origines, affichage des prix | 14 allergènes, origine des viandes, fait maison | Règles d’étiquetage locales |
| Hygiène | Points de contrôle et registres attendus | Plan de maîtrise sanitaire | Référentiels d’inspection locaux |
| Données personnelles | Consentements, conservation, droits des clients | RGPD | Lois de chaque État ou pays |
| Langue, monnaie, formats | Traductions, devise, dates, adresses | Français, euro | Toutes les langues visées |
| Partenaires locaux | Plateformes de livraison et de réservation, comptabilité, paiement | Uber Eats, Deliveroo, TheFork | Partenaires dominants de chaque marché |

## Famille 13 — Hygiène & exécution opérationnelle

Les grandes chaînes américaines pilotent leurs standards et leur sécurité alimentaire avec des outils dédiés ; beaucoup d’indépendants le font encore sur papier. Intégrer ces blocs à la carte, aux recettes et aux réceptions évite de ressaisir produits et allergènes.

### Bloc 13.1 — Sécurité alimentaire

**Rôle** : tenir le plan de maîtrise sanitaire sans papier et réussir chaque contrôle · **Faces** : Poste (tablette cuisine, téléphone), Admin · **Priorité** : V1 · **Friction** : Faible · **Impact** : conformité, pertes évitées · **Inspiré de** : Crunchtime Ops Execution, Octopus HACCP, FreshCheq · **Réutilisé par** : boulangeries, traiteurs, crèches, campings avec snack

- Relevés de température guidés : frigos, chambres froides, congélateurs, plats chauds
- Sondes connectées en Bluetooth et capteurs permanents avec alerte SMS la nuit
- Refroidissement rapide, remise en température, maintien au chaud suivis étape par étape
- Contrôle à réception relié au bloc Achats
- Suivi des huiles de friture
- Non-conformités, actions correctives et vérification
- Registres exportés en PDF pour une inspection
- Points de contrôle fournis par le pack pays

### Bloc 13.2 — Étiquetage & traçabilité

**Rôle** : savoir ce qu’il y a dans chaque bac et d’où il vient · **Faces** : Poste (imprimante d’étiquettes, téléphone) · **Priorité** : V1 · **Friction** : Moyenne · **Impact** : conformité, gaspillage · **Inspiré de** : Crunchtime Labels, LABELiO, MarginEdge · **Réutilisé par** : boulangeries, traiteurs, commerces de bouche

- Étiquettes de préparation imprimées depuis la recette : nom, date, date limite, allergènes
- Photo des étiquettes fournisseurs, classées par lot et par date
- Lien entre le lot fournisseur et les produits vendus, pour un rappel produit
- Alertes de péremption le matin
- Matrice des allergènes générée depuis les recettes, affichée en salle et en ligne

### Bloc 13.3 — Check-lists, audits & standards

**Rôle** : chaque tâche faite, au bon moment, avec une preuve · **Faces** : Poste, application salarié, Admin · **Priorité** : V1 · **Friction** : Faible · **Impact** : qualité constante, responsabilisation · **Inspiré de** : Crunchtime (anciennement Zenput), 7shifts, Restaurant365 · **Réutilisé par** : toutes les niches avec des équipes

- Check-lists d’ouverture, de fermeture, de nettoyage et de contrôle en ligne de service
- Tâches récurrentes et ponctuelles assignées par poste, par personne, par établissement
- Preuve par photo, signature, température ou commentaire
- Tâche non faite : alerte au manager, nouvelle tâche créée automatiquement
- Grilles d’audit pour le patron, le manager ou le franchiseur, avec note et photos
- Suivi des actions correctives jusqu’à leur clôture
- Diffusion d’une nouvelle consigne ou d’une opération commerciale à tous les sites, avec vérification

### Bloc 13.4 — Équipements & maintenance

**Rôle** : éviter la panne du four un samedi soir · **Faces** : Poste, Admin · **Priorité** : V2 · **Friction** : Faible · **Impact** : pannes évitées, coût des réparations · **Inspiré de** : outils de maintenance des chaînes · **Réutilisé par** : toutes les niches avec des équipements

- Registre des équipements : marque, date d’achat, garantie, contrat d’entretien
- Entretien préventif programmé (filtres, hottes, groupes froids)
- Déclaration de panne en photo depuis le poste, envoi au réparateur
- Historique des interventions et coût par équipement
- Liaison avec les capteurs de température pour détecter un frigo qui faiblit

## Famille 14 — Pilotage & IA

Le pilotage doit dire au patron quoi faire, pas seulement lui montrer des chiffres. La tendance de 2026 chez les leaders (Toast IQ, Nory, Restaurant365, MarginEdge) est l’agent IA qui prépare les décisions et exécute les tâches répétitives, sous validation humaine.

### Bloc 14.1 — Rapports & tableaux de bord

**Rôle** : répondre aux questions du patron en un coup d’œil · **Faces** : Admin, application patron · **Priorité** : MVP pour l’essentiel, V2 pour l’avancé · **Friction** : Faible · **Impact** : décisions plus rapides · **Inspiré de** : Toast, Owner, Square, Slice · **Réutilisé par** : toutes les niches

- Ventes par service, canal, produit, employé, heure, avec comparaison à la même période de l’an dernier
- Moteurs de profit : canaux, plats et clients qui rapportent le plus de marge
- Rapport de fin de journée envoyé automatiquement par e-mail ou notification
- Résumé hebdomadaire et mensuel en langage clair
- Rapports personnalisables, filtres, export
- Vue groupe et vue établissement

* Vue d’un mois en histogrammes, comparée au même mois de l’année précédente
* Zoom sur les points noirs : coûts, pertes, ruptures, heures creuses
* Statistiques des ventes par heure, jour et semaine

### Bloc 14.2 — Prévisions

**Rôle** : savoir combien de clients viendront, pour acheter, produire et planifier juste · **Faces** : Admin · **Priorité** : V2 · **Friction** : Faible (calcul automatique) · **Impact** : coût du travail, gaspillage, ruptures · **Inspiré de** : Lineup.ai, Nory, Restaurant365, 7shifts · **Réutilisé par** : toutes les niches avec une affluence variable

- Prévision des ventes et des couverts au quart d’heure, par canal
- Facteurs pris en compte : historique, météo, jours fériés, vacances scolaires, événements locaux, réservations
- Prévision par produit pour la mise en place et les commandes
- Mise à jour en continu au fil de la journée
- Précision des prévisions mesurée et affichée
- Alimente automatiquement le planning, les achats et la production

### Bloc 14.3 — Contrôle de caisse & anti-fraude

**Rôle** : repérer le vol et les erreurs sans surveiller chacun en permanence · **Faces** : Admin, application patron · **Priorité** : V2 · **Friction** : Faible · **Impact** : vol interne, coulage au bar · **Inspiré de** : Toast, SpotOn, Restaurant365 · **Réutilisé par** : toutes les niches avec une caisse

- Annulations, remises, offerts et ouvertures de tiroir inhabituels, par employé
- Alerte instantanée au patron sur une annulation importante ou une ouverture hors service
- Écarts de caisse par employé et par service
- Ventes de boissons comparées à la consommation réelle (bloc Contrôle de marge)
- Pointages suspects (pointage pour un collègue, dépassements répétés)

### Bloc 14.4 — Agents IA opérationnels

**Rôle** : une équipe d’assistants qui travaille pour le restaurant jour et nuit · **Faces** : Admin, application patron · **Priorité** : V2 · **Friction** : Faible · **Impact** : temps du patron, décisions appliquées · **Inspiré de** : Nory, Toast IQ, Restaurant365 AI, MarginEdge (assistant « Tom »), Thanx AI · **Réutilisé par** : toutes les niches

- Assistant de commande : prépare les bons de commande à valider
- Assistant de planning : propose le planning de la semaine selon la prévision
- Assistant de marge : signale les plats qui perdent de l’argent et propose une action
- Assistant de réputation : répond aux avis et signale les irritants
- Assistant de carte : met à jour la carte et les ruptures sur demande, en langage naturel
- Chaque action proposée est validée par un humain avant d’être exécutée, sauf réglage contraire
- Historique de ce que chaque assistant a fait et de l’effet obtenu

### Bloc 14.5 — Comparaison au marché

**Rôle** : savoir si on fait mieux ou moins bien que les restaurants comparables · **Faces** : Admin · **Priorité** : V2 · **Friction** : Faible · **Impact** : objectifs réalistes, détection des faiblesses · **Inspiré de** : Toast, Lightspeed, Thanx, Ovation · **Réutilisé par** : toutes les niches, une fois la base de clients suffisante

- Indicateurs comparés de façon anonyme à des établissements similaires (type, ville, taille)
- Ticket moyen, coût matière, coût du travail, taux de capture, note des avis
- Tendances du marché : plats en vogue, prix moyens par catégorie

## Briques invisibles à fort retour

Les comparatifs classent les logiciels par grandes fonctions. Ils ratent les liens entre deux blocs, alors que c’est souvent là que l’argent se perd ou se gagne. Ces fonctionnalités doivent être traitées comme prioritaires même si elles paraissent mineures.

| Fonctionnalité | Pourquoi elle est ratée | Ce qu’elle rapporte | Blocs |
| --- | --- | --- | --- |
| Bascule plateformes → commande directe | Elle se joue sur un flyer dans le sac | Chaque client basculé économise la commission sur toutes ses commandes suivantes | 7.1, 3.1 |
| Marge réelle par plateforme et prix par canal | Les rapports affichent le chiffre d’affaires, pas le net | Révèle les plats vendus à perte en livraison et corrige le prix | 7.1, 2.3 |
| Hausse fournisseur chiffrée par plat | Les outils de stock affichent la hausse, pas son effet sur la carte | Le prix est ajusté avant que la marge fonde | 10.3, 10.5 |
| Contrôle à réception et avoirs automatiques | Vu comme de l’administratif | Livraisons incomplètes et erreurs de prix récupérées | 10.2 |
| Écart théorique / réel des boissons | Exige recettes et inventaires, donc rarement activé | Le bar est le premier poste de coulage | 10.7, 14.3 |
| Capture du client en salle | La fidélité est pensée pour le web, la salle reste anonyme | Rend marketables les clients qui ne commandent jamais en ligne | 8.2, 5.3 |
| Reconnaissance par carte bancaire | Technique, peu visible | Identifie le client sans application ni carte de fidélité | 8.2 |
| Rattrapage du client mécontent | Les outils d’avis agissent après la publication | Le client est récupéré avant d’écrire un avis négatif | 9.4 |
| Agent vocal IA | Vu comme un gadget | Les appels manqués du rush deviennent des commandes et des réservations | 3.4 |
| Gestion du rythme de la cuisine | Invisible tant que la cuisine ne sature pas | Évite les retards qui font les mauvais avis du vendredi soir | 6.2 |
| Rappel et reconfirmation de réservation | Fonction banale, souvent désactivée | Moins de tables vides sans imposer d’empreinte bancaire | 4.1 |
| Planning calculé sur la prévision | Les outils RH ne lisent pas la caisse | Moins d’heures payées aux heures creuses | 11.1, 14.2 |
| Compte de résultat quotidien | Les restaurateurs attendent le bilan mensuel du comptable | Un problème de coût est corrigé en jours, pas en mois | 12.3 |
| Import de carte et recettes par IA | Détail d’installation | Supprime le premier frein à l’achat : la peur du paramétrage | 2.1, 10.5 |
| Facture électronique reçue et lue | Vue comme une contrainte légale | Les factures arrivent structurées : le coût matière se calcule sans saisie | 12.2, 10.3 |
| Suggestions identiques sur tous les canaux | Chaque canal a son propre outil | La borne, le site et la caisse vendent autant de suppléments | 2.4 |
| Entretien préventif des équipements | Hors du périmètre des logiciels de restauration | Une panne de chambre froide coûte le stock et le service | 13.4 |

## Cartographie du marché

Aucun acteur n’est excellent partout : chacun domine un bloc ou une famille. Le produit vise le meilleur de chacun, réuni dans une seule plateforme. Les forces listées viennent des pages publiques des éditeurs.

| Acteur | Origine | Spécialité | Ce qu’on lui prend | Blocs |
| --- | --- | --- | --- | --- |
| [Toast](https://support.toasttab.com/en/article/Toast-Suites-Overview) | États-Unis | Plateforme tout-en-un | Organisation en suites, page Produits, assistant IA, écran « commande prête » | 0.4, 0.6, 5.1, 6.4 |
| [Owner.com](https://www.owner.com/llms.txt) | États-Unis | Croissance des indépendants | Site IA, commande directe, inscription fidélité à la caisse, application patron | 1.1, 3.1, 8.2, 0.4 |
| [Square](https://square.com/us/en/point-of-sale/restaurants/full-service) | États-Unis | Caisse | Envoi par service, commande par siège, options en langage naturel, mode sombre | 4.3, 2.1, 5.1 |
| [SpotOn](https://www.spoton.com/llms.txt) | États-Unis | Caisse et équipe | Planning relié aux ventes, analyse du compte de résultat par IA | 11.1, 12.3 |
| [Olo](https://olo.com/enterprise) | États-Unis | Commande des chaînes | Paiement sans compte, suggestions personnalisées, réponse aux contestations | 3.1, 2.4, 5.2 |
| [Slice](https://www.slice.com/pos) | États-Unis | Pizzerias | Commande téléphonique centralisée, configurateur moitié-moitié, paiement à la porte | 3.4, 2.1, 7.2 |
| [SevenRooms](https://sevenrooms.com/platform/crm/) | États-Unis | Réservation et fichier clients | Profils automatiques, étiquettes par règles, placement automatique | 8.1, 4.1, 4.3 |
| [Resy et Tock](https://exploretock.com/join/reservations/) | États-Unis | Réservation | Expériences prépayées, acomptes par taille de groupe, suppléments | 4.1, 4.4 |
| [OpenTable](https://www.g2.com/compare/opentable-for-restaurants-vs-tock-vs-resyos) | États-Unis | Réseau de réservation | Audience de diners, distinction entre réservations du réseau et directes | 1.4 |
| [TheFork Manager](https://www.capterra.co.uk/software/1085063/TheFork-Manager) | Europe | Réservation | Audience européenne | 1.4 |
| [Zenchef](https://www.sumup.com/fr-ch/business-guide/site-reservation-restaurant/) | France | Réservation | Réservation, avis, paiement à table réunis | 4.1, 5.3 |
| [Popmenu](https://get.popmenu.com/pricing-and-packages) | États-Unis | Site et marketing | Carte avec avis par plat, calendrier marketing IA, standard IA | 1.1, 9.5, 3.4 |
| [BentoBox](https://www.clover.com/bentobox) | États-Unis | Site et commerce | Boutique en ligne, billetterie, traiteur depuis le site | 1.1, 4.4, 3.5 |
| [Thanx](https://thanx.com/) | États-Unis | Fidélité | Carte bancaire liée, récompenses hors remise, rattrapage des commandes | 8.2, 8.3, 9.4 |
| [Paytronix](https://www.thanx.com/blog/what-is-paytronix) | États-Unis | Fidélité et cartes cadeaux | Cartes cadeaux et porte-monnaie prépayé | 5.4, 8.3 |
| [Ovation](https://ovationup.com/platform/recovery/) | États-Unis | Retours clients | Questionnaire de deux questions, rattrapage en temps réel | 9.4 |
| [sunday](https://sundayapp.com/digital-bill/) | France | Paiement à table | Partage de note, pourboire, avis après paiement | 5.3 |
| [Bite](https://www.getbite.com/bite-lift) | États-Unis | Bornes | Suggestions par IA à la borne | 3.3, 2.4 |
| [Mashgin](https://www.mashgin.com/solution/overview) | États-Unis | Caisse par caméra | Reconnaissance des articles posés sur le plateau | 3.3 |
| [Innovorder](https://tool-advisor.fr/logiciel-de-caisse/comparatif/innovorder/) | France | Fast-food | Scan de plateau IA, frigo connecté, monnayeur | 3.3, 5.1 |
| [Lightspeed](https://www.lightspeedhq.com/fr/caisse/restaurant/fonctionnalites/) | Canada | Caisse | Certification fiscale, titres-restaurant, comparaison au marché | 5.1, 12.5, 14.5 |
| [Loman](https://loman.ai/blog/loman-vs-slang-ai-restaurant-phone-ordering) | États-Unis | Agent vocal | Commande complète par téléphone avec paiement | 3.4 |
| [Slang AI](https://www.cloudtalk.io/blog/slang-ai-review/) | États-Unis | Agent vocal | Réservations et demandes VIP par téléphone | 3.4 |
| [Presto, SoundHound](https://maple.inc/blog/best-voice-ai-ordering-platforms.md) | États-Unis | IA vocale du drive | Prise de commande vocale au drive | 3.7 |
| [Deliverect](https://www.deliverect.com/) | Belgique | Plateformes | Carte multi-canal, test de cartes, choix du coursier | 7.1, 7.2, 2.3 |
| [Otter](https://helpdesk.tryotter.com/hc/en-us/articles/22723454504467) | États-Unis | Plateformes | Acceptation automatique, surveillance des vitrines, marques virtuelles | 7.1, 7.3 |
| [Restaurant365](https://www.restaurant365.com/ai-info/) | États-Unis | Back-office | Commande, production et planning suggérés, comptabilité intégrée | 10.2, 6.3, 12.1 |
| [MarginEdge](https://www.marginedge.com/how-it-works) | États-Unis | Factures et coûts | Factures codées par IA et humains, compte de résultat quotidien, paiement fournisseurs | 10.3, 12.3 |
| [MarketMan](https://www.getapp.com/retail-consumer-services-software/a/marketman/) | États-Unis | Stocks | Écart théorique / réel, alertes de prix, recettes par IA | 10.5, 10.7 |
| [Apicbase](https://www.getapp.com/all-software/a/apicbase-food-management) | Belgique | Recettes | Allergènes et valeurs nutritionnelles | 10.5, 13.2 |
| [Nory](https://nory.ai/product) | Irlande | Back-office IA | Assistants IA pour prévision, planning, commande et paie | 14.4, 14.2 |
| [Lineup.ai](https://partners.olo.com/partners/lineup-ai/) | États-Unis | Prévision | Prévisions mises à jour avec la météo et les événements | 14.2 |
| [Crunchtime](https://www.crunchtime.com/ai-info) | États-Unis | Exécution opérationnelle | Check-lists, audits, sondes Bluetooth, étiquettes | 13.1, 13.2, 13.3 |
| [7shifts](https://www.7shifts.com/ai-info/) | Canada | Équipe | Parcours salarié complet, pourboires, formation courte | 11.1 à 11.6 |
| [Homebase](https://joinhomebase.com/llms.txt) | États-Unis | Équipe | Pointage avec photo, messagerie d’équipe, recrutement | 11.2, 11.4, 11.6 |
| [Skello](https://www.skello.io/industries/hcr) | France | Équipe | Conventions collectives intégrées | 11.1, 12.5 |
| [Octopus HACCP](https://apps.apple.com/app/id1469398836) | France | Hygiène | Relevés, traçabilité photo, capteurs | 13.1, 13.2 |

## Recettes par type d’établissement et ordre de construction

Chaque type d’établissement est une recette : les mêmes blocs, activés différemment, avec des réglages et un vocabulaire propres. Le châssis (famille 0), les avis (9.3), le fichier clients (8.1) et le pack pays sont actifs partout.

### Recettes

| Type | Blocs cœur | Blocs complémentaires | Réglages et vocabulaire propres |
| --- | --- | --- | --- |
| Restaurant indépendant | 1.1, 2.1, 3.1, 6.1, 8.3 | 3.2, 3.4, 4.1, 5.3, 9.2 | Convive, carte, couvert |
| Fast-food | 3.3, 5.1, 6.1, 6.4 | 2.4, 3.1, 7.1, 3.7 | Menus composés, saisie rapide, numéro de commande |
| Pizzeria | 3.1, 3.4, 2.1, 7.2 | 7.1, 8.3, 6.2 | Configurateur moitié-moitié, identification de l’appelant, livreurs maison |
| Restaurant à table | 5.1, 4.3, 5.3, 6.1 | 4.1, 4.2, 10.5 | Envoi par service, commande par siège, partage de note |
| Gastronomique | 4.1, 4.3, 8.1, 4.4 | 5.3, 9.4, 10.5 | Empreinte bancaire, notes client détaillées, menu dégustation |
| Bar, pub, club | 4.5, 5.1, 3.2 | 10.7, 14.3, 4.4 | Notes ouvertes, guest-list, mode sombre |
| Café | 5.1, 3.2, 8.3 | 8.4, 3.1 | Carte à tampons, abonnement café |
| Boulangerie-pâtisserie | 5.1, 3.5, 6.3 | 10.6, 2.1 (produits au poids) | Commandes de fêtes, fournées, invendus |
| Traiteur | 3.5, 12.2, 6.3 | 10.5, 7.2 | Devis, acomptes, délais par produit |
| Dark kitchen | 7.1, 7.3, 6.1 | 7.2, 10.7 | Marques, plateformes, rentabilité par marque |
| Microbrasserie | 10.4, 13.2, 8.4 | 3.1, 12.2 | Brassins, lots, fûts consignés, vente aux professionnels |

### Ordre de construction

L’ordre suit l’offre de premier appel du catalogue (site et commande directe sans commission), puis étend le produit vers la salle, la caisse et l’exploitation.

1. **MVP — croissance directe** : châssis complet (0.1 à 0.7), site (1.1), présence locale (1.2), carte et disponibilité (2.1, 2.2), commande en ligne (3.1), paiement en ligne (5.2), tickets cuisine (6.1 en version imprimée), fichier clients et capture en ligne (8.1, 8.2), avis (9.3), rapports essentiels (14.1), pack France (12.5).
2. **V1 — restaurant complet** : suggestions (2.4), prix et promotions (2.3), QR code à table (3.2), téléphone et IA vocale (3.4), traiteur (3.5), réservations, liste d’attente et plan de salle (4.1 à 4.3), caisse certifiée (5.1), paiement à table (5.3), cartes cadeaux (5.4), écran cuisine et rythme (6.1, 6.2), centre des plateformes et livraison (7.1, 7.2), fidélité (8.3), campagnes, parcours et rattrapage (9.1, 9.2, 9.4), factures, recettes, pertes et liste de courses (10.1, 10.3, 10.5, 10.6, 10.8), affichage de la carte (2.5), planning, pointage, paie et communication (11.1 à 11.3, 11.6), comptabilité et facturation (12.1, 12.2), hygiène et check-lists (13.1 à 13.3).
3. **V2 — performance et IA** : publicité (1.3), annuaires (1.4), application à la marque (3.6), expériences (4.4), production (6.3), achats, inventaire et contrôle de marge (10.2, 10.4, 10.7), recrutement et formation (11.4, 11.5), compte de résultat quotidien et multi-sites (12.3, 12.4), maintenance (13.4), prévisions, anti-fraude, agents IA et comparaison au marché (14.2 à 14.5), agent marketing (9.5).
4. **Packs niche** : borne et caisse par caméra (3.3), drive (3.7), nuit et VIP (4.5), marques virtuelles (7.3), abonnements et clubs (8.4), écrans clients (6.4).

## Limites de l’analyse et sources

L’analyse repose sur les pages publiques des éditeurs, leurs centres d’aide et des sites d’avis, consultés en décembre 2026. Aucun logiciel n’a été testé en conditions réelles.

**Ce qui n’a pas pu être vérifié**

- L’ergonomie réelle des interfaces : la comparer demande des démonstrations ou des comptes d’essai, à commencer par Toast, Owner, SevenRooms et MarginEdge.
- La profondeur réelle de chaque fonctionnalité : une fonction annoncée peut être limitée en pratique.
- Les gains chiffrés annoncés par les éditeurs (hausse du ticket moyen, baisse du coût matière) : ce sont des chiffres commerciaux, non audités.
- Les prix de la plupart des éditeurs, souvent sur devis.
- Grubbrr, me&u, Harri, Tablelist, Caterease et L’Addition sont cités comme références sans avoir été étudiés en détail.
- La reconnaissance d’un client par sa carte bancaire doit être validée juridiquement dans chaque pays, notamment au regard du RGPD en Europe.
- Les règles des packs pays hors de France restent à vérifier avant chaque lancement.

**Sources**

- [Toast — Suites et produits](https://support.toasttab.com/en/article/Toast-Suites-Overview)
- [Toast — Page Produits](https://support.toasttab.com/en/article/Viewing-your-Toast-Products)
- [Toast Tables](https://pos.toasttab.com/products/toast-tables)
- [Toast — Nouveautés printemps 2026](https://pos.toasttab.com/innovation-hub/spring-2026)
- [Owner.com — Liste des produits](https://www.owner.com/llms.txt)
- [Owner.com — Application patron](https://www.owner.com/mobile)
- [Square for Restaurants](https://square.com/us/en/point-of-sale/restaurants/full-service)
- [SpotOn](https://www.spoton.com/llms.txt)
- [Olo — Offre entreprises](https://olo.com/enterprise)
- [Slice Register](https://www.slice.com/pos)
- [SevenRooms — Fichier clients](https://sevenrooms.com/platform/crm/)
- [Tock — Réservations](https://exploretock.com/join/reservations/)
- [Resy et Tock](https://restaurantbusinessonline.com/technology/reservation-services-resy-tock-are-merging)
- [Popmenu — Offres](https://get.popmenu.com/pricing-and-packages)
- [BentoBox](https://www.clover.com/bentobox)
- [Thanx](https://thanx.com/)
- [Ovation — Rattrapage des clients](https://ovationup.com/platform/recovery/)
- [sunday — Note digitale](https://sundayapp.com/digital-bill/)
- [Bite Lift](https://www.getbite.com/bite-lift)
- [Mashgin](https://www.mashgin.com/solution/overview)
- [Loman et Slang AI](https://loman.ai/blog/loman-vs-slang-ai-restaurant-phone-ordering)
- [Comparatif des IA vocales de commande](https://maple.inc/blog/best-voice-ai-ordering-platforms.md)
- [Deliverect](https://www.deliverect.com/)
- [Otter](https://helpdesk.tryotter.com/hc/en-us/articles/22723454504467)
- [Restaurant365](https://www.restaurant365.com/ai-info/)
- [MarginEdge](https://www.marginedge.com/how-it-works)
- [MarketMan](https://www.getapp.com/retail-consumer-services-software/a/marketman/)
- [Apicbase](https://www.getapp.com/all-software/a/apicbase-food-management)
- [Nory](https://nory.ai/product)
- [Lineup.ai](https://partners.olo.com/partners/lineup-ai/)
- [Crunchtime](https://www.crunchtime.com/ai-info)
- [7shifts](https://www.7shifts.com/ai-info/)
- [Homebase](https://joinhomebase.com/llms.txt)
- [Lightspeed Restaurant](https://www.lightspeedhq.com/fr/caisse/restaurant/fonctionnalites/)
- [Innovorder](https://tool-advisor.fr/logiciel-de-caisse/comparatif/innovorder/)
- [Zenchef](https://www.sumup.com/fr-ch/business-guide/site-reservation-restaurant/)
- [Skello](https://www.skello.io/industries/hcr)
- [Octopus HACCP](https://apps.apple.com/app/id1469398836)
- [Facturation électronique — economie.gouv.fr](https://economie.gouv.fr/actualites/facturation-electronique-entre-entreprises-coup-denvoi-de-la-reforme)
- Catalogue « 113 niches de logiciels métiers B2B », fiches Restauration 1 à 10
