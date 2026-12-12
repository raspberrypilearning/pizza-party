## Anima i clicker automatici

Fai pulsare leggermente i tuoi aiutanti, in modo che sembrino indaffarati al lavoro.

> [!TASK]
>
> Aggiungi questo script al tuo primo assistente. Ingrandisce leggermente lo sprite, poi lo rimpicciolisce, ripetendo il processo più e più volte. `set size to`{:class="block3looks"} starts each game at the helper's normal size, so stopping mid-pulse can't leave it bigger. Use your helper's size: the demo project's chef is 30%.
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
> Aggiungi lo stesso script all'altro aiutante trascinandolo su di esso nell'elenco degli sprite. If that helper is a different size, change the number in `set size to`{:class="block3looks"}.

Clicca sulla bandierina verde. Ogni aiutante dovrebbe crescere di 10 in totale, ridursi di 10 e tornare alla sua dimensione di partenza prima dell'impulso successivo. Lascia il gioco in esecuzione e controlla che gli aiutanti continuino a pulsare mentre il punteggio sale ancora ogni secondo. Stop the game mid-pulse and start it again: the helpers should be back at their normal size.

> [!TIP]
>
> Piccole animazioni che rendono un gioco più vivace senza cambiarne le regole fanno parte del **sentimento di gioco**, a volte chiamato **succo**.

> [!SAVE]
