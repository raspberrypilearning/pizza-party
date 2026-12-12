## Faire le clic

Ajoute un élément sur lequel cliquer et un score qui augmente lorsqu'on clique dessus.

> [!TASK]
>
> Ouvre un [nouveau projet Scratch](https://scratch.mit.edu/projects/editor/){:target="_blank"} dans un nouvel onglet.

> [!TASK]
>
> Supprime le sprite chat à l'aide du symbole de la corbeille.
>
> ![Suppression d'un sprite avec l'icône de la corbeille.](images/delete-sprite.png)

> [!TASK]
>
> Ajoute ton propre sprite avec **Choisir un sprite** (bibliothèque, **Télécharger**, ou **Peindre**).
>
> ![Le bouton Choisir un sprite en bas à droite de l'éditeur Scratch.](images/sprite-choose.png)
>
> Choisis un élément clair sur lequel les joueurs peuvent cliquer de nombreuses fois, comme de la nourriture, un trésor, une mascotte, un ballon ou quelque chose que tu dessines toi-même. Le projet de démonstration utilise une pizza.
>
> Utilise ton propre sprite, ou enregistre [le sprite pizza](images/pizza-sprite.png) et importe-le avec **Télécharger**.
>
> ![Le sprite de pizza du projet de démonstration.](images/pizza.png)

> [!TASK]
>
> Make a score variable and give it a sensible plural name, such as `pizzas`{:class="block3variables"}, `coins`{:class="block3variables"}, `goals`{:class="block3variables"}, or `stars`{:class="block3variables"}. Coche la case pour que le joueur puisse voir son score.
>
> Les blocs de démonstration utilisent `pizzas`{:class="block3variables"}. Si tu choisis un autre nom, utilise ta variable partout où tu vois `pizzas`{:class="block3variables"}.
>
> ![Le bouton Créer une variable dans la palette Variables.](images/make-a-variable.png)
>
> ![Une case à cocher de variable cochée indiquant la valeur sur la scène.](images/variable-checkbox.png)

> [!TASK]
>
> Rends ton sprite cliquable, afin que chaque clic augmente ton score.
>
> <p align="center"><img src="images/pizza.png" alt="Pizza sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> change [pizzas v] by (1)
> ```

Clique sur ton sprite. La variable de ton score augmente.

> [!TASK]
>
> Ajoute un son pour qu'un clic soit amusant. Ouvre l'onglet **Sons**, clique sur l'icône du haut-parleur et choisis un son court.
>
> ![L'onglet Sons en haut à gauche de l'éditeur.](images/sounds_tab.png)
>
> Ajoute-le en haut de ton script. Utilise `jouer le son`{:class="block3sound"} dans ce projet, pas `jouer le son jusqu'au bout`{:class="block3sound"}, ainsi le son commence sans tenir le reste du programme.
>
> ```blocks3
> when this sprite clicked
> +start sound (Tennis Hit v)
> change [pizzas v] by (1)
> ```

> [!TIP]
>
> Un code qui lance une action et la poursuit est appelé **non bloquant** car il n'interrompt pas le reste du programme.

> [!TASK]
>
> Fais rebondir le sprite en modifiant sa taille lorsqu'on clique dessus.
>
> <p align="center"><img src="images/pizza.png" alt="Pizza sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> start sound (Tennis Hit v)
> change [pizzas v] by (1)
> +change size by (10)
> +wait (0.05) seconds
> +change size by (-10)
> ```

> [!TIP]
>
> **Le retour visuel** indique au joueur qu'une action a fonctionné. Le rebond rend chaque clic réel, avant même que le joueur ne consulte le score.

> [!TASK]
>
> Démarre un nouveau script. Sur le drapeau vert, définis le sprite comme `non glissable`{:class="block3sensing"} afin que le joueur clique dessus au lieu de le déplacer accidentellement sur la scène.
>
> <p align="center"><img src="images/pizza.png" alt="Pizza sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set drag mode [not draggable v]
> ```

> [!TASK]
>
> Click the **Stage** and reset the score on the green flag. Then `broadcast (start)`{:class="block3events"}, so other scripts know the score has been reset. In the `broadcast`{:class="block3events"} block, open the message menu, choose **New message**, and name it `start`{:class="block3events"}.
>
> ![Sélection de la scène, à droite de la liste des sprites.](images/select-stage.png)
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set [pizzas v] to (0)
> broadcast (start v)
> ```

> [!TASK]
>
> Ajoute le son `Win`{:class="block3sound"} à ton sprite de clic.

> [!TASK]
>
> Add the **win condition** as a new script that runs when the sprite receives `start`{:class="block3events"}. Il attend que le score soit suffisamment élevé, puis il célèbre.
>
> <p align="center"><img src="images/pizza.png" alt="Pizza sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when I receive [start v]
> wait until <(pizzas) > (10000)>
> start sound (Win v)
> say [You Win!] for (2) seconds
> stop [all v]
> ```

> [!TIP]
>
> Une **condition de victoire** est la règle qui détermine quand un joueur a terminé ou gagné une partie.

> [!TASK]
>
> **Test :** clique sur le drapeau vert. Ton score devrait commencer à 0 et augmenter à chaque clic.
