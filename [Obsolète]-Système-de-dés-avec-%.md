# Les Dés des cartes
Un lieu a un dé constitué de 6 faces, chacune correspondant à une liste de loot.
La face obtenue détermine parmi quelle liste de loot la nouvelle carte sera spawned.

## Exemple de Lieu : Forest
> ## Faces du dé 
> `R,R,R,T,P,x`
>
> _Le `x` indique un échec ?_
> ## Listes de loot
> * Ressources 
>     * Stone 80%
>     * Diamond 100%
> * Enemies  
>     * Rat, 50%
>     * Thief, 100%
> * PNJ 
>     * Merchand, 60%
>     * Informateur, 90%
>     * Gérard (Unique, => F ), 100%


Le follower qui explore le lieu a aussi son dé à 6 faces numériques : `1,2,3,4,5,6`. _On peut imaginer des objets ou autres modificateurs qui changeraient ces valeurs de base._

Dans la liste de loot du dé, chaque item doit correspondre à un range en % croissant pour que pour toutes les valeurs du follower soient couvertes. 

# Lancer les dés des 2 cartes

Lors de l'exploration, on lance les 2 dés pour connaitre le type de loot (dé du Lieu), et la qualité (dé du Follower).

* _**Attention ne pas oublier que ces valeurs peuvent évoluer, il n'aura pas forcément toujours toutes les valeurs 1-6 consécutives.**_
    * Problème contourné en ajoutant des % aux loot du lieu. On calcul le résultat en faisant `Resultat F/Face max F`.
    * Penser à bien ordonner les valeurs des % dans le L pour que ça ai du sens que grande valeur de F = meilleur loot. (Ex : On ne met pas le diamond sur 0-10%, ca voudrait dire que c'est une faible valeur de dé qui permettrait de l'obtenir)
    * Voir si on arrondi au sup ou à l'inf, pour pas avoir d'items impossibles à avoir
    * Attention aux résultats aussi si un dé n'a plus un comme minimum !
        * ex : un dé F `3,3,4,5,8` aura comme résultats possibles 37,5%, 50%, 62,5% et 100%.
        * Donc un loot dans un range 0->20% par exemple ne pourra jamais être obtenu avec ce système de calcul.

# Après le lancer

* [ ] Comment évolue la liste de loot et les % après le retrait d'un PNJ unique ? Sachant que si en plus il est épéhmère, il doit revenir dans la liste de loot après sa disparition.

# Points d'attention de ce système
* Adapté à l'exploration F => L, mais quid des autres interactions ? (F => T, F => Exp, F => Rituel/craft...)
* Le système doit être compatible si on rajoute des dés à l'un des 2 (Ex : si on ajoute un D à un lieu pour ouvrir de nouvelles possibilités ?)