# Fonctionnel
Pas forcément un "monstre" mais peut représenter une menace + abstraite (météo, maladie, malédiction...).
Possède son propre timer, qui déclenche une action à la fin (Combat, Consommation d'une ressource, blessure d'un follower, spawn d'une autre menace...).
Un follower (ou autre -invocation...) peut snapper sur la menace avant la fin du temps imparti pour tenter de la neutraliser.

A la fin de son timer, peut disparaître après avoir causaé son méfait, ou bien réinitialiser le timer et recommencer jusqu'à ce que la menace soit gérée.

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