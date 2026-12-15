## Animeer de autoclickers

Geef je helpers een kleine pulsering, zodat het lijkt alsof hard aan het werk zijn.

> [!TASK]
>
> Voeg dit script toe aan je eerste helper. Het laat de sprite een beetje groeien en krimpen, steeds opnieuw. `maak grootte`{:class="block3looks"} begint elk spel op de normale grootte van de helper, dus het stoppen midden in een beweging kan hem niet groter maken. Gebruik de grootte van je helper: de chef-kok van het demoproject heeft een grootte van 30%.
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
> Voeg hetzelfde script toe aan je andere helper door het naar die helper te slepen in de sprite-lijst. Als die helper een andere grootte heeft, verander dan het getal in `maak grootte`{:class="block3looks"}.

Klik op de groene vlag. Elke helper moet in totaal met 10 groeien, met 10 krimpen en terugkeren naar zijn oorspronkelijke grootte voordat de volgende pulsering wordt gegeven. Laat het spel draaien en controleer of de helpers blijven pulseren terwijl de score elke seconde blijft stijgen. Stop het spel midden in een beweging en start het opnieuw: de helpers zouden dan weer hun normale grootte moeten hebben.

> [!TIP]
>
> Kleine animaties die een spel levendiger maken zonder de regels te veranderen, maken deel uit van **spelgevoel**, ook wel **juice** genoemd.

> [!SAVE]

***
Dit project werd vertaald door vrijwilligers:

Iny van Beuningen

Robert-Jan Kempenaar

Dankzij vrijwilligers kunnen we mensen over de hele wereld de kans geven om in hun eigen taal te leren. Jij kunt ons helpen meer mensen te bereiken door vrijwillig te starten met vertalen - meer informatie op [rpf.io/translate](https://rpf.io/translate).
