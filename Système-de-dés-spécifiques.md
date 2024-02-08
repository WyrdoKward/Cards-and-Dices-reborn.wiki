# Généralités

Ce système de dés vise à simplifier et assouplir le système avec tiers.
Selon le type d'actions, il y aura des dés différents, non numérique, mais plutot avec des actions/picto (cf Slice & Dice)

Comment voir les D d'un point de vue de l'histoire ?
* Amélioration technologique (cf les implants cyberpunk)
   * PNJ pour les retirer = comme charcudoc
* Amélioration + magique ?
   * PNJ d'amélioration serait plutôt un shaman/magicien ?


# Evolution

## Slots
Les `F` disposent d'un nb limité de slots pour accueillir un dé.  
Un slot vide peut accueillir un nouveau D.
* `F`(avec slot vide) + `D` => Ajoute un dé au follower
Pour améliorer ou remplacer un dé, il faut d'abord le retirer du `F` via un `O` consommable ou `P` spécifique.  
* `F`(sans slot disponible) + `D` => popup pour choisir quel D existant remplacer
* `F` + `O` (retrait de D) => vide le slot + spawn une carte de `D` correspondant (ou non, selon l'objet, le D peut être perdu)
* `F` + `O` (ajout de slot) => ajoute un slot vide au `F`

Si grâce à de multiples slots, le personnage possède plusieurs dés utilisables lors d'une même action, ils sont tous lancés.  
Ex: 
* `L` + `F`[`D`(chasseur), `D`(Chercheur de trésors)] => On lance les 2 dés pour ce lieu et spawn les 2 résultats.

## Amélioration
Les dés sont améliorables face par face avec des objets.  
Ou bien on peut entièrement remplacer le dé d'un slot d'un `F`.  
La carte du dé retiré peut être stacké avec un `O` qui va lui modifier une face 
* `D` + `O` (face) => Ouvre une popup pour choisir la face qui va être écrasée par la nouvelle.  


# Types de dés
## Exploration

Les dés d'exploration représentent les différentes actions qu'un `F` peut faire sur ce lieu.
* `?` => Spawn n'importe quel élément dispo sur ce lieu
* `R*` => octroie une Ressource présente sur ce lieu de rareté *
* `T*` => spawn une threat de rareté *
* `C*` => Spawn * currencyies
* `X` => Echec, mais affiche une rumeur ou info sur ce lieu pour ne pas frustrer le joueur.

Les dés avec rareté ne sont pas forcément labellisés ainsi sur l'UI.  
* Pour les `R*` => un picto de trésor de + en + gros
* Pour les `T*` => un picto de monstre différent selon l'* etc

Par exemple on peut imaginer les différentes variations du dé d'exploration : 
* Basique `R1,R1,C1,T1,X,X`
* "Chercheur de trésors" `R1,R1,C2,R2,R2,T1`  
* "Chasseur" `R1,T1,T1,T2,T2,?`  
* ...