## Ajouter des clics automatiques

Ajoute un assistant qui fait des pizzas chaque seconde, même lorsque le joueur arrête de cliquer. Le joueur peut engager le même type d'assitant plus d'une fois, et chacun ajoute une autre pizza par seconde.

> [!TASK]
>
> Ajoute un sprite d'assistant. Choisis un personnage ou une machine qui semble pouvoir fonctionner automatiquement. Le projet de démonstration utilise un chef cuisinier.
>
> <img src="images/chef.png" alt="The demo project's chef helper." width="300" height="300" style="object-fit: contain;">
>
> Utilise ton assistant, ou enregistre [le sprite chef] (images/chef-sprite.png) et importe-le avec **Télécharger**.

> [!TASK]
>
> Sélectionne l'assistant et utilise la case **Taille** au-dessous de la scène pour l'ajuster. The demo project's chef is 30% size.
>
> Glisse-le dans une partie vide de la scène où il ne couvrira pas le score ou l'équipement. Le projet de démonstration met le chef sur la droite.

> [!TASK]
>
> Ajoute le son `Clang`{:class="block3sound"} au sprite d'assistant.

> [!TASK]
>
> Crée une variable appelée `chefs`{:class="block3variables"}. Cela enregistre le nombre de chefs recrutés par le joueur.

> [!TASK]
>
> Crée une variable appelée `prix chef`{:class="block3variables"}. Elle stocke combien de pizzas le prochain chef coûte.

> [!TASK]
>
> Crée une variable appelée `pizzas par seconde`{:class="block3variables"}. Cela indique combien de pizzas tous les assistants préparent chaque seconde.

> [!TASK]
>
> Click the **Stage** and give starting values to the helper variables on the green flag.
>
> The first helper costs 50, so the cutter still unlocks first at 25.
>
> ![Sélection de la scène, à droite de la liste des sprites.](images/select-stage.png)
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set [pizzas v] to (0)
> set [pizzas per click v] to (1)
> +set [chefs v] to (0)
> +set [chef price v] to (50)
> +set [pizzas per second v] to (0)
> broadcast (start v)
> ```

Clique sur le drapeau vert. The new readouts should show `chefs`{:class="block3variables"} as 0, `chef price`{:class="block3variables"} as 50, and `pizzas per second`{:class="block3variables"} as 0.

> [!TASK]
>
> Sur le sprite d'assistant, démarre son script d'achat. Cliquer sur l'assistant dépense son prix actuel et recrute un assistant.
>
> Le bloc `mettre`{:class="block3variables"} a besoin d'un nombre négatif pour dépenser des pizzas. `0 - chef price`{:class="block3operators"} turns the price into that negative number.
>
> <p align="center"><img src="images/chef.png" alt="Chef sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> start sound (Clang v)
> change [pizzas v] by ((0) - (chef price))
> change [chefs v] by (1)
> ```

> [!TASK]
>
> Ajoute un bloc pour que le prochain assistant coûte environ 15% de plus.
>
> Multiplying by `1.15`{:class="block3operators"} adds 15% to the old price. `arrondi`{:class="block3operators"} conserve le nouveau prix sous forme de nombre entier.
>
> ```blocks3
> quand ce sprite est cliqué
> jouer le son (Clang v)
> ajouter((0) - (prix chef)) à [pizzas v] 
> ajouter 1 à [chefs v] 
> +mettre [prix chef v] à (arrondir ((prix chef) * (1,15)))
> ```

Le premier assistant coûte 50 pizzas. After buying it, `chefs`{:class="block3variables"} should be 1 and `chef price`{:class="block3variables"} should be 57.

> [!TIP]
>
> Une **courbe de progression** contrôle à quelle vitesse un jeu devient plus difficile, plus rapide ou plus coûteux au fur et à mesure que le joueur s'améliore.

> [!TASK]
>
> Faire apparaître l'assistant uniquement lorsque le joueur peut se permettre le prix actuel.
>
> Scratch has no `greater than or equal to`{:class="block3operators"} block. Because the score uses whole numbers, checking for `pizzas > chef price - 1`{:class="block3operators"} does the same thing.
>
> <p align="center"><img src="images/chef.png" alt="Chef sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set drag mode [not draggable v]
> hide
> forever
> if <(pizzas) > ((chef price) - (1))> then
> show
> else
> hide
> end
> end
> ```

Clique sur le drapeau vert et clique sur le sprite principal. L'assistant devrait rester caché jusqu'à 49 pizzas et apparaître lorsque le score atteint 50.

> [!TASK]
>
> Click the **Stage**. Dans `Mes blocs`{:class="block3custom"}, clique sur **Créer un bloc**, nomme-le `mettre à jour les pizzas par seconde`{:class="block3custom"}, et crée sa définition.
>
> Chaque chef fait une pizza par seconde, donc le prix est le même que le nombre stocké dans `chefs`{:class="block3variables"}.
>
> ![Sélection de la scène, à droite de la liste des sprites.](images/select-stage.png)
>
> ![Le bouton Créer un bloc dans la palette Mes blocs.](images/make-a-block.png)
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> define update pizzas per second
> set [pizzas per second v] to (chefs)
> ```

> [!TIP]
>
> Dans de nombreux langages de programmation, un bloc de code réutilisable comme celui-ci est appelé une **fonction**.

> [!TASK]
>
> Add a script that runs the new block whenever a helper asks for the rate to be updated.
>
> In the `when I receive`{:class="block3events"} block, open the message menu, choose **New message**, and name it `update`{:class="block3events"}.
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> when I receive (update v)
> update pizzas per second :: custom
> ```

> [!TASK]
>
> Broadcast `update`{:class="block3events"} at the end of the helper's buy script so the Stage recalculates the rate after every purchase.
>
> <p align="center"><img src="images/chef.png" alt="Chef sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> start sound (Clang v)
> change [pizzas v] by ((0) - (chef price))
> change [chefs v] by (1)
> set [chef price v] to (round ((chef price) * (1.15)))
> +broadcast (update v)
> ```

> [!TASK]
>
> Finish the green flag script with the game's clock. Replace `set pizzas per second to 0`{:class="block3variables"} with your `update pizzas per second`{:class="block3custom"} block. Then, after `broadcast (start)`{:class="block3events"}, add a `forever`{:class="block3control"} loop that adds the current `pizzas per second`{:class="block3variables"} rate to the score every second.
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set [pizzas v] to (0)
> set [pizzas per click v] to (1)
> set [chefs v] to (0)
> set [chef price v] to (50)
> +update pizzas per second :: custom
> broadcast (start v)
> +forever
> wait (1) seconds
> change [pizzas v] by (pizzas per second)
> end
> ```

> [!TIP]
>
> Un moment régulier où un jeu met à jour ses numéros est appelé **tic**. Ce clicker émet un tic par seconde.

Clique sur le drapeau vert, gagne 50 pizzas et achète un assistant. Check that `chefs`{:class="block3variables"} becomes 1 and `pizzas per second`{:class="block3variables"} becomes 1, then stop clicking. Le score devrait augmenter d'un point chaque seconde.

L'assistant est une amélioration répétable. Quand le score atteint son nouveau prix, le même sprite apparaît à nouveau pour que le joueur puisse en recruter un autre.
