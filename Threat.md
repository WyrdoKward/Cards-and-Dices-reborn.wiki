# Fonctionnel
Pas forcément un "monstre" mais peut représenter une menace + abstraite (météo, maladie, malédiction...).
Possède son propre timer, qui déclenche une action à la fin (Combat, Consommation d'une ressource, blessure d'un follower, spawn d'une autre menace...).
Un follower (ou autre -invocation...) peut snapper sur la menace avant la fin du temps imparti pour tenter de la neutraliser.

A la fin de son timer, peut disparaître après avoir causaé son méfait, ou bien réinitialiser le timer et recommencer jusqu'à ce que la menace soit gérée.

## Attributs
* Durée du timer
* Action lors son exécution non gérée : `ExecuteThreat`
* Au moins un D à lancer si gérée
* Une "puissance" : notion un peu générique qui peut représenter des PV ou autre selon la T. Fourni un vecteur à réduire à 0 sur lequel agissent les D des F pour la gérer 

## Cycle de vie
* Spawn d'une T: déclenchement de son timer
* Aucune action du joueur avant la fin du timer : `ExecuteThreat()`, puis terminé
* Si Snap d'un ou plusieurs F/I : 
    * Changement de couleur du timer (ou autre retour UI pour indiquer que le statut de la T a changé)
    * Coté UI, voir si on matérialise le "combat" dans une dimension à part pour mettre face à face la T et les F/I
    * Coté technique : StateMachine "InEncounter"
    * Déterminer le ou les D du F à lancer
    * F lance ses dés et chacun démarre son timer
    * En parallèle T lance son D pour se défendre
    * En est maintenant dans une boucle : 
        * Quand un timer de D de F ou de la T expire, on applique le résultat du D (indépendamment des autres D en cours)
        * Ce D est relancé, timer reset
        * (option) Un F peut être retiré du combat tout moment selon les cas si la T le permet (+ pénalité ?)
        * Jusqu'à ce que : 
            * La puissance de la T soit à 0 (victoire)
            * Il n'y a plus de F dans l'encounter (car le joueur les as retirés ou bien ils ont été tués/ejectés/... par la T) => La T repasse en mode non-gérée : son D reste si un F arrive par la suite, son timer n'est pas modifié et `ExecuteThreat()` sera activé

Ainsi, tant qu'il y a des F/I pour gérer la T, celle ci ne peut pas s'exécuter, ce sont eux qui y font face.

***
LA SUITE EST P-Ê OBSOLETE

# Technique
## Fin du timer
* Si gérée : Test si Failure ou Success via `ThreatOutcomeSO._thisCard.AttemptToResolve()`
  * réussite : neutralisation de la menace
  * échec : conséquence négative propre à cette menace sur le follower ou autre
> Voir pour déplacer `AttemptToResolve()` directement dans le ThreatOutcomeSO
* Si menace laissée seule : `ThreatOutcomeSO.ConcreteExecuteThreat()` (+ hooks)

## Attributs pour le Scriptable Object : 
### BaseCardSO 
* `name`
* `description`
* `artwork`
* `BgColor`
* `thisCardGameObject` : Référence au GO pour praticité
* `isUnique`

### ThreatCardSO (Hérite de BaseCardSO)

* `threatTime `: Temps imparti avant que la menace fasse effet
* `Outcomes` : L'objet `ThreatOutcomeSO `qui implémentes les évènements à la fin du timer

### ThreatOutcomeSO (Référencé dans ThreatCardSO par composition)

* `CardSO` : référence au ThreatCardSO pour accéder facilement à ses membres
* `isLoop `: true si le timer doit recommencer tant qu'elle n'est pas neutralisée

Implémente la gestion des outcomes via le DP Strategy, afin de fournir une trame à chacune de ses implémentation concrète (xxxOutcomeSO)

