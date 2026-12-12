## Add a second auto-clicker

Aggiungi un secondo aiutante più potente che prepara cinque pizze al secondo invece di una.

> [!TASK]
>
> Aggiungi un altro sprite di supporto. Il progetto dimostrativo utilizza una nonna.
>
> ![The demo project's granny helper.](images/granny.png)
>
> Usa il tuo helper, o salva [lo sprite granny](images/granny-sprite.png) e importalo con **Importa Sprite**.

> [!TASK]
>
> Utilizza la casella **Dimensione** sotto lo Stage per ridimensionare il secondo assistente, quindi trascinalo in una posizione libera. The demo project's granny is 30% size and sits below the chef on the right.

> [!TASK]
>
> Copia i due script del tuo primo aiutante sul nuovo sprite: trascina ciascuno script dall'area del codice e rilascialo sul nuovo sprite nell'elenco degli sprite.
>
> > [!NOPRINT]
> >
> > ![Copia degli script dell'assistente chef sull'assistente nonna.](images/copy-helper-scripts.png)

> [!TASK]
>
> Crea una variabile chiamata `nonne`{:class="block3variables"} per indicare quante aiutanti nonne sono state assunte.

> [!TASK]
>
> Crea una variabile chiamata `prezzo della nonna`{:class="block3variables"} per indicare quante pizze costa la prossima nonna.

> [!TASK]
>
> Aggiungi il suono `Collect`{:class="block3sound"} al secondo sprite di supporto.

> [!TASK]
>
> Click the **Stage** and add starting values for the new variables. The second helper starts at 100 pizzas because it works five times faster.
>
> ![Selezione dello Stage, a destra dell'elenco degli sprite.](images/select-stage.png)
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set [pizzas v] to (0)
> set [pizzas per click v] to (1)
> set [chefs v] to (0)
> set [chef price v] to (50)
> +set [grannies v] to (0)
> +set [granny price v] to (100)
> update pizzas per second :: custom
> broadcast (start v)
> forever
> wait (1) seconds
> change [pizzas v] by (pizzas per second)
> end
> ```

Clicca sulla bandierina verde. The new readouts should show `grannies`{:class="block3variables"} as 0 and `granny price`{:class="block3variables"} as 100.

> [!TASK]
>
> Nel secondo aiutante, aggiorna lo script di acquisto copiato in modo che utilizzi il suo suono, il conteggio e il prezzo.
>
> Il blocco `invia a tutti`{:class="block3events"} rimane alla fine perché l'acquisto di uno dei due tipi di aiutante modifica la velocità delle pizze al secondo.
>
> <p align="center"><img src="images/granny.png" alt="Granny sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> start sound (Collect v)
> change [pizzas v] by ((0) - (granny price))
> change [grannies v] by (1)
> set [granny price v] to (round ((granny price) * (1.15)))
> broadcast (update v)
> ```

> [!TASK]
>
> Aggiorna lo script copiato, quello che parte con la bandierina verde, affinché il secondo aiutante venga mostrato solo quando il suo costo è sostenibile.
>
> <p align="center"><img src="images/granny.png" alt="Granny sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set drag mode [not draggable v]
> hide
> forever
> if <(pizzas) > ((granny price) - (1))> then
> show
> else
> hide
> end
> end
> ```

Clicca sulla bandierina verde e fai salire il punteggio. Il primo aiutante dovrebbe apparire a 50 pizze e il secondo aiutante a 100 pizze.

> [!TASK]
>
> Update the `update pizzas per second`{:class="block3custom"} definition.
>
> Il numero degli chef rappresenta già il loro contributo, poiché ognuno prepara una pizza al secondo. Each granny makes five, so multiply only `grannies`{:class="block3variables"} by `5`{:class="block3operators"}.
>
> ![Selezione dello Stage, a destra dell'elenco degli sprite.](images/select-stage.png)
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> define update pizzas per second
> set [pizzas per second v] to ((chefs) + ((grannies) * (5)))
> ```

> [!TIP]
>
> La scelta dei costi e delle ricompense in modo che ogni potenziamento risulti vantaggioso si chiama **bilanciamento del gioco**.

Assumi un primo aiutante e una nonna. `pizzas per second`{:class="block3variables"} should become 6: one from the first helper and five from the granny. Smetti di cliccare e controlla che il punteggio aumenti di sei ogni secondo.

Ora disponi di un clicker infinito e completo: clic, equipaggiamento e aiutanti a ripetizione, tutti funzionanti insieme.

> [!TIP]
>
> Cliccare, guadagnare, acquistare potenziamenti e poi guadagnare più velocemente costituiscono il **ciclo principale** del gioco.
