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
> Utilise la case **Taille** sous la scène pour redimensionner le deuxième assistant, puis déplace-le par glisser-déposer afin de le positionner correctement. Dans le projet de démonstration, la grand-mère mesure 30% de sa taille initiale et se trouve en dessous du chef, à droite.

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
> Clique sur la **Scène** et ajoute des valeurs de départ pour les nouvelles variables. Le deuxième assistant commence à 100 pizzas parce qu'il travaille cinq fois plus vite.
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set [pizzas v] to (0)
> set [pizzas par clic v] to (1)
> set [chefs v] to (0)
> set [prix chef v] to (50)
> +set [grands-mères v] to (0)
> +set [prix grand-mère v] to (100)
> mettre à jour les pizzas par seconde :: custom
> broadcast (démarrage v)
> forever
> wait (1) seconds
> change [pizzas v] by (pizzas par seconde)
> end
> ```

Clique sur le drapeau vert. Les nouvelles lectures devraient montrer `grands-mères`{:class="block3variables"} à 0 et `prix grand-mère`{:class="block3variables"} à 100.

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
> change [pizzas v] by ((0) - (prix grand-mère))
> change [grands-mères v] by (1)
> set [prix grand-mère v] to (round ((prix grand-mère) * (1.15)))
> broadcast (mettre à jour v)
> ```

> [!TASK]
>
> Mets à jour le script de drapeau vert copié afin que le deuxième assistant n'apparaisse que lorsque son propre prix est abordable.
>
> <p align="center"><img src="images/granny.png" alt="Granny sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set drag mode [non glissable v]
> hide
> forever
> if <(pizzas) > ((prix grand-mère) - (1))> then
> show
> else
> hide
> end
> end
> ```

Clique sur le drapeau vert et augmente le score. Le premier assistant devrait apparaître à 50 pizzas et le second assistant à 100 pizzas.

> [!TASK]
>
> Mets à jour la définition `mettre à jour les pizzas par seconde`{:class="block3custom"}.
>
> Le nombre de chefs représente déjà leur contribution, car chacun prépare une pizza par seconde. Chaque grand-mère en fait cinq, donc multiplie seulement `grands-mères`{:class="block3variables"} par `5`{:class="block3operators"}.
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> define mettre à jour les pizzas par seconde
> set [pizzas par seconde v] to ((chefs) + ((grands-mères) * (5)))
> ```

> [!TIP]
>
> Choisir les coûts et les récompenses de manière à ce que chaque amélioration paraisse intéressante s'appelle l'**équilibrage du jeu**.

Achète un premier assistant et une grand-mère. Les `pizzas par seconde`{:class="block3variables"} devraient devenir 6 : l'une du premier assistant et cinq de la grand-mère. Arrête de cliquer et vérifie que le score augmente de six points chaque seconde.

Tu as maintenant d'un clicker infini complet : clics, équipements et assistants répétables fonctionnent tous ensemble.

> [!TIP]
>
> Cliquer, gagner, acheter des améliorations, puis gagner encore plus vite constituent le **cycle de jeu principal**.
