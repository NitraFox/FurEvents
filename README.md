# FurEvents

FurEvents prépare un événement et tient la porte le jour J, sur un PC Windows et sans Internet. Les places se vendent dans [FurCash](https://github.com/NitraFox/FurCash), la caisse de la suite, installée sur le même PC.

![Porte : un billet vient d'être validé](captures/porte.png)

*À la porte : scanner un billet ou chercher un nom, et suivre qui est entré.*

## Ce que fait le programme

- Une fiche par événement : dates, lieu, jauge, description et statut. Un événement se duplique avec son programme et sa liste de préparation.
- Les invités et exposants sans billet, ajoutés un par un ou importés d'un fichier CSV. Ils ne comptent pas dans la jauge.
- Un programme avec ses créneaux, et une liste de tâches à faire avant l'événement.
- La porte : lecteur de codes ou saisie, recherche par nom, entrées et sorties, compteur des présents. Un billet ne passe pas deux fois pour une entrée. Un code PIN peut empêcher un bénévole de quitter cet écran.
- Un bilan : arrivées et sorties par heure, absents, export CSV. Une entrée saisie par erreur s'annule avec un motif, et la ligne reste.
- L'impression du programme et des badges sur une imprimante de tickets Epson TM-T20II.
- Des sauvegardes, que l'on peut restaurer.

Il ne fait ni vente en ligne, ni envoi d'e-mails, ni plan de salle.

![Fiche d'un événement](captures/fiche.png)

*La fiche : fixer les dates, le lieu, la jauge et la description.*

![Billets d'un événement](captures/billets.png)

*Les billets : voir les prix et les ventes de FurCash, ou ouvrir la caisse pour les gérer.*

![Invités et exposants](captures/invites.png)

*Les participants sans billet : ajouter ou importer les invités et exposants, imprimer leurs badges.*

![Programme d'un événement](captures/programme.png)

*Le programme : placer les créneaux dans la journée et l'imprimer.*

## Avec FurCash

Les billets et leurs prix se créent dans FurCash. Depuis FurEvents, « Vendre une place » et « Gérer dans FurCash » ouvrent la caisse sur le bon événement. La caisse doit être ouverte pour encaisser.

Sans FurCash, les fiches, le programme et les invités restent utilisables, mais aucun billet n'est vendu.

## Installation

Il faut Windows 10 ou 11 en 64 bits. L'affichage utilise Microsoft Edge WebView2, présent d'origine sur Windows 11.

- Depuis la page **Releases** de ce dépôt : téléchargez l'installeur et lancez-le.
- Ou depuis [Fur Suite](https://github.com/NitraFox/FurSuite), qui installe et met à jour les programmes Fur.

Vos données sont dans `%APPDATA%\FurEvents`. Ce qui est partagé avec FurCash est dans `%APPDATA%\FurSuite`.

Les captures montrent des données inventées.
