Reduction calls are calls that are made by `Character.personalityReduce` and can be present on any `Personality`, `Class`, or `Spell` and will take effect accordingly.

The evaluation order is always: `player.profession`, `player.personalities` (in no specific order), followed by `player.spellsAffectedBy` - meaning classes are the highest priority and can cancel anything out if they so choose to. Primarily this could be useful when determining item value, for example, a Mage doesn't really need Dex or Agi, but they prioritize Int. This means that they could value items only by Int (although it would be very unfair to do so!). This also means upon changing classes, values will change wildly, as will equipment. This is not necessarily a bad thing.

Here is a list of the existing reduction calls that can be used and the arguments they receive:

Function | Arguments
-------- | ---------
dodge | self, baseDodgeValue
beatDodge | self, baseBeatDodgeValue
hit | self, baseHitValue
beatHit | self, baseBeatHitValue
damage | self, baseDamageValue
minDamage | self, baseMinDamageValue
physicalAttackChance | self, basePhysicalAttackChance
hp | self, baseHp
mp |self, baseMp
special | self, baseSpecial
combatEndXpGain | self, opposingParty, baseCombatEndXpGain
combatEndXpLoss | self, baseCombatEndXpLoss
itemFindRangeMultiplier | self, itemFindRangeMultiplier
itemScore | self, itemFound, baseItemScore
itemReplaceChancePercent | self, baseItemReplaceChancePercent
eventModifier | eventPossiblyBeingRun
eventFumble | chanceOfEventFumbling
skillCrit | self, spellBeingCast, baseSkillCrit
itemSellMultiplier | self, itemBeingSold, baseItemSellMultiplier
partyScore | self, basePartyScore
damageTaken | self, attacker, damage, skillType, statType
cantAct | self, baseCantAct
cantActMessages | self, baseCantActMessages
fleePercent | self, baseFleePercent
criticalChance | self, baseCriticalChance
partyLeavePercent | self, basePartyLeavePercent
classChangePercent | self, potentialClass, baseClassChangePercent
gold | self, baseGoldGained
goldPercent | self, baseGoldPercent
xp | self, baseXpGained
xpPercent | self, baseXpPercent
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
intPercent | self, baseIntPercent
dexPercent | self, baseDexPercent
conPercent | self, baseConPercent
wisPercent | self, baseWisPercent
agiPercent | self, baseAgiPercent
strPercent | self, baseStrPercent
luckPercent | self, baseLuckPercent
sentimentalityPercent | self, baseSentimentalityPercent
pietyPercent | self, basePietyPercent
thunder | self, baseThunder
icePercent | self, baseIcePercent
firePercent | self, baseFirePercent
waterPercent | self, waterPercent
earthPercent | self, earthPercent
thunderPercent | self, thunderPercent
```