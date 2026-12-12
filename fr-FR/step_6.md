## Ajouter un deuxième clic automatique

Ajoute un second assistant plus performant qui fait cinq pizzas par seconde au lieu d'une seule.

> [!TASK]
>
> Ajoute un autre sprite d'assistant. Le projet de démonstration utilise une grand-mère.
>
> ![L'assistante grand-mère du projet de démonstration.](images/granny.png)
>
> Utilise ton propre assistant, ou enregistre [le sprite de la grand-mère](images/granny-sprite.png) et importe-le avec **Télécharger**.

> [!TASK]
>
> Utilise la case **Taille** sous la scène pour redimensionner le deuxième assistant, puis déplace-le par glisser-déposer afin de le positionner correctement. The demo project's granny is 30% size and sits below the chef on the right.

> [!TASK]
>
> Copie les deux scripts de ton premier assistant sur le nouveau sprite : fais glisser chaque script depuis la zone de code et dépose-le sur le nouveau sprite dans la liste des sprites.
>
> > [!NOPRINT]
> >
> > ![Copie des scripts d'aide du chef sur l'aide de la grand-mère.](images/copy-helper-scripts.png)

> [!TASK]
>
> Crée une variable appelée `grands-mères`{:class="block3variables"} pour indiquer combien de seconds assistants le joueur a recruté.

> [!TASK]
>
> Crée une variable appelée `prix grand-mère`{:class="block3variables"} pour indiquer le prix de la prochaine pizza.

> [!TASK]
>
> Ajoute le son `Collect`{:class="block3sound"} au second sprite d'assistant.

> [!TASK]
>
> Click the **Stage** and add starting values for the new variables. The second helper starts at 100 pizzas because it works five times faster.
>
> ![Sélectionner la scène, à droite de la liste des sprites.](images/select-stage.png)
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set [pizzas v] to (0)
> set [pizzas per click v] to (1)
> set [chefs v] to (0)
> set [chef price v] to (50)
> +set [grannies v] to (0)
> +set [granny price v] to (100)
> update pizzas per second :: custom
> broadcast (start v)
> forever
> wait (1) seconds
> change [pizzas v] by (pizzas per second)
> end
> ```

Clique sur le drapeau vert. The new readouts should show `grannies`{:class="block3variables"} as 0 and `granny price`{:class="block3variables"} as 100.

> [!TASK]
>
> Sur le deuxième assistant, mets à jour le script d'achat copié pour utiliser son son, son nombre et son prix.
>
> Le `envoyer à tous`{:class="block3events"} reste à la fin parce que l'achat de l'un ou l'autre type d'assistant change le prix des pizzas par seconde.
>
> <p align="center"><img src="images/granny.png" alt="Granny sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> start sound (Collect v)
> change [pizzas v] by ((0) - (granny price))
> change [grannies v] by (1)
> set [granny price v] to (round ((granny price) * (1.15)))
> broadcast (update v)
> ```

> [!TASK]
>
> Mets à jour le script de drapeau vert copié afin que le deuxième assistant n'apparaisse que lorsque son propre prix est abordable.
>
> <p align="center"><img src="images/granny.png" alt="Granny sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set drag mode [not draggable v]
> hide
> forever
> if <(pizzas) > ((granny price) - (1))> then
> show
> else
> hide
> end
> end
> ```

Clique sur le drapeau vert et augmente le score. Le premier assistant devrait apparaître à 50 pizzas et le second assistant à 100 pizzas.

> [!TASK]
>
> Update the `update pizzas per second`{:class="block3custom"} definition.
>
> Le nombre de chefs représente déjà leur contribution, car chacun prépare une pizza par seconde. Each granny makes five, so multiply only `grannies`{:class="block3variables"} by `5`{:class="block3operators"}.
>
> ![Sélection de la scène, à droite de la liste des sprites.](images/select-stage.png)
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> define update pizzas per second
> set [pizzas per second v] to ((chefs) + ((grannies) * (5)))
> ```

> [!TIP]
>
> Choisir les coûts et les récompenses de manière à ce que chaque amélioration paraisse intéressante s'appelle l'**équilibrage du jeu**.

Achète un premier assistant et une grand-mère. `pizzas per second`{:class="block3variables"} should become 6: one from the first helper and five from the granny. Arrête de cliquer et vérifie que le score augmente de six points chaque seconde.

Tu as maintenant d'un clicker infini complet : clics, équipements et assistants répétables fonctionnent tous ensemble.

> [!TIP]
>
> Cliquer, gagner, acheter des améliorations, puis gagner encore plus vite constituent le **cycle de jeu principal**.
