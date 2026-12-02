## Make the clicker

Add something to click and a score that goes up when you click it.

> [!TASK]
>
> Open a [fresh Scratch project](https://scratch.mit.edu/projects/editor/){:target="_blank"} in a new tab.

> [!TASK]
>
> Delete the cat sprite using the trashcan symbol.
>
> ![Deleting a sprite with the trashcan icon.](images/delete-sprite.png)

> [!TASK]
>
> Add your own sprite with **Choose a Sprite** (library, **Upload**, or **Paint**).
>
> ![The Choose a Sprite button in the bottom-right of the Scratch editor.](images/sprite-choose.png)
>
> Choose one clear thing players can click lots of times, such as food, treasure, a mascot, a ball, or something you draw yourself. The demo project uses a pizza.
>
> Use your own sprite, or save [the pizza sprite](images/pizza-sprite.png) and import it with **Upload**.
>
> ![The demo project's pizza sprite.](images/pizza.png)

> [!TASK]
>
> Make a score variable and give it a sensible plural name, such as `pizzas`{:class="block3variables"}, `coins`{:class="block3variables"}, `goals`{:class="block3variables"}, or `stars`{:class="block3variables"}. Tick it so the player can see their score.
>
> The demo blocks use `pizzas`{:class="block3variables"}. If you choose another name, use your variable wherever you see `pizzas`{:class="block3variables"}.
>
> ![The Make a Variable button in the Variables palette.](images/make-a-variable.png)
>
> ![A ticked variable checkbox showing the value on the stage.](images/variable-checkbox.png)

> [!TASK]
>
> Make your sprite clickable, so each click increases your score variable.
>
> <p align="center"><img src="images/pizza.png" alt="Pizza sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> change [pizzas v] by (1)
> ```

Click your sprite. Your score variable goes up.

> [!TASK]
>
> Add a sound so a click is fun. Open the **Sounds** tab, click the speaker icon, and pick something short.
>
> ![The Sounds tab at the top-left of the editor.](images/sounds_tab.png)
>
> Add it to the top of your script. Use `start sound`{:class="block3sound"} in this project, not `play sound until done`{:class="block3sound"}, so the sound starts without holding up the rest of the program.
>
> ```blocks3
> when this sprite clicked
> +start sound (Tennis Hit v)
> change [pizzas v] by (1)
> ```

> [!TIP]
>
> Code that starts something and then keeps going is called **non-blocking** because it does not pause the rest of the program.

> [!TASK]
>
> Make the sprite bounce by changing its size when clicked.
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
> **Visual feedback** shows the player that an action worked. The bounce makes every click feel real, even before the player checks the score.

> [!TASK]
>
> Start a new script. On the green flag, set the sprite to `not draggable`{:class="block3sensing"} so the player clicks it instead of accidentally dragging it around the stage.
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
> ![Selecting the Stage, to the right of the sprite list.](images/select-stage.png)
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
> Add the `Win`{:class="block3sound"} sound to your clicker sprite.

> [!TASK]
>
> Add the **win condition** as a new script that runs when the sprite receives `start`{:class="block3events"}. It waits until the score is high enough, then celebrates.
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
> A **win condition** is the rule that decides when a player has completed or won a game.

> [!TASK]
>
> **Test:** Click the green flag. Your score should start at 0 and climb each click.
