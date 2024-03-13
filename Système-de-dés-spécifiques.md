# Généralités

Ce système de dés vise à simplifier et assouplir le système avec tiers.
Selon le type d'actions, il y aura des dés différents, non numérique, mais plutot avec des actions/picto (cf Slice & Dice)

Comment voir les D d'un point de vue de l'histoire ?
* Amélioration technologique (cf les implants cyberpunk)
   * PNJ pour les retirer = comme charcudoc
* Amélioration + magique ?
   * PNJ d'amélioration serait plutôt un shaman/magicien ?


# Lancer du dé
* Les dés se lancent dès le début du timer, pour que le joueur puisse voir en avance les résultats qui seront appliqués lorsque le timer atteint 0.
* Selon le type de dés/d'interaction, les dés sont lancés différemment.
## Interaction "simple"
**Exemple** : F => L : Exploration : 
* Snap F sur L
* Le Timer d'explo démarre (durée selon D et L)
* F lance son dé d'explo
* Fin du timer : on lance l'action adéquate selon le résultat

## Interaction "complexe"
**Exemple** : F => T
* T spawn et lance son timer 
* Si rien n'est fait : 
    * Fin du timer : Exécution de la menace (Est ce que l'exécution de la menace nécessite un dé ?? On peut faire une v1 avec toujours la meme action prévisible à la fin du timer. L'aléatoire est seulement pour le combat. )
* Si snap F => T
    * Timer change de couleur pour montrer qu'on est dans une chaîne d'action différente (?)
    * F et T lancent leur dé de "combat" selon la situation
    * Les dés ont leur propre timer et son lancés en boucle (permet de simuler un combat et d'ajouter des F qui combattent la menace ensemble)
        * Le D de la T est résolu à la fin du timer originel de la T
        * Les D des F sont résolus à la fin de leur propre timer et relancés dans la foulée si la menace est tjs là => Permet des actions + variées en combat.

### Conséquences :
**UX** : Nécessite de faire apparaitre des timers en regard de chaque carte impliquée.
* Créer une sous-zone avec les cartes face à face au lieu de les stacker ? (Stacklands)
![image](https://github.com/WyrdoKward/Cards-and-Dices-reborn/assets/42283252/b991150e-2082-443f-85d8-ac56044d4080)

**Dés** : possèdent un attribut "durée"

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

### Idées de faces

## Physique
### Idées de faces