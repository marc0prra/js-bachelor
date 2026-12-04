Jeu de comparaison d'habitants entre deux villes
Le jeu consiste à afficher deux villes avec une image et a choisir la ville qui a le plus d'habitants, si on trouve la bonne réponse une nouvelle ville vient se comparer a celle qui a gagner avant et ainsi de suite.

Règles de gestion : 
  1 : Récupération des informations liés aux communes via l'api de https://geo.api.gouv.fr/
  2 : Le jeu comporte 10 tours maximum et ne compare que les habitants des villes 
  3 : Une ville qui est déjà passée dans le jeu ne peut pas être choisie une deuxième fois
  4 : Il y a deux boutons, un pour lancer le jeu nommé "Lancer" qui s'enlève une fois le jeu lancé et qui démarre le jeu, et un nommé "Réinitialiser" qui s'affiche seulement si la partie est en         cours et qui réinitialise la partie 
  5 : L'affichage se présente avec les deux noms de ville avec leurs département avec l'image en dessous, les deux blocs d'informations seront alignés a l'horizontal sur grand écran et l'un sur         l'autre sur téléphone avec un espacement ergonomique
  6 : En cas de défaite, l'application réinitialise automatiquement la partie et affiche un message "Vous avez perdu" et l'utilisateur doit relancer manuellement le jeu 
  7 : En cas de victoire (sur un tour) l'application continue le jeu et affiche un message "Bonne réponse"
  8 : l'en tête affichera "Trouver la ville la plus grande"
  9 : si l'api ne répond pas, un message clair sera affiché à la place des villes et le jeu sera réinitialisé
  10 : Charte graphique : noir et blanc  , police Inter, photos arrondis légèrement.
  11 : Si il n'y a pas d'image, on affichera le nom de la ville en texte alternatif 
  12. plusieurs modes de jeu :
    ville la plus grande en termes de nombre d’habitants
    ville la plus grande en terme de superficie
    ville la plus au nord des deux
    ville la plus à l’ouest des deux
    trouver le département / la région
  13. Niveau de difficulté (sur la sélection des villes)
  14. Permettre de filtrer uniquement sur un département
  
  
