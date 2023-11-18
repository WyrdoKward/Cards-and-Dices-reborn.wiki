# Dés
* lancer en 3D (comme Slice and Dice)
* Dans une zone prévue à cet effet => Panel en popup qui pause le jeu durant le lancer  
    [Unity Panel Manager - Panels & Popups the RIGHT WAY! (Unity 2021)](https://www.youtube.com/watch?v=texonivDsy0)
* Pauser le temps IG pendant le lancer de dés
    * Evite de faire perdre du temps supplémentaire aux joueurs après un timer.
    * Permet de gérer successivement plusieurs timers qui finissent proche en faisant 1 pause-dés à la fois
    * /!\ Dans les Update() vérifier que y'a pas plusieurs timers qui finissent dans la même frame, et bien les faire les successivement

# Cartes
## Aspect général ##
* Design de carte assez vivant : https://merly23.itch.io/fantasy-characters-sprites-game-cards-pack
![image](https://github.com/WyrdoKward/Project-Cards-and-Dices/assets/42283252/c3a58653-906c-42c1-93f7-6fbd426a49cd)

* Cartes carrés permettent d'utiliser + facilement une grid pour gérer les placements.  
A partir de là on peut même imaginer de la génération de terrain qui influe sur le positionnement des cartes. Element interessant si les simples cartes avec timer sont trop ennuyeuses. Attention, change beaucoup le scope !

## Emplacements de dés pour F/I
* nb variables selon les cartes
* Peut être augmenté via Rituels/Crafts/Objets ou autre
* 1 emplacement spécifique à un type de D, ou peut-on mettre n'importe quel D dedans ? (à 1ere vue, privilégier la 2e solution)
* Est ce que les T ont aussi des emplacement de dés visibles ? (permet d'anticiper les probas, altérable via divers mécanismes...)