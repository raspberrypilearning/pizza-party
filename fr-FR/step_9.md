## Animer les clics automatiques

Donne à tes assistants une légère impulsion pour qu'ils paraissent occupés au travail.

> [!TASK]
>
> Ajoute ce script à ton premier assistant. Il agrandit un peu le sprite, puis le rétrécit, et ce, sans cesse. `set size to`{:class="block3looks"} starts each game at the helper's normal size, so stopping mid-pulse can't leave it bigger. Use your helper's size: the demo project's chef is 30%.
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
> Ajoute le même script à ton autre assistant en le faisant glisser sur lui dans la liste des sprites. If that helper is a different size, change the number in `set size to`{:class="block3looks"}.

Clique sur le drapeau vert. Chaque assistant devrait grandir de 10 au total, rétrécir de 10, puis revenir à sa taille initiale avant la prochaine impulsion. Laisse le jeu tourner et vérifie que les indicateurs continuent de clignoter pendant que le score augmente chaque seconde. Stop the game mid-pulse and start it again: the helpers should be back at their normal size.

> [!TIP]
>
> Les petites animations qui rendent un jeu vivant sans modifier ses règles font partie de **sensation de jeu**, parfois appelé **juice** (jus).

> [!SAVE]
