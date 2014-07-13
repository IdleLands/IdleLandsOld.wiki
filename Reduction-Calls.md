Reduction calls are calls that are made by `Character.personalityReduce` and can be present on any `Personality`, `Class`, or `Spell` and will take effect accordingly.

Here is a list of the existing reduction calls that can be used and the arguments they receive:

Function | Arguments
-------- | ---------
dodge | self, baseDodgeValue
beatDodge | self, baseBeatDodgeValue
hit | self, baseHitValue
beatHit | self, baseBeatHitValue
damage | self, baseDamageValue
physicalAttackChance | self, basePhysicalAttackChance
hp | self, baseHp
mp |self, baseMp
special | self, baseSpecial
combatEndXpGain | self, opposingParty, baseCombatEndXpGain
combatEndXpLoss | self, baseCombatEndXpLoss
itemFindRangeMultiplier | self, itemFindRangeMultiplier
```