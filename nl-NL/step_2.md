## Maak de clicker

Voeg iets toe om op te klikken en een score die omhoog gaat wanneer je erop klikt.

> [!TASK]
>
> Open een [nieuw Scratch-project](https://scratch.mit.edu/projects/editor/){:target="_blank"} in een nieuw tabblad.

> [!TASK]
>
> Verwijder de kat-sprite door op prullenbaksymbool te klikken.
>
> ![Een sprite verwijderen met het prullenbakpictogram.](images/delete-sprite.png)

> [!TASK]
>
> Voeg je eigen sprite toe met **Kies een sprite** (bibliotheek, **Upload sprite** of **Teken**).
>
> ![De knop 'Kies een sprite' rechtsonder in de Scratch-editor.](images/sprite-choose.png)
>
> Kies één duidelijk object waarop spelers vaak kunnen klikken, zoals eten, een schat, een mascotte, een bal of iets dat je zelf hebt getekend. Het demo-project gebruikt een pizza.
>
> Gebruik je eigen sprite, of sla [de pizzasprite](images/pizza-sprite.png) op en importeer deze met **Upload sprite**.
>
> ![De pizza-sprite van het demoproject.](images/pizza.png)

> [!TASK]
>
> Maak een score variabele en geef deze een logische meervoudsnaam, zoals `pizza's`{:class="block3variables"}, `munten`{:class="block3variables"}, `doelpunten`{:class="block3variables"}, of `sterren`{:class="block3variables"}. Vink deze aan zodat de speler zijn score kan zien.
>
> De demoblokken gebruiken `pizza's`{:class="block3variables"}. Als je een andere naam kiest, gebruik dan jouw variabele overal waar je `pizza's`{:class="block3variables"} ziet.
>
> ![De knop 'Maak een variabele' in het menu 'Variabelen'.](images/make-a-variable.png)
>
> ![Een aangevinkt selectievakje voor een variabele dat de waarde op het speelveld weergeeft.](images/variable-checkbox.png)

> [!TASK]
>
> Maak je sprite klikbaar zodat elke klik je scorevariabele verhoogt.
>
> <p align="center"><img src="images/pizza.png" alt="Pizza sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> change [pizza's v] by (1)
> ```

Klik op je sprite. Je scorevariabele gaat omhoog.

> [!TASK]
>
> Voeg een geluid toe, zodat een klik leuk klinkt. Open het tabblad **Geluiden**, klik op het luidsprekerpictogram en kies een kort geluid.
>
> ![Het tabblad Geluiden linksboven in de editor.](images/sounds_tab.png)
>
> Voeg het toe aan de bovenkant van je script. Gebruik in dit project `start geluid`{:class="block3sound"}, en niet `start geluid en wacht`{:class="block3sound"}, zodat het geluid start zonder de rest van het programma te blokkeren.
>
> ```blocks3
> when this sprite clicked
> +start sound (Tennis Hit v)
> change [pizza's v] by (1)
> ```

> [!TIP]
>
> Code die iets begint en vervolgens blijft doorgaan heet **niet-blokkerend** omdat het de rest van het programma niet pauzeert.

> [!TASK]
>
> Laat de sprite stuiteren door de grootte ervan te veranderen wanneer erop geklikt wordt.
>
> <p align="center"><img src="images/pizza.png" alt="Pizza sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> start sound (Tennis Hit v)
> change [pizza's v] by (1)
> +change size by (10)
> +wait (0.05) seconds
> +change size by (-10)
> ```

> [!TIP]
>
> **Visuele feedback** laat de speler zien dat een actie is gelukt. Door het stuiteren voelt elke klik echt aan, zelfs voordat de speler de score controleert.

> [!TASK]
>
> Begin een nieuw script. Wanneer op groene vlag wordt geklikt moet de sprite de eigenschap `niet sleepbaar` krijgen, zodat de speler erop klikt in plaats van hem per ongeluk over het speelveld te slepen.
>
> <p align="center"><img src="images/pizza.png" alt="Pizza sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set drag mode [niet sleepbaar v]
> ```

> [!TASK]
>
> Klik op het **Speelveld** en reset de score bij de groene vlag. Vervolgens `zend signaal (start)`{:class="block3events"}, zodat andere scripts weten dat de score is gereset. In het `zend signaal`{:class="block3events"} blok, open het berichtmenu, kies **Nieuw bericht**, en noem het `start`{:class="block3events"}.
>
> ![Het speelveld selecteren, rechts van de sprite lijst.](images/select-stage.png)
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set [pizza's v] to (0)
> broadcast (start v)
> ```

> [!TASK]
>
> Voeg het `Win`{:class="block3sound"} geluid toe aan je clicker-sprite.

> [!TASK]
>
> Voeg de **winvoorwaarde** toe als een nieuw script dat wordt uitgevoerd wanneer de sprite het signaal `start`{:class="block3events"} ontvangt. Deze wacht tot de score hoog genoeg is en viert dan de winst.
>
> <p align="center"><img src="images/pizza.png" alt="Pizza sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when I receive [start v]
> wait until <(pizza's) > (10000)>
> start sound (Win v)
> say [Je hebt gewonnen!] for (2) seconds
> stop [alle v]
> ```

> [!TIP]
>
> Een **winstvoorwaarde** is de regel die bepaalt wanneer een speler een spel heeft voltooid of gewonnen.

> [!TASK]
>
> **Test:** Klik op de groene vlag. Je score zou bij 0 moeten beginnen en oplopen bij elke klik.
