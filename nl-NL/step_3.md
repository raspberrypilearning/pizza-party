## Voeg het eerste apparaat toe

Voeg apparatuur toe die de speler kan vrijspelen, zodat elke klik meer waarde heeft.

> [!TASK]
>
> Maak een variabele aan met de naam `pizza's per klik`{:class="block3variables"}. Dit is hoeveel één klik toevoegt aan de score van het demoproject.
>
> Als je score variabele niet `pizza's`{:class="block3variables"} is, geef deze variabele dan een overeenkomende naam, zoals `munten per klik`{:class="block3variables"} of `doelpunten per klik`{:class="block3variables"}.

> [!TIP]
>
> Alle veranderende informatie die een spel onthoudt, zoals scores, prijzen en upgrades, wordt de **spelstatus** genoemd.

> [!TASK]
>
> Klik op het **Speelveld** en zet `pizza's per klik`{:class="block3variables"} op `1`{:class="block3variables"} bij de groene vlag, zodat een klik er ten minste één toevoegt.
>
> ![Het speelveld selecteren, rechts van de sprite lijst.](images/select-stage.png)
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set [pizza's v] to (0)
> +set [pizza's per klik v] to (1)
> broadcast (start v)
> ```

> [!TASK]
>
> Laat elke klik op de sprite de variabele te gebruiken in plaats van een vaste `1`{:class="block3variables"}.
>
> <p align="center"><img src="images/pizza.png" alt="Pizza sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> start sound (Tennis Hit v)
> +change [pizza's v] by (pizza's per klik)
> change size by (10)
> wait (0.05) seconds
> change size by (-10)
> ```

Er verandert nog niets, omdat `pizza's per klik`{:class="block3variables"} nog steeds 1 is. De apparatuur zal het vermeerderen.

> [!TASK]
>
> Voeg je eerste apparaat toe als een nieuwe sprite. Kies iets dat eruitziet alsof het elke muisklik zou verbeteren, zoals een gereedschap, machine, power-up of badge. Het demo-project gebruikt een pizzasnijder.
>
> Gebruik je eigen apparatuur, of sla [de snijder-sprite](images/cutter-sprite.png) op en importeer deze met **Upload sprite**.
>
> ![De snijder van het demoproject.](images/cutter.png)

> [!TASK]
>
> Selecteer de apparatuursprite en gebruik het **Grootte**-vak onder het speelveld om deze passend te maken. De snijder van het demoproject heeft een grootte van 30%.
>
> Sleep het naar de onderkant van het speelveld, zodat er ruimte overblijft voor nog twee apparatuursprites ernaast.

> [!TASK]
>
> In het tabblad **Uiterlijken** klik je met de rechtermuisknop op het uiterlijk van het apparaat en kies je **dupliceren**. Houd het originele uiterlijk als eerste en het gekopieerde uiterlijk als tweede.
>
> ![Met de rechtermuisknop op een uiterlijk klikken om het te dupliceren in het tabblad Uiterlijken.](images/duplicate-costume.png)

> [!TASK]
>
> Verander het tweede uiterlijk zodat duidelijk te zien is dat het apparaat is aangeschaft. Het demo-project voegt een groene vinkje toe.
>
> ![Het snijder uiterlijk met een groen vinkje toegevoegd.](images/cutter2.png)

> [!TASK]
>
> Voeg het `Alert`{:class="block3sound"} geluid toe aan je apparatuursprite.

> [!TASK]
>
> Stel de uitrusting in wanneer het `start`{:class="block3events"} ontvangen wordt: maak het niet sleepbaar, verander naar het normale uiterlijk en verberg het.
>
> <p align="center"><img src="images/cutter.png" alt="Cutter sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when I receive [start v]
> set drag mode [niet sleepbaar v]
> switch costume to (snijder v)
> hide
> ```

> [!TASK]
>
> Zorg ervoor dat de apparatuur pas verschijnt wanneer de speler het zich kan veroorloven. Het geluid en de tekstballon vertellen de speler wat er zojuist is verschenen.
>
> De snijder kost 25 van de score variabele, dus verschijnt het wanneer de speler meer dan `24`{:class="block3operators"} heeft. Gebruik hogere getallen om latere apparatuur duurder te maken.
>
> ```blocks3
> when I receive [start v]
> set drag mode [niet sleepbaar v]
> switch costume to (snijder v)
> hide
> +wait until <(pizza's) > (24)>
> +show
> +start sound (Alert v)
> +say [Nieuwe apparatuur ontgrendeld!] for (2) seconds
> ```

> [!TIP]
>
> Een **ontgrendelingsvoorwaarde** is een regel die iets pas beschikbaar maakt nadat de speler voldoende heeft gepresteerd.

> [!TASK]
>
> Voeg het `Tada`{:class="block3sound"} geluid toe aan je apparatuursprite.

> [!TASK]
>
> Maak het koopbaar. Controleer of de snijder nog steeds zijn eerste uiterlijk draagt en dat de speler ten minste 25 pizza's heeft. Trek de prijs af, voeg `1`{:class="block3variables"} toe aan `pizza's per klik`{:class="block3variables"}, verander daarna naar het "gekocht" uiterlijk. Gebruik van `verander`{:class="block3variables"} in plaats van `maak`{:class="block3variables"} laat upgrades in elke volgorde optellen. Het uiterlijk onthoudt dat het is gekocht, dus latere clicks hebben geen effect.
>
> <p align="center"><img src="images/cutter.png" alt="Cutter sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> if <<(costume [nummer v]) = (1)> and <(pizza's) > (24)>> then
> start sound (Tada v)
> change [pizza's v] by (-25)
> change [pizza's per klik v] by (1)
> next costume
> end
> ```

Klik door tot de score 25 is. Koop de snijder en controleer of de score met 25 daalt, het groene vinkje verschijnt en elke klik nu 2 punten waard is. Klik nogmaals op de snijder: de score en het uiterlijk moeten hetzelfde blijven. Start het spel opnieuw op en controleer of je het weer kunt kopen.

> [!TIP]
>
> Spelontwikkelaars bouwen en testen vaak eerst een werkend **prototype**. Het verbeteren van fouten in de snijder voordat je de scripts kopieert zorgt er voor dat je problemen makkelijker opspoort.
