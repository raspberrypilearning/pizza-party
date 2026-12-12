## Aggiungi un aiutante

Aggiungi un aiutante che prepara pizze ogni secondo, anche quando il giocatore smette di cliccare. Il giocatore può assumere lo stesso tipo di aiutante più di una volta, e ognuno di essi aggiunge una pizza in più al secondo.

> [!TASK]
>
> Aggiungi uno sprite di supporto. Scegli un personaggio o una macchina che sembri in grado di funzionare automaticamente. Il progetto dimostrativo utilizza uno chef.
>
> <img src="images/chef.png" alt="The demo project's chef helper." width="300" height="300" style="object-fit: contain;">
>
> Utilizza il tuo assistente, oppure salva [lo sprite dello chef](images/chef-sprite.png) e importalo con **Importa**.

> [!TASK]
>
> Seleziona l'aiutante e usa la casella **Dimensione** sotto lo Stage per adattarlo. The demo project's chef is 30% size.
>
> Trascinalo su una parte vuota dello Stage dove non coprirà il punteggio o l'equipaggiamento. Il progetto dimostrativo mette lo chef sulla destra.

> [!TASK]
>
> Aggiungi il suono `Clang`{:class="block3sound"} allo sprite di supporto.

> [!TASK]
>
> Crea una variabile chiamata `chef`{:class="block3variables"}. Questo campo memorizza il numero di chef assunti dal giocatore.

> [!TASK]
>
> Crea una variabile chiamata `prezzo chef`{:class="block3variables"}. Memorizza il costo delle pizze per il prossimo chef.

> [!TASK]
>
> Crea una variabile chiamata `pizze al secondo`{:class="block3variables"}. Mostra quante pizze preparano tutti gli aiutanti in ogni secondo.

> [!TASK]
>
> Click the **Stage** and give starting values to the helper variables on the green flag.
>
> The first helper costs 50, so the cutter still unlocks first at 25.
>
> ![Selezione dello Stage, a destra dell'elenco degli sprite.](images/select-stage.png)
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

Clicca sulla bandierina verde. The new readouts should show `chefs`{:class="block3variables"} as 0, `chef price`{:class="block3variables"} as 50, and `pizzas per second`{:class="block3variables"} as 0.

> [!TASK]
>
> Sullo sprite dell'aiutante, inizia il suo script di acquisto. Cliccando sull'assistente, si spende il prezzo corrente e si assume un assistente.
>
> Nel blocco `cambia`{:class="block3variables"} va usato di un numero negativo per spendere le pizze. `0 - chef price`{:class="block3operators"} turns the price into that negative number.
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
> Aggiungi un blocco per far sì che il prossimo aiutante costi circa il 15% in più.
>
> Multiplying by `1.15`{:class="block3operators"} adds 15% to the old price. `arrotonda`{:class="block3operators"} mantiene il nuovo prezzo come un numero intero.
>
> ```blocks3
> quando si clicca questo sprite
> avvia riproduzione suono (Clang v)
> cambia [pizze v] di ((0) - (prezzo chef))
> cambia [chef v] di (1)
> +porta [prezzo chef v] a (arrotonda ((prezzo chef) * (1.15)))
> ```

Il primo aiutante costa 50 pizze. After buying it, `chefs`{:class="block3variables"} should be 1 and `chef price`{:class="block3variables"} should be 57.

> [!TIP]
>
> Una **curva di progressione** controlla la velocità con cui un gioco diventa più difficile, più veloce o più costoso man mano che il giocatore migliora.

> [!TASK]
>
> Fai apparire l'aiutante solo quando il giocatore può permettersi il prezzo corrente.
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

Fai clic sulla bandierina verde e poi sullo sprite principale. L'aiutante dovrebbe rimanere nascosto fino a 49 pizze e apparire quando il punteggio raggiunge i 50.

> [!TASK]
>
> Click the **Stage**. Nella sezione `I Miei Blocchi`{:class="block3custom"}, fai clic su **Crea un blocco**, chiamalo `aggiorna pizze al secondo`{:class="block3custom"} e crea la sua definizione.
>
> Ogni chef prepara una pizza al secondo, quindi la velocità è la stessa del numero memorizzato in `chef`{:class="block3variables"}.
>
> ![Selezione dello Stage, a destra dell'elenco degli sprite.](images/select-stage.png)
>
> ![Il pulsante Crea un Blocco nella sezione I Miei Blocchi.](images/make-a-block.png)
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> define update pizzas per second
> set [pizzas per second v] to (chefs)
> ```

> [!TIP]
>
> In molti linguaggi di programmazione, un blocco di codice riutilizzabile come questo è chiamato **funzione**.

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
> Il momento in cui un gioco aggiorna puntualmente i suoi numeri si chiama **tick**. Questo clicker ha un tick ogni secondo.

Clicca sulla bandierina verde, guadagna 50 pizze e assumi un aiutante. Check that `chefs`{:class="block3variables"} becomes 1 and `pizzas per second`{:class="block3variables"} becomes 1, then stop clicking. Il punteggio dovrebbe aumentare di un punto ogni secondo.

L'aiutante è un miglioramento ripetibile. Quando il punteggio raggiunge il nuovo prezzo, lo sprite riappare in modo che il giocatore possa fare un'altra assunzione.
