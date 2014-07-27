Events are the driving force behind IdleLands. They can happen in or outside of combat. These can be bound to by a `Class`, `Personality`, or a `Spell`, but take note that any spell effects binding to a duration are removed when battle is exited, and any events bound to by a personality should be removed as well.

Here are the out of combat (OOC) events that are triggered:

Event | Triggered | Arguments
----- | --------- | ---------
xp.gain | when gaining XP | xpGained
xp.lose | when losing XP | xpLost
gold.gain | when gaining gold | goldGained
gold.lose | when losing gold | goldLost
party.join | when joining a party | none
party.leave | when leaving a party | none
level.up | On level up | none
walk | Any time a step is made | none
hit.wall | Any time a wall is walked into | none
fall | Triggered by a map event (when a player "falls" down) | none
teleport | Triggered by a map event (when a player enters a teleporter) | none
ascend | Triggered when going up stairs | none
descend | Triggered when going down stairs | none
yesno | Triggered upon a yesno decision, not currently used | none
on.water | Triggered while walking on water | none
on.fire | Triggered while walking on fire | none
on.ice | Triggered while walking on ice | none
on.swamp | Triggered while walking on swamp | none
on.grass | Triggered while walking on grass | none
on.path | Triggered while walking on path | none
on.force | Triggered while walking on forest | none
trainer.ignore | Triggered when ignoring at trainer | trainerClass
trainer.speak | Triggered when speaking to a class trainer | trainerClass
trainer.isAlready | Triggered when stopping at a trainer with a class you already are | trainerClass
profession.change | Triggered when changing professions | oldProf, newProf
event | Triggered when an event happens | eventThatHappens
event.blessXp | Triggered when blessXp event happens | {xp, xpr, xpp}
event.forsakeXp | Triggered when forsakeXp event happens | {xp, xpr, xpp}
event.blessGold | Triggered when blessGold event happens | {gold, goldr}
event.forsakeGold | Triggered when forsakeGold event happens | {gold, goldr}
event.blessItem | Triggered when blessItem event happens | item, itemBoost
event.forsakeItem | Triggered when forsakeItem event happens | item, itemBoost
event.findItem | Triggered when findItem happens and player keeps the item | item
event.sellItem | Triggered when findItem happens and player sells the item | item, value
event.enchant | Triggered when enchant event happens | item, enchantLevel
event.flipStat | Triggered when flipStat event happens | item, stat

Here are the in-combat events that are triggered:

Event | Triggered | Arguments
----- | --------- | ---------
self.kill | when self kills target | defender
ally.kill | when ally kills target | attacker, defender
enemy.kill | when any non-team entity kills target | attacker, defender
self.killed | when self dies | attacker
ally.killed | when ally dies | defender, attacker
enemy.killed | when any non-team entity dies | defender, attacker
self.target | when self attacks target | defender
ally.target | when ally attacks target | attacker, defender
enemy.target | when any non-team entity attacks target | attacker, defender
self.targeted | when self attacks target | defender
ally.targeted | when ally attacks target | attacker, defender
enemy.targeted | when any non-team entity attacks target | attacker, defender
self.miss | when self misses target | defender
ally.miss | when ally misses target | attacker, defender
enemy.miss | when any non-team entity misses target | attacker, defender
self.missed | when self is missed | defender
ally.missed | when ally is missed | attacker, defender
enemy.missed | when any non-team entity is missed | attacker, defender
self.deflect | when self deflects an attack | defender
ally.deflect | when ally deflects an attack | attacker, defender
enemy.deflect | when any non-team entity deflects an attack | attacker, defender
self.deflected | when self attack is deflected | defender
ally.deflected | when ally attack is deflected | attacker, defender
enemy.deflected | when any non-team entity attack is deflected | attacker, defender
self.damage | when self damages target | defender, {type, damage}
ally.damage | when ally damages target | attacker, defender, {type, damage}
enemy.damage | when any non-team entity damages target | attacker, defender, {type, damage}
self.damaged | when self is damaged | defender, {type, damage}
ally.damaged | when ally is damaged | attacker, defender, {type, damage}
enemy.damaged | when any non-team entity is damaged | attacker, defender, {type, damage}
self.heal | when self heals target | defender, {type, damage}
ally.heal | when ally heals target | attacker, defender, {type, damage}
enemy.heal | when any non-team entity heals target | attacker, defender, {type, damage}
self.healed | when self is healed | defender, {type, damage}
ally.healed | when ally is healed | attacker, defender, {type, damage}
enemy.healed | when any non-team entity is healed | attacker, defender, {type, damage}
self.vitiate | when self does MP damage to target | defender, {type, damage}
ally.vitiate  | when ally does MP damage to target | attacker, defender, {type, damage}
enemy.vitiate | when any non-team entity does MP damage to target | attacker, defender, {type, damage}
self.vitiated | when self takes MP damage | defender, {type, damage}
ally.vitiated | when ally takes MP damage | attacker, defender, {type, damage}
enemy.vitiated  | when any non-team entity takes MP damage | attacker, defender, {type, damage}
self.energize | when self restores targets MP | defender, {type, damage}
ally.energize | when ally restores targets MP | attacker, defender, {type, damage}
enemy.energize | when any non-team entity restores targets MP | attacker, defender, {type, damage}
self.energized | when self has MP restored | defender, {type, damage}
ally.energized | when ally has MP restored | attacker, defender, {type, damage}
enemy.energized | when any non-team entity has MP restored | attacker, defender, {type, damage}
self.dodge | when self dodges | defender
ally.dodge  | when ally dodges | attacker, defender
enemy.dodge | when any non-team entity dodges | attacker, defender
self.skill.use | when using a skill | defender, {skill}
ally.skill.use | when ally uses a skill | attacker, defender, {skill}
enemy.skill.use | when a non-team entity uses a skill | attacker, defender, {skill}
self.skill.used | when a skill is used against self | attacker, {skill}
ally.skill.used | when a skill is used against an ally | attacker, defender, {skill}
enemy.skill.used | when a non-team entity uses a skill | attacker, defender, {skill}
self.skill.physical.use | when using a physical skill | defender, {skill}
ally.skill.physical.use | when ally uses a physical skill | attacker, defender, {skill}
enemy.skill.physical.use | when a non-team entity uses a physical skill | attacker, defender, {skill}
self.skill.physical.used | when a physical skill is used against self | attacker, {skill}
ally.skill.physical.used | when a physical skill is used against an ally | attacker, defender, {skill}
enemy.skill.physical.used | when a non-team entity uses a physical skill | attacker, defender, {skill}
self.skill.magical.use | when using a magical skill | defender, {skill}
ally.skill.magical.use | when ally uses a magical skill | attacker, defender, {skill}
enemy.skill.magical.use | when a non-team entity uses a magical skill | attacker, defender, {skill}
self.skill.magical.used | when a magical skill is used against self | attacker, {skill}
ally.skill.magical.used | when a magical skill is used against an ally | attacker, defender, {skill}
enemy.skill.magical.used | when a non-team entity uses a magical skill | attacker, defender, {skill}
self.skill.duration.begin | when a skill that persists through more than one turn is cast by self | defender, {skill, turns}
ally.skill.duration.begin | when a skill that persists through more than one turn is cast by an ally | attacker, defender, {skill, turns}
enemy.skill.duration.begin | when a skill that persists through more than one turn is cast by a non-team entity | attacker, defender, {skill, turns}
self.skill.duration.beginAt | when a skill that persists through more than one turn is cast at self | attacker, {skill, turns}
ally.skill.duration.beginAt | when a skill that persists through more than one turn is cast at an ally | attacker, defender, {skill, turns}
enemy.skill.duration.beginAt | when a skill that persists through more than one turn is cast at a non-team entity | attacker, defender, {skill, turns}
self.skill.duration.end | when a skill that persists, cast by self, fades | defender, {skill}
ally.skill.duration.end | when a skill that persists, cast by ally, fades | attacker, defender, {skill}
enemy.skill.duration.end| when a skill that persists, cast by non-team entity, fades | attacker, defender, {skill}
self.skill.duration.endAt | when a skill that persists, cast at self, fades | attacker, {skill, turns}
ally.skill.duration.endAt | when a skill that persists, cast at ally, fades | attacker, defender, {skill}
enemy.skill.duration.endAt | when a skill that persists, cast at non-team entity, fades | attacker, defender, {skill}
battle.start | when the battle starts | battleTurnOrder
battle.end | when the battle ends | battleTurnOrder
round.start | when a new round begins | battleTurnOrder
round.end | when the current round ends | battleTurnOrder
self.turn.start | when self turn starts | playersWhoseTurn
ally.turn.start | when ally turn starts | playersWhoseTurn
enemy.turn.start | when any non-team entity turn starts | playersWhoseTurn
self.turn.end | when self turn ends | playersWhoseTurn
ally.turn.end | when ally turn ends | playersWhoseTurn
enemy.turn.end | when any non-team entity turn ends | playersWhoseTurn
party.win | party receives this if they win | none
party.lose | party receives this if they lose | none

These events may be implemented in the future (or may already be, depending how out of date this documentation is):

Event | Triggered
----- | ---------
drain (self, ally, enemy) | when doing hp drain (not necessarily healing drainer)
drained (self, ally, enemy) | when hp drained
osmose (self, ally, enemy) | when doing mp drain (not necessarily energizing drainer)
osmosed (self, ally, enemy) | when mp drained
flee (self, ally, enemy) | when fleeing
fled (self, ally, enemy) | when fled
fly | when user flies ???
door.open | when user is inside an open door
door.closed | when user is at a closed door
door.locked | when user is at a locked door
level.down | when the user levels down
area.enter | when the user enters a new area
area.leave | when the user leaves an area into a new one, or the wilderness.