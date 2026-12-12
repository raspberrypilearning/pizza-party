## Ajouter le premier équipement

Ajoute des équipements que le joueur peut débloquer pour que chaque clic ait plus de valeur.

> [!TASK]
>
> Crée une variable appelée `pizzas par clic`{:class="block3variables"}. Voici l'impact d'un seul clic sur le score du projet de démonstration.
>
> If your score variable is not `pizzas`{:class="block3variables"}, give this variable a matching name, such as `coins per click`{:class="block3variables"} or `goals per click`{:class="block3variables"}.

> [!TIP]
>
> L'ensemble des informations évolutives qu'un jeu mémorise, comme les scores, les prix et les améliorations, est appelé **état du jeu**.

> [!TASK]
>
> Click the **Stage** and set `pizzas per click`{:class="block3variables"} to `1`{:class="block3variables"} on the green flag, so a click always adds at least one.
>
> ![Sélection de la scène, à droite de la liste des sprites.](images/select-stage.png)
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set [pizzas v] to (0)
> +set [pizzas per click v] to (1)
> broadcast (start v)
> ```

> [!TASK]
>
> On your main clicker sprite, make each click use the variable instead of a fixed `1`{:class="block3variables"}.
>
> <p align="center"><img src="images/pizza.png" alt="Pizza sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> start sound (Tennis Hit v)
> +change [pizzas v] by (pizzas per click)
> change size by (10)
> wait (0.05) seconds
> change size by (-10)
> ```

Nothing changes yet, because `pizzas per click`{:class="block3variables"} is still 1. L'équipement va l'améliorer.

> [!TASK]
>
> Ajoute ton premier équipement en tant que nouveau sprite. Choisis quelque chose qui semble améliorer chaque clic, comme un outil, une machine, un power-up ou un badge. Le projet de démonstration utilise un coupeur.
>
> Utilise ton propre équipement, ou enregistre [le sprite coupeur] (images/cutter-sprite.png) et importe-le avec **Télécharger**.
>
> ![Le coupeur du projet démo.](images/cutter.png)

> [!TASK]
>
> Sélectionne le sprite de l'équipement et utilise la case **Taille** située sous la scène pour l'ajuster. The demo project's cutter is 30% size.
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
> ![Le costume coupeur avec une coche verte ajoutée.](images/cutter2.png)

> [!TASK]
>
> Ajoute le son `Alert`{:class="block3sound"} à ton sprite d'équipement.

> [!TASK]
>
> Set up the equipment when it receives `start`{:class="block3events"}: make it not draggable, switch to the plain costume, and hide it.
>
> <p align="center"><img src="images/cutter.png" alt="Cutter sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when I receive [start v]
> set drag mode [not draggable v]
> switch costume to (cutter v)
> hide
> ```

> [!TASK]
>
> Fais apparaître l'équipement uniquement lorsque le joueur peut se le permettre. Le son et la bulle de dialogue indiquent au joueur ce qui vient d'apparaître.
>
> The cutter costs 25 of the score variable, so it appears when the player has more than `24`{:class="block3operators"}. Utilise des chiffres plus élevés pour rendre les équipements ultérieurs plus chers.
>
> ```blocks3
> when I receive [start v]
> set drag mode [not draggable v]
> switch costume to (cutter v)
> hide
> +wait until <(pizzas) > (24)>
> +show
> +start sound (Alert v)
> +say [New equipment unlocked!] for (2) seconds
> ```

> [!TIP]
>
> Une **condition de déblocage** est une règle qui rend un élément disponible uniquement après que le joueur ait accompli suffisamment d'actions.

> [!TASK]
>
> Ajoute le son `Tada`{:class="block3sound"} à ton sprite d'équipement.

> [!TASK]
>
> Rends-le achetable. Check that the cutter is still wearing its first costume and that the player has at least 25 pizzas. Subtract its price, add `1`{:class="block3variables"} to `pizzas per click`{:class="block3variables"}, then switch to the "bought" costume. Using `change`{:class="block3variables"} rather than `set`{:class="block3variables"} lets upgrades add up in any order. Le costume garde en mémoire qu'il a été acheté, donc les clics suivants seront sans effet.
>
> <p align="center"><img src="images/cutter.png" alt="Cutter sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> if <<(costume [number v]) = (1)> and <(pizzas) > (24)>> then
> start sound (Tada v)
> change [pizzas v] by (-25)
> change [pizzas per click v] by (1)
> next costume
> end
> ```

Clique jusqu'à ce que le score atteigne 25. Achète le coupeur et vérifie que le score diminue de 25, la coche verte apparaît et chaque clic vaut désormais 2. Clique à nouveau sur le coupeur : le score et le costume doivent rester les mêmes. Redémarre le jeu et vérifie que tu peux l'acheter à nouveau.

> [!TIP]
>
> Les développeur·euses de jeux conçoivent et testent souvent d'abord un **prototype** fonctionnel. Réparer le coupeur avant de copier ses scripts rend les problèmes plus faciles à trouver.
