## Voeg een tweede auto-clicker toe

Voeg een tweede, krachtigere helper toe die vijf pizza's per seconde maakt in plaats van één.

> [!TASK]
>
> Voeg nog een helper sprite toe. Het demo-project maakt gebruik van een oma.
>
> ![De oma-helper van het demoproject.](images/granny.png)
>
> Gebruik je eigen helper, of sla [de oma-sprite](images/granny-sprite.png) op en importeer deze met **Upload sprite**.

> [!TASK]
>
> Gebruik het vakje **Grootte** onder het Speelveld om de tweede helper te vergroten of verkleinen en sleep hem vervolgens naar een open positie. In het demoproject is de oma 30% van de normale grootte en bevindt ze zich rechts onder de chef-kok.

> [!TASK]
>
> Kopieer de twee scripts van je eerste helper naar de nieuwe sprite: sleep elk script vanuit het codegebied naar de nieuwe sprite in de spritelijst.
>
> > [!NOPRINT]
> >
> > ![De scripts van de chef-kok helper kopiëren naar de oma helper.](images/copy-helper-scripts.png)

> [!TASK]
>
> Maak een variabele genaamd `oma's`{:class="block3variables"} voor hoeveel tweede helpers de speler heeft aangenomen.

> [!TASK]
>
> Maak een variabele genaamd `oma prijs`{:class="block3variables"} voor hoeveel pizza's de volgende kost.

> [!TASK]
>
> Voeg het `Collect`{:class="block3sound"} geluid toe aan de tweede helper sprite.

> [!TASK]
>
> Klik op het **Speelveld** en voeg beginwaarden voor de nieuwe variabelen toe. De tweede helper begint op 100 pizza's omdat zij vijf keer sneller werkt.
>
> ![Het Speelveld selecteren, rechts van de sprite lijst.](images/select-stage.png)
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set [pizza's v] to (0)
> set [pizza's per klik v] to (1)
> set [chef-koks v] to (0)
> set [chef-kok prijs v] to (50)
> +set [oma's v] to (0)
> +set [oma prijs v] to (100)
> bijwerken pizza's per seconde :: custom
> broadcast (start v)
> forever
> wait (1) seconds
> change [pizza's v] by (pizza's per seconde)
> end
> ```

Klik op de groene vlag. De nieuwe uitlezingen moeten `oma's`{:class="block3variables"} als 0 en `oma prijs`{:class="block3variables"} als 100 tonen.

> [!TASK]
>
> Werk bij de tweede helper het gekopieerde koopscript bij, zodat het het bijbehorende geluid, aantal en de prijs gebruikt.
>
> Het `zend signaal`{:class="block3events"} blok blijft aan het einde staan, omdat de aanschaf van een van beide soorten helpers de pizza-per-seconde-snelheid verandert.
>
> <p align="center"><img src="images/granny.png" alt="Granny sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> start sound (Collect v)
> change [pizza's v] by ((0) - (oma prijs))
> change [oma's v] by (1)
> set [oma prijs v] to (round ((oma prijs) * (1.15)))
> broadcast (bijwerken v)
> ```

> [!TASK]
>
> Werk het gekopieerde groene vlagscript bij, zodat de tweede helper alleen verschijnt wanneer de prijs ervan betaalbaar is.
>
> <p align="center"><img src="images/granny.png" alt="Granny sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set drag mode [niet sleepbaar v]
> hide
> forever
> if <(pizza's) > ((oma prijs) - (1))> then
> show
> else
> hide
> end
> end
> ```

Klik op de groene vlag en bouw je score op. De eerste helper moet verschijnen bij 50 pizza's en de tweede helper bij 100 pizza's.

> [!TASK]
>
> Werk de `wijzig pizza's per seconde`{:class="block3custom"} definitie bij.
>
> Het aantal chef-koks is ook hun bijdrage, want ieder maakt één pizza per seconde. Elke oma maakt er vijf tegelijk, dus vermenigvuldig alleen `oma's`{:class="block3variables"} met `5`{:class="block3operators"}.
>
> ![Het Speelveld selecteren, rechts van de sprite lijst.](images/select-stage.png)
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> define bijwerken pizza's per seconde
> set [pizza's per seconde v] to ((chef-koks) + ((oma's) * (5)))
> ```

> [!TIP]
>
> Het afwegen van kosten en beloningen zodat elke upgrade de moeite waard aanvoelt, wordt **spelbalancering** genoemd.

Koop een eerste helper en een oma. `pizza's per seconde`{:class="block3variables"} moet 6 worden: één van de eerste helper en vijf van oma. Stop met klikken en controleer of de score elke seconde met zes stijgt.

Je hebt nu een complete, eindeloze clicker: klikken, apparatuur en herhaalbare helpers die allemaal samenwerken.

> [!TIP]
>
> Klikken, geld verdienen, upgrades kopen en vervolgens sneller geld verdienen vormen de **kern van het spel**.
