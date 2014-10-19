Reduction calls are calls that are made by `Character.personalityReduce` and can be present on any `Personality`, `Class`, `Achievement`, or `Spell` and will take effect accordingly. Note, **you should not be calling `personalityReduce` directly. Use `Character.calc.*`!**

The evaluation order is always: `player.profession`, `player.personalities` (in no specific order), `player.spellsAffectedBy`, followed by `player.achievements` - meaning classes are the highest priority and can cancel anything out if they so choose to. Primarily this could be useful when determining item value, for example, a Mage doesn't really need Dex or Agi, but they prioritize Int. This means that they could value items only by Int (although it would be very unfair to do so!). This also means upon changing classes, values will change wildly, as will equipment. This is not necessarily a bad thing.

## Reductions
Here is a list of the existing reduction calls that can be used and the arguments they receive:

Function | Arguments
-------- | ---------
dodge | self, baseDodgeValue
beatDodge | self, baseBeatDodgeValue
hit | self, baseHitValue
beatHit | self, baseBeatHitValue
damage | self, baseDamageValue
minDamage | self, baseMinDamageValue
damageReduction | self, baseDamageReduction
damageMultiplier | self, baseDamageMultiplier
criticalChance | self, baseCriticalChance
physicalAttackChance | self, basePhysicalAttackChance
hp | self, baseHp
mp |self, baseMp
combatEndXpGain | self, opposingParty, baseCombatEndXpGain
combatEndXpLoss | self, baseCombatEndXpLoss
itemFindRange | self, baseItemFindRange
itemFindRangeMultiplier | self, baseItemFindRangeMultiplier
itemScore | self, itemFound, baseItemScore
totalItemScore | none
itemReplaceChancePercent | self, baseItemReplaceChancePercent
eventFumble | chanceOfEventFumbling
eventModifier | self, eventChosen, baseEventModifier
skillCrit | self, spellBeingCast, baseSkillCrit
itemSellMultiplier | self, itemBeingSold, baseItemSellMultiplier
partyScore | self, basePartyScore
damageTaken | self, attacker, damage, skillType, skillUsed, statType
cantAct | self, baseCantAct
cantActMessages | self, baseCantActMessages
luckBonus | self, baseLuckBonus
fleePercent | self, baseFleePercent
partyLeavePercent | self, basePartyLeavePercent
classChangePercent | self, potentialClass, baseClassChangePercent
alignment | self, baseAlignmentScore
physicalAttackTargets | self, allEnemies, allCombatMembers
magicalAttackTargets | self, allEnemies, allCombatMembers

## Stats
Each of the following stats has both a reduction call, and a reductionPercent (both accepting the arguments `self, stat` or `self, statPercent` respectively) call:
* str
* int
* dex
* wis
* agi
* con
* luck
* ice
* fire
* water
* earth
* thunder
* holy
* energy
* heal
* gold
* xp
* sentimentality
* piety

## Item Effects
Each of the item effects also has an associated reduction. In some cases they will return the number, in other cases, it will return `true/false`.

Item Effect | Returns
----------- | -------
crit | int
dance | bool
deadeye | int
defense | int
glowing | int
offense | int
power | bool
prone | bool
silver | bool
vorpal | bool