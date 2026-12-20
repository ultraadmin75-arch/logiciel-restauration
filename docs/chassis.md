# Le châssis — règles communes à tous les logiciels

Chaque logiciel de la gamme (restaurant, salle de sport, garage…) a son nom et sa marque, mais tous tournent sur le même châssis. Un utilisateur qui connaît un module sait utiliser tous les autres : on change l'embout, pas la perceuse.

## 1. La navigation du châssis

Quatre entrées, toujours les mêmes :

| Entrée | Rôle |
|---|---|
| **Accueil** | Ce qu'il faut faire maintenant (alertes qui recoupent tous les modules), les indicateurs choisis par le patron, les post-it |
| **Modules** | Les modules actifs, et ceux à découvrir avec leur notice |
| **Fiches** | La base de données unique : une fiche modifiée ici est à jour dans tous les modules |
| **Compte** | Abonnement, parrainage, pays et conformité, réglages par défaut |

## 2. Le gabarit d'un module

Chaque module s'ouvre sur les mêmes quatre onglets :

1. **Tableau de bord** : le regard d'analyse. Le patron choisit ce qui remonte sur l'Accueil et qui peut le voir (patron seul, patron et managers, toute l'équipe).
2. **Interfaces** : les outils de terrain, de 3 à 5 par module, présentés comme de gros boutons. C'est l'onglet utilisé tous les jours.
3. **Réglages** : fiche descriptive, utilisateurs qui ont accès au module, appareils sur lesquels tourne chaque outil, notice partageable, réglages internes avec « revenir au défaut ».
4. **Base de données** : la bibliothèque des fiches du module (création, familles et sous-familles, import, paramétrage des champs utiles, vue d'ensemble, récupération des infos). Elle se travaille surtout au démarrage, puis de temps en temps.

Un module regroupe un univers de tâches cohérent (par exemple, les achats). On ne découpe pas à l'excès : en dessous de 3 outils de terrain, le module est trop petit.

## 3. Les fiches

- Une seule base pour tous les modules. La fiche ingrédient sert à la carte, aux achats, à la cuisine, à l'hygiène, à la livraison.
- Chaque fiche affiche **où elle est utilisée** (les plats et les menus qui contiennent cet ingrédient) et **quels modules peuvent l'exploiter**, y compris ceux que le client n'a pas encore pris.
- Le client peut créer ses propres types de fiches (par exemple « dépenses exceptionnelles »), avec ses familles et ses champs.
- Prix d'achat enregistré hors taxe, avec son taux de TVA.

## 4. Les accès

- **L'accès dépend d'abord de l'outil.** Un appareil n'affiche que les modules et les outils qui lui sont attribués. Sur la caisse, il n'y a que la caisse.
- **Sur un appareil :** on choisit le module (s'il y en a plusieurs), puis on touche son nom, puis on tape son code. Seules les personnes autorisées sur ce module et sur cet appareil apparaissent : les autres n'ont même pas leur nom proposé.
- **Nominatif ou code commun, au choix du patron.** Boubou a son propre code. Le patron peut aussi créer « Serveur » avec un code partagé. Le nominatif permet de savoir qui a fait quoi ; le code commun est plus simple mais ne permet pas d'attribuer un écart.
- **Un code par personne, le même partout.** Le patron règle pour chacun ses modules et ses appareils (par exemple : Boubou sur toutes les caisses, Léa seulement sur la caisse n°1).
- **Remplacer quelqu'un** : on modifie son nom et son code. L'historique reste attaché à l'ancien nom.
- **Patron et managers sur un poste** : ils retrouvent les 4 onglets du module et peuvent régler la caisse depuis la caisse. Un employé ne voit que ses outils.
- **Validation par un responsable** : une remise, une annulation ou un offert demandé par quelqu'un qui n'a pas ce droit déclenche la saisie du code d'un responsable, sans déconnecter l'employé. Le journal garde les deux noms.
- **Journal des connexions** : qui, quel appareil, quelle heure. Il servira plus tard au pointage et au rendement.
- **Verrouillage automatique** d'un poste après un temps d'inactivité réglable.

## 5. La caisse

- **Ouverture** : la personne qui prend la caisse compte le fond, qui est enregistré à son nom.
- **Clôture** : on compte les espèces ; l'écart (espèces comptées − fond − espèces encaissées) est attribué à la personne qui tenait la caisse.
- Avec un code commun, l'écart ne peut pas être attribué à une personne : le logiciel le signale.

## 6. La chaîne de données (saisir partout, analyser au même endroit)

1. **Entrée** : facture lue, courses validées ou livraison contrôlée ; le stock augmente et le prix d'achat se met à jour.
2. **Coût** : le prix d'achat recalcule le coût de chaque plat et menu.
3. **Vente** : chaque encaissement retire du stock les ingrédients de la recette.
4. **Perte** : chaque perte retire du stock avec un motif (péremption, casse, erreur, offert…).
5. **Contrôle** : l'inventaire compare le réel au théorique ; ce qui manque sans motif est signalé.
6. **Décision** : écart théorique contre réel, chiffre d'affaires théorique contre réel, hit-parade et nanar-parade, alertes.
7. **Réassort** : listes de courses et commandes calculées sur la couverture voulue, puis retour à l'étape 1.

Chaque saisie se fait là où le geste a lieu (le cuisinier met un produit à zéro depuis l'écran cuisine). Les calculs de recoupement sont réunis dans les tableaux de bord et sur l'Accueil.

**L'analyse s'adapte à la taille.** Un grand établissement fait des inventaires complets ; un petit compte ses produits clés et obtient quand même une alerte fiable. Le logiciel indique le niveau de précision de chaque chiffre.

## 7. Réglages par défaut

Tout a un défaut prévu pour la niche. Le patron le change pour l'établissement ou pour un appareil, et peut toujours revenir au défaut.

## 8. Packs pays

Ce qui dépend du pays (TVA, caisse certifiée, titres-restaurant, facture électronique, droit du travail, pourboires, mentions obligatoires) est isolé dans un pack pays. Le produit vise l'international ; la France est le premier pack.
