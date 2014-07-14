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
int | self, baseInt
dex | self, baseDex
con | self, baseCon
wis | self, baseWis
agi | self, baseAgi
str | self, baseStr
luck | self, baseLuck
sentimentality | self, baseSentimentality
piety | self, basePiety
ice | self, baseIce
fire | self, baseFire
water | self, baseWater
earth | self, baseEarth
thunder | self, baseThunder
icePercent | self, baseIcePercent
firePercent | self, baseFirePercent
waterPercent | self, waterPercent
earthPercent | self, earthPercent
thunderPercent | self, thunderPercent
```