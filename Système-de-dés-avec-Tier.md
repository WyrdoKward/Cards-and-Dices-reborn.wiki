# Problématiques
Doit-on toujours utiliser le même dé pour un meme type d'interaction ?  
Ex : gestion d'une Threat : forcément un déde combat `x,!,*,*,*,*` (voir plus bas), ou bien certaines threats nécessitent d'autres compétences pour être gérées ?

# Les Dés des cartes
Un lieu a un dé constitué de 6 faces, chacune correspondant à une liste de loot.  
Chaque objet dans la liste doit correspondre à un Tier.  
La face obtenue détermine parmi quelle liste de loot la nouvelle carte sera spawned.

## Exemple de Lieu : Forest
> ## Faces du dé 
> `R,R,R,T,P,x`
>
> _Le `x` indique un échec ?_
> ## Listes de loot
> * Ressources (R)
>     * Stone T1
>     * Wood T1
>     * Diamond T4
> * Threats (T)
>     * Rat, T1
>     * Thief, T3
> * PNJ (P)
>     * Merchand, T1
>     * Informateur, T2
>     * Gérard (Unique, => F ), T3


Le follower qui explore le lieu a aussi son dé à 6 faces numériques, chaque valeur correspondant à un Tier.  
Au début du jeu, seuls les Tiers bas sont accessibles.  
Ex de dé de début de jeu  : `1,1,1,1,1,2`. _On peut imaginer des objets ou autres modificateurs qui changeraient ces valeurs de base._

* Le résultat des 2 dés donne la liste et l'item à spawn.
* Il peut y avoir plusieurs objets de même Tier dans la liste, dans ce cas l'objet généré sera choisi au hasard.
    * Ex : un résulat `R1` sur le lieu en exemple donnera au hasard Stone ou Wood
* Si aucun objet correspond au Tier obtenu, on loot l'objet du précédent Tier disponible.
    * Ex : un résulat `T2` sur le lieu en exemple donne la Threat de Tier 1 (Rat)
* Chaque liste doit donc avoir obligatoirement un item de Tier 1. _Ajouter une validation sur ça sur les SO, ou bien un TU qui test tous les SO paramétrés ?_

# Après le lancer

* [ ] Comment évolue la liste de loot et les % après le retrait d'un PNJ unique ? Sachant que si en plus il est épéhmère, il doit revenir dans la liste de loot après sa disparition.

# Compatibilité du système selon les interactions
# F => L
Ok, voir exemple
# F => T
> Trouver une manière de résoudre le combat pour savoir si c'est un SuccesToPrevent ou un FailToPrevent

La Threat a son propre dé aussi.  
Le Follower utilise son dé de combat. (Pour le moment c'est aussi un dé numérique à 6 faces, comme pour l'exploration, voir exemple ci-dessus).
* On compare simplement les valeurs obtenues
* En cas de draw (`-`), exécution de la menace comme si elle n'était pas gérée.
    * On peut imaginer que des objets ou autre attaché au F donnent l'avantage en cas de draw
* Attention il faut de base être toujours sûr d'avoir une possibilité de victoire, et de défaite
    * Faces Réussite (`!`)/Echec (`x`) critique indépendant des valeurs ?
    * Des objets pourrait modifier ces possibilités + tard, par exemple en remplaçant la face echec critique du follower
    * Exemple : 
        * Rat, T : `x,!,1,1,1,2`
        * F : `x,!,1,1,2,3`

| Threat | Follower | Winner |
| ------ | -------- | ------ |
| x | x | - |
| x | * | F |
| * | x | T |
| ! | ! | - |
| ! | * | T |
| * | ! | F |
| 1 | 2 | F |
| 2 | 1 | T |
| 1 | 1 | - |

> Pour rester sur des comparaisons de int dans le code, `x = -100` et `! = 100`

# F => Pnj
> Comment le résultat du Dé de "charisme" influe sur la réponse du Pnj ? Est-ce que ce résultat doit être conditionné ?

# F => Expedition

# F => Rituel/Craft