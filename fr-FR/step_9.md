## Animer les clics automatiques

Donne à tes assistants une légère impulsion pour qu'ils paraissent occupés au travail.

> [!TASK]
>
> Ajoute ce script à ton premier assistant. Il agrandit un peu le sprite, puis le rétrécit, et ce, sans cesse. `mettre la taille à`{:class="block3looks"} démarre chaque partie à la taille normale de l'assistant, afin que l'interruption en plein milieu d'une pulsation ne puisse pas le laisser agrandi. Utilise la taille de ton assistant : le chef du projet de démonstration est de 30 %.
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
> Ajoute le même script à ton autre assistant en le faisant glisser sur lui dans la liste des sprites. Si cet assistant a une taille différente, change le nombre dans `mettre la taille à`{:class="block3looks"}.

Clique sur le drapeau vert. Chaque assistant devrait grandir de 10 au total, rétrécir de 10, puis revenir à sa taille initiale avant la prochaine impulsion. Laisse le jeu tourner et vérifie que les indicateurs continuent de clignoter pendant que le score augmente chaque seconde. Arrête le jeu à mi-impulsion et recommence : les assistants devraient avoir retrouvé leur taille normale.

> [!TIP]
>
> Les petites animations qui rendent un jeu vivant sans modifier ses règles font partie de **sensation de jeu**, parfois appelé **juice** (jus).

> [!SAVE]

***
Ce projet a été traduit par des bénévoles:

Michel Arnols

Jonathan Vannieuwkerke
 
Grâce aux bénévoles, nous pouvons donner aux gens du monde entier la chance d'apprendre dans leur propre langue. Vous pouvez nous aider à atteindre plus de personnes en vous portant volontaire pour la traduction - plus d'informations sur [rpf.io/translate](https://rpf.io/translate).
