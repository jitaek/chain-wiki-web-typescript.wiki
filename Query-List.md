Implement via Firebase Functions and perform queries server side instead of client side
https://firebase.google.com/docs/functions/callable
### Home
* Reward  
`where('isReward', '>=', 0)`
* Festival  
`where('isFestival', '>=', 0)`
* Recent  
`orderBy('uid', 'desc'). endAt(30)`
* Legend  
`where('isLegend', '==', true)`
* Abyssal  
`where('isAbyssal', '==', true)`


### Ability
`where('abilityCategories', 'array-contains', 'ability')`
```
document('arcana/{arcanaID}').onWrite((change, context) => {
      // Read abilityDesc1, abilityDesc2, abilityDesc3.
      // Switch on ability categories
      // Update arcana/abilityCategories array with matching abilities
});
```


### Tavern
`where('tavern', 'array-contains', 'tavernName')`


### Related Arcana
`where('nameKR', '==', 'nameKR')`