# Dans Visual Studio
### Entité
* Créé l'entité "xxx" dans `Assets.Sources.Entities` et hériter de `Card`
* Implémenter `ComputeSpecificSliderColor()`, `GetName()`, `GetCardSO()`, `TriggerActionsOnSnap()`

### Scriptable Object
* Créer le CardSO "xxxCardSO" dans `Assets.Sources.ScriptableObjects.Cards`
* Mettre à jour la décoration `CreateAssetMenu`
* Impplémenter `color`, `InitializedCardWithScriptableObject()`

### Les comportements spécifiques aux différents "xxx" qui vont exister
* Actuellement dans `Assets.Sources.ScriptableObjects.Actions`, mais voir pour les déplacer
>  [WIP] * Créer un "AbcXxxOutcomesSO" (ou utiliser "Actions" au lieu de "Outcomes" ? )
* Implementer les méthodes et comportements spécifiques



# Dans Unity
## Créer une instance du Scriptable Object
* Dans `Assets/Data/Cards` Créer un dossier propre à l'entité
* Puis Clic Droit => Create => Card => "xxx" & renseigner les champs dans l'inspecteur
* Clic Droit => Create => Card => "Outcomes/Actions" pour instancier le SO des comportements spécfiques d'un "xxx".
>  [WIP] * Référencer ce "AbcXxxOutcomesSO" dans le "xxx" qu'on vient de créer et remplir via l'inspecteur.

![image](https://user-images.githubusercontent.com/42283252/215985843-e35c0e61-914b-4d5b-a904-8717030d9469.png)
