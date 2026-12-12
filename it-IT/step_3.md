## Aggiungi il primo equipaggiamento

Aggiungi equipaggiamento che il giocatore può sbloccare per rendere ogni clic più rilevante.

> [!TASK]
>
> Crea una variabile chiamata `pizze per clic`{:class="block3variables"}. Questo è quanto un clic aggiunge al punteggio del progetto demo.
>
> If your score variable is not `pizzas`{:class="block3variables"}, give this variable a matching name, such as `coins per click`{:class="block3variables"} or `goals per click`{:class="block3variables"}.

> [!TIP]
>
> Tutte le informazioni che un gioco memorizza e che cambiano nel tempo, come punteggi, prezzi e potenziamenti, vengono definite **stato del gioco**.

> [!TASK]
>
> Click the **Stage** and set `pizzas per click`{:class="block3variables"} to `1`{:class="block3variables"} on the green flag, so a click always adds at least one.
>
> ![Selezione dello Stage, a destra dell'elenco degli sprite.](images/select-stage.png)
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set [pizzas v] to (0)
> +set [pizzas per click v] to (1)
> broadcast (start v)
> ```

> [!TASK]
>
> On your main clicker sprite, make each click use the variable instead of a fixed `1`{:class="block3variables"}.
>
> <p align="center"><img src="images/pizza.png" alt="Pizza sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> start sound (Tennis Hit v)
> +change [pizzas v] by (pizzas per click)
> change size by (10)
> wait (0.05) seconds
> change size by (-10)
> ```

Nothing changes yet, because `pizzas per click`{:class="block3variables"} is still 1. L'attrezzatura lo potenzierà.

> [!TASK]
>
> Aggiungi il tuo primo elemento di equipaggiamento come nuovo sprite. Scegli qualcosa che sembri migliorare ogni clic, come uno strumento, una macchina, un potenziamento o un badge. Il progetto dimostrativo utilizza una rotella tagliapizza.
>
> Usa il tuo equipaggiamento oppure salva [lo sprite della rotella tagliapizza](images/cutter-sprite.png) e caricalo con **Importa**.
>
> ![La rotella tagliapizza del progetto dimostrativo.](images/cutter.png)

> [!TASK]
>
> Seleziona lo sprite dell'attrezzatura e usa la casella **Dimensione** sotto lo Stage per adattarlo. The demo project's cutter is 30% size.
>
> Trascinalo vicino alla parte inferiore dello Stage, lasciando spazio per altri due sprite di equipaggiamento accanto ad esso.

> [!TASK]
>
> Nella scheda **Costumi**, fai clic con il pulsante destro del mouse sul costume dell'equipaggiamento e scegli **duplica**. Mantieni il costume semplice prima e il costume copiato in seconda posizione.
>
> ![Click destro su un costume per duplicarlo nella scheda Costumi.](images/duplicate-costume.png)

> [!TASK]
>
> Modifica il secondo costume in modo che mostri chiaramente che l'attrezzatura è stata acquistata. Il progetto demo aggiunge un segno di spunta verde.
>
> ![Il costume della rotella con l'aggiunta di una spunta verde.](images/cutter2.png)

> [!TASK]
>
> Aggiungi il suono `Alert`{:class="block3sound"} allo sprite del tuo equipaggiamento.

> [!TASK]
>
> Set up the equipment when it receives `start`{:class="block3events"}: make it not draggable, switch to the plain costume, and hide it.
>
> <p align="center"><img src="images/cutter.png" alt="Cutter sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when I receive [start v]
> set drag mode [not draggable v]
> switch costume to (cutter v)
> hide
> ```

> [!TASK]
>
> Fai apparire l'equipaggiamento solo una volta che il giocatore può permetterselo. Il suono e il fumetto comunicano al giocatore cosa è appena apparso.
>
> The cutter costs 25 of the score variable, so it appears when the player has more than `24`{:class="block3operators"}. Utilizzare numeri più grandi per rendere più costose le apparecchiature successive.
>
> ```blocks3
> when I receive [start v]
> set drag mode [not draggable v]
> switch costume to (cutter v)
> hide
> +wait until <(pizzas) > (24)>
> +show
> +start sound (Alert v)
> +say [New equipment unlocked!] for (2) seconds
> ```

> [!TIP]
>
> Una **condizione di sblocco** è una regola che rende qualcosa disponibile solo dopo che il giocatore ha fatto abbastanza.

> [!TASK]
>
> Aggiungi il suono `Tada`{:class="block3sound"} allo sprite del tuo equipaggiamento.

> [!TASK]
>
> Rendilo acquistabile. Check that the cutter is still wearing its first costume and that the player has at least 25 pizzas. Subtract its price, add `1`{:class="block3variables"} to `pizzas per click`{:class="block3variables"}, then switch to the "bought" costume. Using `change`{:class="block3variables"} rather than `set`{:class="block3variables"} lets upgrades add up in any order. Il costume ci ricorda che l'acquisto è avvenuto, quindi i clic successivi non hanno alcun effetto.
>
> <p align="center"><img src="images/cutter.png" alt="Cutter sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> if <<(costume [number v]) = (1)> and <(pizzas) > (24)>> then
> start sound (Tada v)
> change [pizzas v] by (-25)
> change [pizzas per click v] by (1)
> next costume
> end
> ```

Clicca fino a quando il punteggio raggiunge 25. Acquista la rotella tagliapizza e verifica che il punteggio scenda di 25, che appaia il segno di spunta verde e che ogni clic valga ora 2. Fai di nuovo clic sulla rotella tagliapizza: il punteggio e il costume dovrebbero rimanere invariati. Riavvia il gioco e verifica se puoi acquistarlo di nuovo.

> [!TIP]
>
> Spesso gli sviluppatori di videogiochi creano e testano prima un singolo **prototipo** funzionante. Sistemare gli script della rotella tagliapizza prima di copiarli rende più facile individuare i problemi.
