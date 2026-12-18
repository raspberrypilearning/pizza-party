## Ajouter plus d'équipement

Développe le prototype du coupeur avec deux améliorations supplémentaires qui rendent chaque clic encore plus rentable.

> [!TASK]
>
> Ajoute un rouleau à pâtisserie comme nouveau sprite.
>
> ![Le rouleau à pâtisserie du projet de démonstration.](images/rolling_pin.png)
>
> Utilise ton propre équipement, ou enregistre [le sprite du rouleau à pâtisserie](images/rolling-pin-sprite.png) et importe-le avec **Télécharger**.

> [!TASK]
>
> Utilise la case **Taille** située sous la Scène pour redimensionner le rouleau à pâtisserie, puis fais-le glisser à côté du coupeur. Le rouleau à pâtisserie du projet de démonstration à 30% de sa taille initiale.

> [!TASK]
>
> Ouvre l'onglet **Costumes** du rouleau à pâtisserie. Fais un clic droit sur son costume et choisis **dupliquer**, en gardant le costume simple en premier et le costume copié en second.
>
> Ajoute une coche verte au deuxième costume pour que le joueur puisse voir quand le rouleau à pâtisserie a été acheté.

> [!TASK]
>
> Copie les deux scripts du coupeur sur le rouleau à pâtisserie en faisant glisser chaque script sur le rouleau à pâtisserie dans la liste des sprites. Ajoute également les sons `Alert`{:class="block3sound"} et `Tada`{:class="block3sound"}.
>
> > [!NOPRINT]
> >
> > ![Glisser des scripts de la zone de code sur un autre sprite pour les copier.](images/copy-equipment-scripts.gif)

> [!TASK]
>
> Mets à jour les scripts copiés pour le rouleau à pâtisserie. Cela coûte 500 et ajoute `4`{:class="block3variables"} à `pizzas par clic`{:class="block3variables"}.
>
> <p align="center"><img src="images/rolling_pin.png" alt="Rolling pin sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when I receive [démarrage v]
> set drag mode [non glissable v]
> switch costume to (rouleau_a_patisserie v)
> hide
> wait until <(pizzas) > (499)>
> show
> start sound (Alert v)
> say [Nouvel équipement débloqué !] for (2) seconds
> ```
>
> ```blocks3
> when this sprite clicked
> if <<(costume [numéro v]) = (1)> and <(pizzas) > (499)>> then
> start sound (Tada v)
> change [pizzas v] by (-500)
> change [pizzas par clic v] by (4)
> next costume
> end
> ```

Clique jusqu'à ce que le score atteigne 500. Le rouleau à pâtisserie apparaît ; clique dessus pour l’acheter et vérifie que son costume coche verte apparaît.

> [!TASK]
>
> Ajoute un four comme nouveau sprite.
>
> ![Le four du projet de démonstration.](images/oven.png)
>
> Utilise ton propre équipement, ou enregistre [le sprite du four](images/oven-sprite.png) et importe-le avec **Télécharger**.

> [!TASK]
>
> Redimensionne le four et fais-le glisser à côté des autres équipements. Le four du projet de démonstration à 17% de sa taille initiale.

> [!TASK]
>
> Ouvre l'onglet **Costumes** du four. Fais un clic droit sur son costume et choisis **dupliquer**, en gardant le costume simple en premier et le costume copié en second.
>
> Ajoute une coche verte au deuxième costume pour que le joueur puisse voir quand le four a été acheté.

> [!TASK]
>
> Copie les deux scripts du rouleau à pâtisserie sur le four en faisant glisser chaque script sur le four dans la liste des sprites. Ajoute également les sons `Alert`{:class="block3sound"} et `Tada`{:class="block3sound"}.

> [!TASK]
>
> Mets à jour les scripts copiés pour le four. Cela coûte 3000 et ajoute `18`{:class="block3variables"} aux `pizzas par clic`{:class="block3variables"}.
>
> <p align="center"><img src="images/oven.png" alt="Oven sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when I receive [démarrage v]
> set drag mode [non glissable v]
> switch costume to (four v)
> hide
> wait until <(pizzas) > (2999)>
> show
> start sound (Alert v)
> say [Nouvel équipement débloqué !] for (2) seconds
> ```
>
> ```blocks3
> when this sprite clicked
> if <<(costume [numéro v]) = (1)> and <(pizzas) > (2999)>> then
> start sound (Tada v)
> change [pizzas v] by (-3000)
> change [pizzas par clic v] by (18)
> next costume
> end
> ```

Clique jusqu'à ce que le score atteigne 3000. Achète le four et vérifie que son logo à coche verte apparaît. Avec les trois équipements, chaque clic vaut 24.

> [!TASK]
>
> Pour gagner, il faut que le joueur obtienne toutes les améliorations. Sur ton sprite de clic principal, mets à jour le `attendre jusqu'à`{:class="block3control"} afin que le joueur ou la joueuse ait besoin d'un score élevé **et** de tout l'équipement (dans le projet de démonstration, les trois ensemble font que `pizzas par clic`{:class="block3variables"} est égal à `24`{:class="block3variables"}).
>
> <p align="center"><img src="images/pizza.png" alt="Pizza sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when I receive [démarrage v]
> +wait until <<(pizzas) > (10000)> and <(pizzas par clic) = (24)>>
> start sound (Win v)
> say [Tu as gagné !] for (2) seconds
> stop [tout v]
> ```

Achète les trois équipements. Le message de victoire n'apparaît désormais que lorsque le projet de démonstration est entièrement équipé.
