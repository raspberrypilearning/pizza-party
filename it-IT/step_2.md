## Crea il clicker

Aggiungi un elemento su cui cliccare e un punteggio che aumenta a ogni clic.

> [!TASK]
>
> Apri un [nuovo progetto Scratch](https://scratch.mit.edu/projects/editor/){:target="_blank"} in una nuova scheda.

> [!TASK]
>
> Elimina lo sprite del gatto usando l'icona del cestino.
>
> ![Eliminazione di uno sprite con l'icona del cestino sulla sua miniatura.](images/delete-sprite.png)

> [!TASK]
>
> Aggiungi il tuo sprite con **Scegli uno Sprite** (Libreria, **Importa**, o **Disegna**).
>
> ![Il pulsante Scegli uno Sprite in basso a destra nell'editor di Scratch.](images/sprite-choose.png)
>
> Scegli un elemento ben definito su cui i giocatori possano cliccare più volte, come cibo, un tesoro, una mascotte, una palla o qualcosa che disegni tu stesso. Il progetto dimostrativo utilizza una pizza.
>
> Usa il tuo sprite, oppure salva [lo sprite della pizza](images/pizza-sprite.png) e importalo con **Importa**.
>
> ![Lo sprite della pizza del progetto demo.](images/pizza.png)

> [!TASK]
>
> Make a score variable and give it a sensible plural name, such as `pizzas`{:class="block3variables"}, `coins`{:class="block3variables"}, `goals`{:class="block3variables"}, or `stars`{:class="block3variables"}. Seleziona questa casella affinché il giocatore possa visualizzare il proprio punteggio.
>
> I blocchi dimostrativi utilizzano `pizze`{:class="block3variables"}. Se scegli un altro nome, usa la tua variabile ovunque vedi `pizze`{:class="block3variables"}.
>
> ![Il pulsante Crea una variabile nel menu Variabili.](images/make-a-variable.png)
>
> ![Una casella di controllo variabile selezionata che mostra il valore nello Stage.](images/variable-checkbox.png)

> [!TASK]
>
> Rendi il tuo sprite cliccabile, in modo che ogni clic aumenti il tuo punteggio.
>
> <p align="center"><img src="images/pizza.png" alt="Pizza sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> change [pizzas v] by (1)
> ```

Fai clic sul tuo sprite. La tua variabile punteggio aumenta.

> [!TASK]
>
> Aggiungi un suono in modo che il clic sia divertente. Apri la scheda **Suoni**, fai clic sull'icona dell'altoparlante e scegli un suono breve.
>
> ![La scheda Suoni in alto a sinistra dell'editor di Scratch.](images/sounds_tab.png)
>
> Aggiungilo alla parte superiore del tuo script. In questo progetto, usa `avvia riproduzione suono`{:class="block3sound"} e non `riproduci suono e attendi la fine`{:class="block3sound"}, in modo che il suono inizi senza bloccare il resto del programma.
>
> ```blocks3
> when this sprite clicked
> +start sound (Tennis Hit v)
> change [pizzas v] by (1)
> ```

> [!TIP]
>
> Il codice che avvia un'operazione e poi continua a eseguirla è detto **non bloccante** se non mette in pausa il resto del programma.

> [!TASK]
>
> Fai rimbalzare lo sprite cambiando la sua dimensione quando si fa clic.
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
> Il **feedback visivo** mostra al giocatore che un'azione ha avuto successo. Il rimbalzo rende ogni clic realistico, ancor prima che il giocatore controlli il punteggio.

> [!TASK]
>
> Inizia un nuovo script. Sulla bandierina verde, utilizza `rendi lo sprite non trascinabile`{:class="block3sensing"} in modo che il giocatore lo possa cliccare senza trascinarlo accidentalmente in giro per lo Stage.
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
> ![Selezione dello Stage, a destra dell'elenco degli sprite.](images/select-stage.png)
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
> Aggiungi il suono `Win`{:class="block3sound"} al tuo sprite clicker.

> [!COMPITO]
>
> Add the **win condition** as a new script that runs when the sprite receives `start`{:class="block3events"}. Aspetta che il punteggio sia abbastanza alto, poi festeggia.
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
> Una **condizione di vittoria** è la regola che stabilisce quando un giocatore ha completato o vinto una partita.

> [!COMPITO]
>
> **Prova:** Clicca sulla bandierina verde. Il tuo punteggio dovrebbe partire da 0 e aumentare a ogni clic.
