# Qu'est-ce que Huma-sudo ?
C'est un programme de jeu de sudoku qui tente de simuler fidèlement la résolution humaine, plutôt que de résoudre de manière performante. Il reproduit des capacités humaine d'observation, de mémoire, de réflexion et d'apprentissage. L'avancement de la résolution repose sur le temps réel donc les capacités de l'ordinateur ne comptent absolument pas.

C'est un logiciel écrit en Python qui a été didactique pour son concepteur, pour qui c'était l'occasion d'apprendre ce langage. Le code est donc encore simpliste, la réalisation certainement hasardeuse et perfectible, mais peu importe.

# Pourquoi ce projet ?
Parce que c'est amusant ! Je trouve plus drôle de voir un programme hésiter jusqu'à échouer, que d'attendre qu'une résolution algorithmique infaillible certaine gagne 1 milliseconde grâce à une optimisation d'une boucle de code.
De plus, il n'est pas facile de programmer l'imperfection. Comment reproduire le joueur qui n'avance pas parce qu'il ne perçoit pas un coup évident nécessaire pour débloquer la suite ? Comment reproduire ce qu'il se passe dans notre tête lorsqu'on réfléchit en même temps qu'on regarde intensivement la grille pour y chercher des informations utiles ? Que sont ces informations utiles et comment les modéliser ? Huma-sudo tente de faire tout cela comme l'humain, donc imparfaitement.



Dans cette simulation il n'y a pas d'algorithmes de résolution performants, mais plutôt une reproduction de quelques techniques utilisées par des joueurs débutants à confirmés. Le joueur simulé doit observer la grille pour en connaître des contenus partiels (ex: "y a-t-il déjà un 5 dans cette colonne ?"), il doit retenir l'information dans une mémoire qui oublie progressivement, et il doit décider que faire : continuer de chercher dans la grille, appliquer une technique, changer pour une autre,etc. Toutes les capacités, à savoir observation, mémoire, réflexion et apprentissage, sont limitées. Le programme peut donc échouer à résoudre une grille s'il simule un joueur pour lequel cette grille est trop difficile. Enfin la vitesse de traitement est basée sur le temps réel donc la capacité de calcul de l'ordinateur ne compte pas. Huma-sudo est une simulation réaliste à l'opposé d'un logiciel de résolution performant.



Dans Huma-sudo les algorithmes de résolution n'ont pas connaissance de la totalité de la grille et ne peuvent donc pas appliquer de techniques de type "force brute" consistant à calculer des milliards de coups d'avance. Ici tout est limité : pour réfléchir sur la grille, il faut la regarder et y chercher visuellement des informations (donc décider ce que l'on cherche). La mémoire n'est pas permanente, il faut sans arrêt revoir des détails que l'on a regardé quelques minutes auparavant mais que l'on a oubliés depuis. On maîtrise différentes techniques, mais encore faut-il savoir les utiliser à bon escient, parfois on tourne en rond sans avancer.
Huma-sudo simule le niveau du joueur, donc il est possible que la résolution échoue si la grille est trop compliquée pour les paramètres de niveau (techniques connues, mémoire, capacité de réflexion et de combinaison des techniques, etc.)
