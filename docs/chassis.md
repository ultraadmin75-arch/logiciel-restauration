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

1. **Tableau de bord** : le regard d'analyse, et les consignes reçues du patron. Le patron choisit ce qui remonte sur l'Accueil et qui peut le voir (patron seul, patron et managers, toute l'équipe).
2. **Interfaces** : les outils de terrain, de 3 à 5 par module, présentés comme de gros boutons. C'est l'onglet utilisé tous les jours. En bout de ligne, « + Ajouter une interface » copie et renomme une interface existante (utile aux grosses structures : plusieurs caisses, plusieurs écrans).
3. **Base de données** : la bibliothèque des fiches du module. De haut en bas : la ligne des familles (avec « + ajouter » au bout), puis la ligne Rechercher, Créer une fiche, Paramétrage, Importer, puis la liste. Elle se travaille surtout au démarrage, puis de temps en temps.
4. **Réglages**, au bout à droite : fiche descriptive, utilisateurs, appareils de chaque outil, envois automatiques d'alertes, notice partageable, réglages internes avec « revenir au défaut ».

Sur téléphone, dans un module, ces quatre onglets remplacent la barre du bas (la flèche de retour reste en haut). Une étoile permet de choisir l'onglet sur lequel un module s'ouvre ; la même étoile existe sur les onglets des fiches et sur ceux de l'Accueil.

Un module = un monde complet : tout ce qui sert le même métier, la même personne ou le même lieu (par exemple, la salle et l'encaissement). On ne multiplie pas les modules : deux modules du même monde n'en font qu'un. En dessous de 3 outils de terrain, le module est trop petit ; au-delà de 5, deux outils proches fusionnent (par exemple, écran d'affichage et affiche papier).

Pour le restaurant, 7 mondes : Salle & encaissement, Cuisine & hygiène, Menu & commandes clients, Achats & stocks, Équipe & accès, Clients & fidélité, Finance. La carte visuelle est dans `carte.html`.

## 3. Les fiches

- Une seule base pour tous les modules. La fiche ingrédient sert à la carte, aux achats, à la cuisine, à l'hygiène, à la livraison.
- Chaque fiche affiche **où elle est utilisée** (les plats et les menus qui contiennent cet ingrédient) et **quels modules peuvent l'exploiter**, y compris ceux que le client n'a pas encore pris.
- **Toute fiche est découpée en onglets** (ingrédients, fournitures, plats, menus, fournisseurs et types créés par le client) : Infos de base (nom, famille, unité : ce qui est commun), Toutes les infos, puis un onglet par module qui utilise la fiche (Carte & menus, Achats & stocks, Écran cuisine…, y compris les modules à découvrir). Chaque onglet ne montre que ce qui sert au module ; un doublon entre deux modules n'est pas un problème. On pense module par module, comme des Lego, au lieu d'inventer une fiche géante.
- **Accès limité** : un employé sans grade ne voit que les Infos de base et l'onglet de son module, et peut y faire ses modifications.
- **Ajouter une caractéristique**, en bas de chaque onglet : nom, type (texte, nombre, oui/non) et onglets où elle apparaît, éventuellement plusieurs modules. Exemple : le degré d'alcool, que le client ajoute lui-même s'il vend de l'alcool, sans qu'on l'impose par défaut. Une caractéristique peut avoir un effet : celle-ci, cochée « impacte la TVA », fait proposer 20 % pour tout plat qui contient l'ingrédient (pack France). L'IA propose les caractéristiques utiles selon la famille.
- Le client peut créer ses propres types de fiches (par exemple « dépenses exceptionnelles ») et ses familles (« + ajouter » au bout de chaque ligne).
- Prix d'achat enregistré hors taxe, avec son taux de TVA.
- **Colis et unité** (remplacent le contenant) : le colis est ce qu'on achète (24 pièces, 1 kg, 1 bouteille) avec son prix ; l'unité est le poids ou le volume d'une pièce (33 cl, 75 cl, une tomate de 150 g). Les achats entrent en colis, le stock sort en unités.
- **Portion** d'un ingrédient (elle se découpe sur l'unité) : comment il est pris concrètement (cuillère, verre, moitié, quart, fraction ou quantité libre). Les recettes se saisissent en nombre de portions ; l'appli calcule le poids et le coût.
- **Seuil d'alerte** : saisi en unités (12 canettes). Il déclenche l'alerte et alimente la liste urgente.
- **Mise à zéro d'un stock** : l'appli demande le motif, ou plusieurs avec leur part en % ou en quantité (perte, casse, réévaluer, je ne sais pas, et des motifs créés par l'utilisateur). « Réévaluer » recoupe les ventes et corrige la taille des portions et le coût réel des plats.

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

## 5. Les alertes et la délégation

Sur l'Accueil, le bloc « À faire » a cinq onglets : **À faire maintenant, Déléguées, En cours, Plus tard, Fait**. Pour chaque alerte, le patron peut :

1. **Déléguer à une personne**, choisie parmi les utilisateurs du module concerné ;
2. **Envoyer au tableau de bord du module** ;
3. **Gérer lui-même**.

Dans les deux premiers cas, il peut ajouter une **note (consigne)**. L'employé voit l'alerte en arrivant sur son poste, et répond **En cours, Plus tard, Besoin d'aide (avec un commentaire) ou Fait** ; sa réponse s'affiche chez le patron. Un « Besoin d'aide » remonte dans « À faire maintenant ». « Plus tard » demande un délai : une fois dépassé, l'alerte revient dans « À faire maintenant ». En cochant « envoyer automatiquement », toutes les prochaines alertes du même type partent directement au même destinataire (réglable dans les Réglages du module).

## 6. La caisse

- **Ouverture** : la personne qui prend la caisse compte le fond, qui est enregistré à son nom.
- **Clôture** : on compte les espèces ; l'écart (espèces comptées − fond − espèces encaissées) est attribué à la personne qui tenait la caisse.
- Avec un code commun, l'écart ne peut pas être attribué à une personne : le logiciel le signale.

## 7. La chaîne de données (saisir partout, analyser au même endroit)

1. **Entrée** : facture lue, courses validées ou livraison contrôlée ; le stock augmente et le prix d'achat se met à jour.
2. **Coût** : le prix d'achat recalcule le coût de chaque plat et menu.
3. **Vente** : chaque encaissement retire du stock les ingrédients de la recette.
4. **Perte** : chaque perte retire du stock avec un motif (péremption, casse, erreur, offert…).
5. **Contrôle** : l'inventaire compare le réel au théorique ; ce qui manque sans motif est signalé.
6. **Décision** : écart théorique contre réel, chiffre d'affaires théorique contre réel, hit-parade et nanar-parade, alertes.
7. **Réassort** : listes de courses et commandes calculées sur la couverture voulue, puis retour à l'étape 1.

Chaque saisie se fait là où le geste a lieu (le cuisinier met un produit à zéro depuis l'écran cuisine). Les calculs de recoupement sont réunis dans les tableaux de bord et sur l'Accueil.

**L'analyse s'adapte à la taille.** Un grand établissement fait des inventaires complets ; un petit compte ses produits clés et obtient quand même une alerte fiable. Le logiciel indique le niveau de précision de chaque chiffre.

## 8. Réglages par défaut

Tout a un défaut prévu pour la niche. Le patron le change pour l'établissement ou pour un appareil, et peut toujours revenir au défaut.

## 9. Packs pays

Ce qui dépend du pays (TVA, caisse certifiée, titres-restaurant, facture électronique, droit du travail, pourboires, mentions obligatoires) est isolé dans un pack pays. Le produit vise l'international ; la France est le premier pack.
