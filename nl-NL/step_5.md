## Autoclickers toevoegen

Voeg een helper toe die elke seconde pizza's maakt, zelfs als de speler stopt met klikken. De speler kan hetzelfde type helper meerdere keren inhuren, en elke helper voegt één pizza per seconde toe.

> [!TASK]
>
> Voeg een helper sprite toe. Kies een personage of machine die eruitziet alsof hij automatisch zou kunnen werken. Het demo-project maakt gebruik van een chef-kok.
>
> <img src="images/chef.png" alt="The demo project's chef helper." width="300" height="300" style="object-fit: contain;">
>
> Gebruik je eigen helper, of sla [de chef-sprite](images/chef-sprite.png) op en importeer deze met **Upload sprite**.

> [!TASK]
>
> Selecteer de helper en gebruik het **Grootte** vak onder het Speelveld om deze passend te maken. De chef-kok van het demoproject heeft een grootte van 30%.
>
> Sleep deze naar een leeg deel van het Speelveld waar de score of apparatuur niet bedekt wordt. Het demo-project zet de chef aan de rechterkant.

> [!TASK]
>
> Voeg het `Clang`{:class="block3sound"} geluid toe aan de helper sprite.

> [!TASK]
>
> Maak een variabele genaamd `chef-koks`{:class="block3variables"}. Deze slaat op hoeveel chef-koks de speler heeft ingehuurd.

> [!TASK]
>
> Maak een variabele met de naam `chef-kok prijs`{:class="block3variables"}. Het bewaart hoeveel pizza's de volgende chef-kok kost.

> [!TASK]
>
> Maak een variabele aan met de naam `pizza's per seconde`{:class="block3variables"}. Deze laat zien hoeveel pizza's alle helpers per seconde maken.

> [!TASK]
>
> Klik op **Speelveld** en geef beginwaarden aan de helper variabelen wanneer op groene vlag wordt geklikt.
>
> De eerste helper kost 50, dus de snijder wordt nog steeds als eerste ontgrendeld bij 25.
>
> ![Het Speelveld selecteren, rechts van de sprite lijst.](images/select-stage.png)
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set [pizza's v] to (0)
> set [pizza's per klik v] to (1)
> +set [chef-koks v] to (0)
> +set [chef-kok prijs v] to (50)
> +set [pizza's per seconde v] to (0)
> broadcast (start v)
> ```

Klik op de groene vlag. De nieuwe uitlezingen zouden `chef-koks`{:class="block3variables"} als 0, `chef-kok prijs`{:class="block3variables"} als 50 en `pizza's per seconde`{:class="block3variables"} als 0 moeten weergeven.

> [!TASK]
>
> Start het aankoopscript op de helper sprite. Door op de helper te klikken, betaal je de huidige prijs en huur je één helper in.
>
> Het `verander`{:class="block3variables"} blok heeft een negatief getal nodig om pizza's te kunnen uitgeven. `0 - chef-kok prijs`{:class="block3operators"} verandert de prijs in dat negatieve getal.
>
> <p align="center"><img src="images/chef.png" alt="Chef sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> start sound (Clang v)
> change [pizza's v] by ((0) - (chef-kok prijs))
> change [chef-koks v] by (1)
> ```

> [!TASK]
>
> Voeg een blok toe waardoor de volgende helper ongeveer 15% meer kost.
>
> Vermenigvuldigen met `1.15`{:class="block3operators"} voegt 15% toe aan de oude prijs. `afgerond`{:class="block3operators"} zorgt ervoor dat de nieuwe prijs een geheel getal blijft.
>
> ```blocks3
> when this sprite clicked
> start sound (Clang v)
> change [pizza's v] by ((0) - (chef price))
> change [chef-koks v] by (1)
> +set [chef-kok prijs v] to (round ((chef-kok prijs) * (1.15)))
> ```

De eerste helper kost 50 pizza's. Na aankoop moet `chef-koks`{:class="block3variables"} 1 zijn en `chef-kok prijs`{:class="block3variables"} 57.

> [!TIP]
>
> Een **progressie curve** bepaalt hoe snel een spel moeilijker, sneller of duurder wordt naarmate de speler beter wordt.

> [!TASK]
>
> Laat de helper alleen verschijnen als de speler de huidige prijs kan betalen.
>
> Scratch heeft geen `groter dan of gelijk aan`{:class="block3operators"} blok. Omdat de score gehele getallen gebruikt, controleert `pizza's > chefkok-prijs - 1`{:class="block3operators"} hetzelfde.
>
> <p align="center"><img src="images/chef.png" alt="Chef sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set drag mode [niet sleepbaar v]
> hide
> forever
> if <(pizza's) > ((chef-kok prijs) - (1))> then
> show
> else
> hide
> end
> end
> ```

Klik op de groene vlag en vervolgens op de hoofdsprite. De helper moet tot 49 pizza's verborgen blijven en tevoorschijn komen wanneer de score 50 bereikt.

> [!TASK]
>
> Klik op het **Speelveld**. In `Mijn blokken`{:class="block3custom"}, klik je op **Maak een blok**, noem het `bijwerken pizza's per seconde`{:class="block3custom"}, en bouw de definitie.
>
> Elke chef-kok maakt één pizza per seconde, dus de snelheid is gelijk aan het getal dat is opgeslagen in `chef-koks`{:class="block3variables"}.
>
> ![Het Speelveld selecteren, rechts van de sprite lijst.](images/select-stage.png)
>
> ![De knop 'Maak een blok' in het Mijn Blokken menu.](images/make-a-block.png)
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> define bijwerken pizza's per seconde
> set [pizza's per seconde v] to (chef-koks)
> ```

> [!TIP]
>
> In veel programmeertalen wordt een herbruikbaar stuk code zoals dit een **functie** genoemd.

> [!TASK]
>
> Voeg een script toe dat het nieuwe blok uitvoert telkens wanneer een helper vraagt om de snelheid bij te werken.
>
> In het `wanneer ik signaal ontvang`{:class="block3events"} blok open je het berichtmenu, kies **Nieuw bericht**, en noem het `bijwerken`{:class="block3events"}.
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> when I receive (bijwerken v)
> bijwerken pizza's per seconde :: custom
> ```

> [!TASK]
>
> Verstuur de opdracht `bijwerken`{:class="block3events"} aan het einde van het aankoopscript, zodat het Speelveld de prijs na elke aankoop opnieuw berekent.
>
> <p align="center"><img src="images/chef.png" alt="Chef sprite icon." width="96" height="96" style="object-fit: contain;"></p>
>
> ```blocks3
> when this sprite clicked
> start sound (Clang v)
> change [pizza's v] by ((0) - (chef-kok prijs))
> change [chef-koks v] by (1)
> set [chef-kok prijs v] to (round ((chef-kok prijs) * (1.15)))
> +broadcast (bijwerken v)
> ```

> [!TASK]
>
> Voltooi het script voor de groene vlag met de klok van het spel. Vervang `stel pizza's per seconde in op 0`{:class="block3variables"} door jouw `bijwerken pizza's per seconde`{:class="block3custom"} blok. Voeg dan na `zend signaal (start)`{:class="block3events"} een `herhaal`{:class="block3control"} lus toe die het huidige `pizza's per seconde`{:class="block3variables"} tarief elke seconde aan de score toevoegt.
>
> <p align="center"><img src="images/stage.png" alt="Stage icon." width="82" height="108" style="object-fit: contain;"></p>
>
> ```blocks3
> when green flag clicked
> set [pizza's v] to (0)
> set [pizza's per klik v] to (1)
> set [chef-koks v] to (0)
> set [chef-kok prijs v] to (50)
> +bijwerken pizza's per seconde :: custom
> broadcast (start v)
> +forever
> wait (1) seconds
> change [pizza's v] by (pizza's per seconde)
> end
> ```

> [!TIP]
>
> Een regelmatig terugkerend moment waarop een spel zijn cijfers bijwerkt, wordt een **tick** genoemd. Deze clicker heeft elke seconde één tick.

Klik op de groene vlag, verdien 50 pizza's en koop één helper. Controleer of `chef-koks`{:class="block3variables"} 1 wordt en `pizza's per seconde`{:class="block3variables"} 1 wordt en stop dan met klikken. De score moet elke seconde met één punt stijgen.

De helper kan meerdere keren worden aangekocht. Wanneer de score de nieuwe prijs bereikt, verschijnt dezelfde sprite opnieuw, zodat de speler een nieuwe helper kan inhuren.
