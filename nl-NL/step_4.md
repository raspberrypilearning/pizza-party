## Voeg meer apparatuur toe

Bouw voort op het prototype van de snijder met twee extra upgrades die elke klik nóg waardevoller maken.

> [!TASK]
>
> Voeg een deegroller toe als nieuwe sprite.
>
> ![De deegroller van het demoproject.](images/rolling_pin.png)
>
> Gebruik je eigen apparatuur, of sla [de deegroller-sprite](images/rolling-pin-sprite.png) op en importeer deze met **Upload sprite**.

> [!TASK]
>
> Gebruik het vakje **Grootte** onder het Speelveld om de deegroller te vergroten of verkleinen en sleep hem vervolgens naast de snijder. De deegroller van het demoproject heeft een grootte van 30%.

> [!TASK]
>
> Open het tabblad **Uiterlijken** van de deegroller. Klik met de rechtermuisknop op het uiterlijk en kies **dupliceren**. Bewaar eerst het originele uiterlijk en daarna het gekopieerde uiterlijk.
>
> Voeg een groen vinkje toe aan het tweede uiterlijk, zodat de speler kan zien wanneer de deegroller is gekocht.

> [!TASK]
>
> Kopieer de twee scripts van de snijder naar de deegroller door elk script in de sprite-lijst naar de deegroller te slepen. Voeg ook de geluiden `Alert`{:class="block3sound"} en `Tada`{:class="block3sound"} toe.
>
> > [!NOPRINT]
> >
> > ![Scripts vanuit het codegebied naar een andere sprite slepen om ze te kopiëren.](images/copy-equipment-scripts.gif)

> [!TASK]
>
> Werk de gekopieerde scripts voor de deegroller bij. Het kost 500 en voegt `4`{:class="block3variables"} toe aan `pizza's per klik`{:class="block3variables"}.
>
> <p align="center"><img src="images/rolling_pin.png" alt="Rolling pin sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when I receive [start v]
> set drag mode [niet sleepbaar v]
> switch costume to (rolling_pin v)
> hide
> wait until <(pizza's) > (499)>
> show
> start sound (Alert v)
> say [Nieuwe apparatuur ontgrendeld!] for (2) seconds
> ```
>
> ```blocks3
> when this sprite clicked
> if <<(costume [nummer v]) = (1)> and <(pizza's) > (499)>> then
> start sound (Tada v)
> change [pizza's v] by (-500)
> change [pizza's per klik v] by (4)
> next costume
> end
> ```

Klik door tot de score 500 is. De deegroller verschijnt; klik erop om hem te kopen en controleer of het bijbehorende kostuum met het groene vinkje verschijnt.

> [!TASK]
>
> Voeg een oven toe als nieuwe sprite.
>
> ![De oven van het demoproject.](images/oven.png)
>
> Gebruik je eigen apparatuur, of sla [de oven-sprite](images/oven-sprite.png) op en importeer deze met **Upload sprite**.

> [!TASK]
>
> Verklein of vergroot de oven en sleep hem naast de andere apparatuur. De oven van het demoproject heeft een grootte van 17%.

> [!TASK]
>
> Open het tabblad **Uiterlijken** van de oven. Klik met de rechtermuisknop op het uiterlijk en kies **dupliceren**. Bewaar eerst het originele uiterlijk en daarna het gekopieerde uiterlijk.
>
> Voeg een groen vinkje toe aan het tweede uiterlijk, zodat de speler kan zien wanneer de oven is gekocht.

> [!TASK]
>
> Kopieer de twee scripts van de deegroller naar de oven door elk script in de sprite-lijst naar de oven te slepen. Voeg ook de geluiden `Alert`{:class="block3sound"} en `Tada`{:class="block3sound"} toe.

> [!TASK]
>
> Werk de gekopieerde scripts voor de oven bij. Het kost 3000 en voegt `18`{:class="block3variables"} toe aan `pizza's per klik`{:class="block3variables"}.
>
> <p align="center"><img src="images/oven.png" alt="Oven sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when I receive [start v]
> set drag mode [niet sleepbaar v]
> switch costume to (oven v)
> hide
> wait until <(pizza's) > (2999)>
> show
> start sound (Alert v)
> say [Nieuwe apparatuur ontgrendeld!] for (2) seconds
> ```
>
> ```blocks3
> when this sprite clicked
> if <<(costume [nummer v]) = (1)> and <(pizza's) > (2999)>> then
> start sound (Tada v)
> change [pizza's v] by (-3000)
> change [pizza's per klik v] by (18)
> next costume
> end
> ```

Klik door tot de score 3000 is. Koop de oven en controleer of het groene vinkje-uiterlijk verschijnt. Met alle drie de apparaten is elke klik 24 punten waard.

> [!TASK]
>
> Om te winnen, moet een speler alle upgrades zien te bemachtigen. Werk de `wacht tot`{:class="block3control"} bij van je belangrijkste klikker sprite, zodat de speler een hoge score **en** alle apparatuur nodig heeft (in het demo-project, alle drie samen maken `pizza's per klik`{:class="block3variables"} gelijk aan `24`{:class="block3variables"}).
>
> <p align="center"><img src="images/pizza.png" alt="Pizza sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when I receive [start v]
> +wait until <<(pizza's) > (10000)> and <(pizzas per click) = (24)>>
> start sound (Win v)
> say [Je hebt gewonnen!] for (2) seconds
> stop [alle v]
> ```

Koop alle drie de apparaten. Het winstbericht verschijnt nu pas als het demoproject volledig is ingericht.
