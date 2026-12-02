## Animate the auto-clickers

Give your helpers a gentle pulse so they look busy at work.

> [!TASK]
>
> Add this script to your first helper. It grows the sprite a little, then shrinks it back, over and over. `set size to`{:class="block3looks"} starts each game at the helper's normal size, so stopping mid-pulse can't leave it bigger. Use your helper's size: the demo project's chef is 30%.
>
> <p align="center"><img src="images/chef.png" alt="Chef sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set size to (30) %
> forever
> repeat (5)
> change size by (2)
> wait (0.05) seconds
> end
> repeat (5)
> change size by (-2)
> wait (0.05) seconds
> end
> end
> ```

> [!TASK]
>
> Add the same script to your other helper by dragging it onto them in the sprite list. If that helper is a different size, change the number in `set size to`{:class="block3looks"}.

Click the green flag. Each helper should grow by 10 in total, shrink by 10, and return to its starting size before the next pulse. Leave the game running and check that the helpers keep pulsing while the score still rises every second. Stop the game mid-pulse and start it again: the helpers should be back at their normal size.

> [!TIP]
>
> Small animations that make a game feel lively without changing its rules are part of **game feel**, sometimes called **juice**.

> [!SAVE]
