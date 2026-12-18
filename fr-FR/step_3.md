## Ajouter le premier équipement

Ajoute des équipements que le joueur peut débloquer pour que chaque clic ait plus de valeur.

> [!TASK]
>
> Crée une variable appelée `pizzas par clic`{:class="block3variables"}. Voici l'impact d'un seul clic sur le score du projet de démonstration.
>
> Si ta variable de score n'est pas `pizzas`{:class="block3variables"}, donne à cette variable un nom correspondant, comme `pièces par clic`{:class="block3variables"} ou `buts par clic`{:class="block3variables"}.

> [!TIP]
>
> L'ensemble des informations évolutives qu'un jeu mémorise, comme les scores, les prix et les améliorations, est appelé **état du jeu**.

> [!TASK]
>
> Clique sur la **scène** et mettre `pizzas par clic`{:class="block3variables"} à `1`{:class="block3variables"} sur le drapeau vert, afin qu'un clic ajoute toujours au moins un.
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set [pizzas v] to (0)
> +set [pizzas par clic v] to (1)
> broadcast (démarrage v)
> ```

> [!TASK]
>
> Sur ton sprite de clic principal, fais en sorte que chaque clic utilise la variable au lieu d'une valeur fixe `1`{:class="block3variables"}.
>
> <p align="center"><img src="images/pizza.png" alt="Pizza sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> start sound (Tennis Hit v)
> +change [pizzas v] by (pizzas par clic)
> change size by (10)
> wait (0.05) seconds
> change size by (-10)
> ```

Rien ne change encore, parce que `pizzas par clic`{:class="block3variables"} est toujours 1. L'équipement va l'améliorer.

> [!TASK]
>
> Ajoute ton premier équipement en tant que nouveau sprite. Choisis quelque chose qui semble améliorer chaque clic, comme un outil, une machine, un power-up ou un badge. Le projet de démonstration utilise un coupeur.
>
> Utilise ton propre équipement, ou enregistre [le sprite coupeur] (images/cutter-sprite.png) et importe-le avec **Télécharger**.
>
> ![Le coupeur du projet démo.](images/cutter.png)

> [!TASK]
>
> Sélectionne le sprite de l'équipement et utilise la case **Taille** située sous la scène pour l'ajuster. Le coupeur du projet de démo est de `30`% de sa taille initiale.
>
> Fais-le glisser vers le bas de la scène, en laissant de la place pour deux autres sprites d'équipement à côté.

> [!TASK]
>
> Dans l'onglet **Costumes**, clique avec le bouton droit sur le costume de l'équipement et choisis **dupliquer**. Garde d'abord le costume simple et le costume copié.
>
> ![Clic-droit sur un costume pour le dupliquer dans l'onglet Costumes.](images/duplicate-costume.png)

> [!TASK]
>
> Change le deuxième costume pour qu'il montre clairement que l'équipement a été acheté. Le projet de démonstration affiche une coche verte.
>
> <p align="center"><img src="images/cutter2.png" alt="The cutter costume with a green tick added." width="180"></p>

> [!TASK]
>
> Ajoute le son `Alert`{:class="block3sound"} à ton sprite d'équipement.

> [!TASK]
>
> Configure l'équipement quand il reçoit `démarrage`{:class="block3events"}: le rendre non glissable, basculer vers le costume simple et le cacher.
>
> <p align="center"><img src="images/cutter.png" alt="Cutter sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when I receive [démarrage v]
> set drag mode [non glissable v]
> switch costume to (coupeur v)
> hide
> ```

> [!TASK]
>
> Fais apparaître l'équipement uniquement lorsque le joueur peut se le permettre. Le son et la bulle de dialogue indiquent au joueur ce qui vient d'apparaître.
>
> Le coupeur coûte 25 de la variable de score, donc il apparaît quand le joueur ou la joueuse a plus de `24`{:class="block3operators"}. Utilise des chiffres plus élevés pour rendre les équipements ultérieurs plus chers.
>
> ```blocks3
> when I receive [démarrage v]
> set drag mode [non glissable v]
> switch costume to (coupeur v)
> hide
> +wait until <(pizzas) > (24)>
> +show
> +start sound (Alert v)
> +say [Nouvel équipement débloqué !] for (2) seconds
> ```

> [!TIP]
>
> Une **condition de déblocage** est une règle qui rend un élément disponible uniquement après que le joueur ait accompli suffisamment d'actions.

> [!TASK]
>
> Ajoute le son `Tada`{:class="block3sound"} à ton sprite d'équipement.

> [!TASK]
>
> Rends-le achetable. Vérifie que le coupeur utilise toujours son premier costume et que le joueur a au moins 25 pizzas. Soustrais son prix, ajouter `1`{:class="block3variables"} à `pizzas par clic`{:class="block3variables"}, puis basculer sur le costume "acheté". L'utilisation de `ajouter`{:class="block3variables"} plutôt que `mettre`{:class="block3variables"} laisse les mises à jour s'ajouter dans n'importe quel ordre. Le costume garde en mémoire qu'il a été acheté, donc les clics suivants seront sans effet.
>
> <p align="center"><img src="images/cutter.png" alt="Cutter sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> if <<(costume [numéro v]) = (1)> and <(pizzas) > (24)>> then
> start sound (Tada v)
> change [pizzas v] by (-25)
> change [pizzas par clic v] by (1)
> next costume
> end
> ```

Clique jusqu'à ce que le score atteigne 25. Achète le coupeur et vérifie que le score diminue de 25, la coche verte apparaît et chaque clic vaut désormais 2. Clique à nouveau sur le coupeur : le score et le costume doivent rester les mêmes. Redémarre le jeu et vérifie que tu peux l'acheter à nouveau.

> [!TIP]
>
> Les développeur·euses de jeux conçoivent et testent souvent d'abord un **prototype** fonctionnel. Réparer le coupeur avant de copier ses scripts rend les problèmes plus faciles à trouver.
