### Home
* Reward  
`where('isReward', '>=', 0)`
* Festival  
`where('isFestival', '>=', 0)`
* Recent  
`orderBy('uid', 'desc'). endAt(30)`
* Legend  
`where('tavern', 'array-contains', '레전드')`
* Abyssal  
`where('tavern', 'array-contains', '심연')`