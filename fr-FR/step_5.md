## Ajouter des clics automatiques

Ajoute un assistant qui fait des pizzas chaque seconde, même lorsque le joueur arrête de cliquer. Le joueur peut engager le même type d'assitant plus d'une fois, et chacun ajoute une autre pizza par seconde.

> [!TASK]
>
> Ajoute un sprite d'assistant. Choisis un personnage ou une machine qui semble pouvoir fonctionner automatiquement. Le projet de démonstration utilise un chef cuisinier.
>
> <img src="images/chef.png" alt="The demo project's chef helper." width="300" height="300" style="object-fit: contain;">
>
> Utilise ton assistant, ou enregistre [le sprite chef](images/chef-sprite.png) et importe-le avec **Télécharger**.

> [!TASK]
>
> Sélectionne l'assistant et utilise la case **Taille** au-dessous de la scène pour l'ajuster. Le chef du projet de démonstration est de 30% de sa taille initiale.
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
> Clique sur la **Scène**{:class="block3looks"} et donne des valeurs de départ aux variables d'assistant sur le drapeau vert.
>
> Le premier assistant coûte 50, donc le coupeur se débloque toujours en premier à 25.
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set [pizzas v] to (0)
> set [pizzas par clic v] to (1)
> +set [chefs v] to (0)
> +set [prix chef v] to (50)
> +set [pizzas par seconde v] to (0)
> broadcast (démarrage v)
> ```

Clique sur le drapeau vert. Les nouvelles lectures devraient montrer `chefs`{:class="block3variables"} à 0, `prix chef`{:class="block3variables"} à 50, et `pizzas par seconde`{:class="block3variables"} à 0.

> [!TASK]
>
> Sur le sprite d'assistant, démarre son script d'achat. Cliquer sur l'assistant dépense son prix actuel et recrute un assistant.
>
> Le bloc `mettre`{:class="block3variables"} a besoin d'un nombre négatif pour dépenser des pizzas. `0 - prix chef`{:class="block3operators"} transforme le prix en nombre négatif.
>
> <p align="center"><img src="images/chef.png" alt="Chef sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> start sound (Clang v)
> change [pizzas v] by ((0) - (prix chef))
> change [chefs v] by (1)
> ```

> [!TASK]
>
> Ajoute un bloc pour que le prochain assistant coûte environ 15% de plus.
>
> Multiplier par `1.15`{:class="block3operators"} ajoute 15% à l'ancien prix. `arrondi`{:class="block3operators"} conserve le nouveau prix sous forme de nombre entier.
>
> ```blocks3
> when this sprite clicked
> start sound (Clang v)
> change [pizzas v] by ((0) - (prix chef))
> change [chefs v] by (1)
> +set [prix chef v] to (round ((prix chef) * (1.15)))
> ```

Le premier assistant coûte 50 pizzas. Après l'achat, `chefs`{:class="block3variables"} devrait être égal à 1 et `prix chef`{:class="block3variables"} devrait être égal à 57.

> [!TIP]
>
> Une **courbe de progression** contrôle à quelle vitesse un jeu devient plus difficile, plus rapide ou plus coûteux au fur et à mesure que le joueur s'améliore.

> [!TASK]
>
> Faire apparaître l'assistant uniquement lorsque le joueur peut se permettre le prix actuel.
>
> Scratch n'a pas de bloc `supérieur ou égal à`{:class="block3operators"}. Parce que le score utilise des nombres entiers, vérifie que le `pizzas > prix chef - 1`{:class="block3operators"} fait la même chose.
>
> <p align="center"><img src="images/chef.png" alt="Chef sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set drag mode [non glissable v]
> hide
> forever
> if <(pizzas) > ((prix chef) - (1))> then
> show
> else
> hide
> end
> end
> ```

Clique sur le drapeau vert et clique sur le sprite principal. L'assistant devrait rester caché jusqu'à 49 pizzas et apparaître lorsque le score atteint 50.

> [!TASK]
>
> Clique sur **Scène**. Dans `Mes blocs`{:class="block3custom"}, clique sur **Créer un bloc**, nomme-le `mettre à jour les pizzas par seconde`{:class="block3custom"}, et crée sa définition.
>
> Chaque chef fait une pizza par seconde, donc le prix est le même que le nombre stocké dans `chefs`{:class="block3variables"}.
>
> ![Le bouton Créer un bloc dans la palette Mes blocs.](images/make-a-block.png)
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> define mettre à jour les pizzas par seconde
> set [pizzas par seconde v] to (chefs)
> ```

> [!TIP]
>
> Dans de nombreux langages de programmation, un bloc de code réutilisable comme celui-ci est appelé une **fonction**.

> [!TASK]
>
> Ajoute un script qui exécute le nouveau bloc chaque fois qu'un assistant demande la mise à jour du prix.
>
> Dans le bloc `quand je reçois`{:class="block3events"}, ouvre le menu messages, choisis **Nouveau message**, et nomme-le `mettre à jour`{:class="block3events"}.
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> when I receive (mettre à jour v)
> mettre à jour pizzas par seconde :: custom
> ```

> [!TASK]
>
> Envoie `mettre à jour`{:class="block3events"} à la fin du script d'achat de l'assistant afin que la Scène recalcule le prix après chaque achat.
>
> <p align="center"><img src="images/chef.png" alt="Chef sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> start sound (Clang v)
> change [pizzas v] by ((0) - (prix chef))
> change [chefs v] by (1)
> set [prix chef v] to (round ((prix chef) * (1.15)))
> +broadcast (mettre à jour v)
> ```

> [!TASK]
>
> Termine le script de drapeau vert avec l'horloge du jeu. Remplace `mettre pizzas par seconde à 0`{:class="block3variables"} par ton bloc `mettre à jour pizzas par seconde`{:class="block3custom"}. Ensuite, après `envoyer à tous (démarrage)`{:class="block3events"}, ajoute une boucle `répéter indéfiniment`{:class="block3control"} qui ajoute le prix actuel de `pizzas par seconde`{:class="block3variables"} au score chaque seconde.
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set [pizzas v] to (0)
> set [pizzas par clic v] to (1)
> set [chefs v] to (0)
> set [prix chef v] to (50)
> +mettre à jour les pizzas par seconde :: custom
> broadcast (démarrage v)
> +forever
> wait (1) seconds
> change [pizzas v] by (pizzas par seconde)
> end
> ```

> [!TIP]
>
> Un moment régulier où un jeu met à jour ses numéros est appelé **tic**. Ce clicker émet un tic par seconde.

Clique sur le drapeau vert, gagne 50 pizzas et achète un assistant. Vérifie que `chefs`{:class="block3variables"} devient 1 et que `pizzas par seconde`{:class="block3variables"} devient 1, puis arrête de cliquer. Le score devrait augmenter d'un point chaque seconde.

L'assistant est une amélioration répétable. Quand le score atteint son nouveau prix, le même sprite apparaît à nouveau pour que le joueur puisse en recruter un autre.
