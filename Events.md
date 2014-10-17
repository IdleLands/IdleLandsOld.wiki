Events are the driving force behind IdleLands. They can happen in or outside of combat. These can be bound to by a `Class`, `Personality`, or a `Spell`, but take note that any spell effects binding to a duration are removed when battle is exited, and any events bound to by a personality should be removed as well.

Here are the out of combat (OOC) events that are triggered:

Event | Triggered | Arguments
----- | --------- | ---------
player.xp.gain | when gaining XP | self, xpGained
player.xp.lose | when losing XP | self, xpLost
player.gold.gain | when gaining gold | self, goldGained
player.gold.lose | when losing gold | self, goldLost
player.party.join | when joining a party | player, partyJoined
player.party.leave | when leaving a party | player, partyLeft
player.level.up | On level up | self
player.sellItem | Triggered when findItem happens and player sells the item | player, item, value
explore.hit.wall | Any time a wall is walked into | self
explore.transfer.fall | Triggered by a map event (when a player "falls" down) | self
explore.transfer.teleport | Triggered by a map event (when a player enters a teleporter) | self
explore.transfer.ascend | Triggered when going up stairs | self
explore.transfer.descend | Triggered when going down stairs | self
explore.walk | Any time a step is made | self
explore.walk.water | Triggered while walking on water | self
explore.walk.fire | Triggered while walking on fire | self
explore.walk.ice | Triggered while walking on ice | self
explore.walk.swamp | Triggered while walking on swamp | self
explore.walk.grass | Triggered while walking on grass | self
explore.walk.path | Triggered while walking on path | self
explore.walk.forest | Triggered while walking on forest | self
explore.walk.sand | Triggered while walking on sand | self
explore.walk.dirt | Triggered while walking on dirt | self
explore.walk.wood | Triggered while walking on wood | self
explore.walk.gravel | Triggered while walking on gravel | self
player.trainer.ignore | Triggered when ignoring at trainer | trainerClass
player.trainer.speak | Triggered when speaking to a class trainer | trainerClass
player.trainer.isAlready | Triggered when stopping at a trainer with a class you already are | trainerClass
player.profession.change | Triggered when changing professions | self, oldProf, newProf
event | Triggered when an event happens | eventThatHappens
event.blessXp | Triggered when blessXp event happens | player, {xp, xpr, xpp}
event.forsakeXp | Triggered when forsakeXp event happens | player, {xp, xpr, xpp}
event.blessGold | Triggered when blessGold event happens | player, {gold, goldr}
event.forsakeGold | Triggered when forsakeGold event happens | player, {gold, goldr}
event.blessItem | Triggered when blessItem event happens | player, item, itemBoost
event.forsakeItem | Triggered when forsakeItem event happens | player, item, itemBoost
event.findItem | Triggered when findItem happens and player keeps the item | player, item
event.enchant | Triggered when enchant event happens | player, item, enchantLevel
event.flipStat | Triggered when flipStat event happens | player, item, stat

Here are the in-combat events that are triggered:

Event | Triggered | Arguments
----- | --------- | ---------
combat.self.kill | when self kills target | defender
combat.ally.kill | when ally kills target | attacker, defender
combat.enemy.kill | when any non-team entity kills target | attacker, defender
combat.self.killed | when self dies | attacker
combat.ally.killed | when ally dies | defender, attacker
combat.enemy.killed | when any non-team entity dies | defender, attacker
combat.self.target | when self attacks target | defender
combat.ally.target | when ally attacks target | attacker, defender
combat.enemy.target | when any non-team entity attacks target | attacker, defender
combat.self.targeted | when self attacks target | defender
combat.ally.targeted | when ally attacks target | attacker, defender
combat.enemy.targeted | when any non-team entity attacks target | attacker, defender
combat.self.miss | when self misses target | defender
combat.ally.miss | when ally misses target | attacker, defender
combat.enemy.miss | when any non-team entity misses target | attacker, defender
combat.self.missed | when self is missed | defender
combat.ally.missed | when ally is missed | attacker, defender
combat.enemy.missed | when any non-team entity is missed | attacker, defender
combat.self.deflect | when self deflects an attack | defender
combat.ally.deflect | when ally deflects an attack | attacker, defender
combat.enemy.deflect | when any non-team entity deflects an attack | attacker, defender
combat.self.deflected | when self attack is deflected | defender
combat.ally.deflected | when ally attack is deflected | attacker, defender
combat.enemy.deflected | when any non-team entity attack is deflected | attacker, defender
combat.self.damage | when self damages target | defender, {type, damage}
combat.ally.damage | when ally damages target | attacker, defender, {type, damage}
combat.enemy.damage | when any non-team entity damages target | attacker, defender, {type, damage}
combat.self.damaged | when self is damaged | defender, {type, damage}
combat.ally.damaged | when ally is damaged | attacker, defender, {type, damage}
combat.enemy.damaged | when any non-team entity is damaged | attacker, defender, {type, damage}
combat.self.critical | when self criticals target | defender, {damage}
combat.ally.critical | when ally criticals target | attacker, defender, {damage}
combat.enemy.critical | when any non-team entity criticals target | attacker, defender, {damage}
combat.self.criticalled | when self is criticalled | defender, {damage}
combat.ally.criticalled | when ally is criticalled | attacker, defender, {damage}
combat.enemy.criticalled | when any non-team entity is criticalled | attacker, defender, {damage}
combat.self.heal | when self heals target | defender, {type, damage}
combat.ally.heal | when ally heals target | attacker, defender, {type, damage}
combat.enemy.heal | when any non-team entity heals target | attacker, defender, {type, damage}
combat.self.healed | when self is healed | defender, {type, damage}
combat.ally.healed | when ally is healed | attacker, defender, {type, damage}
combat.enemy.healed | when any non-team entity is healed | attacker, defender, {type, damage}
combat.self.vitiate | when self does MP damage to target | defender, {type, damage}
combat.ally.vitiate  | when ally does MP damage to target | attacker, defender, {type, damage}
combat.enemy.vitiate | when any non-team entity does MP damage to target | attacker, defender, {type, damage}
combat.self.vitiated | when self takes MP damage | defender, {type, damage}
combat.ally.vitiated | when ally takes MP damage | attacker, defender, {type, damage}
combat.enemy.vitiated  | when any non-team entity takes MP damage | attacker, defender, {type, damage}
combat.self.energize | when self restores targets MP | defender, {type, damage}
combat.ally.energize | when ally restores targets MP | attacker, defender, {type, damage}
combat.enemy.energize | when any non-team entity restores targets MP | attacker, defender, {type, damage}
combat.self.energized | when self has MP restored | defender, {type, damage}
combat.ally.energized | when ally has MP restored | attacker, defender, {type, damage}
combat.enemy.energized | when any non-team entity has MP restored | attacker, defender, {type, damage}
combat.self.dodge | when self dodges | defender
combat.ally.dodge  | when ally dodges | attacker, defender
combat.enemy.dodge | when any non-team entity dodges | attacker, defender
combat.self.skill.use | when using a skill | defender, {skill}
combat.ally.skill.use | when ally uses a skill | attacker, defender, {skill}
combat.enemy.skill.use | when a non-team entity uses a skill | attacker, defender, {skill}
combat.self.skill.used | when a skill is used against self | attacker, {skill}
combat.ally.skill.used | when a skill is used against an ally | attacker, defender, {skill}
combat.enemy.skill.used | when a non-team entity uses a skill | attacker, defender, {skill}
combat.self.skill.physical.use | when using a physical skill | defender, {skill}
combat.ally.skill.physical.use | when ally uses a physical skill | attacker, defender, {skill}
combat.enemy.skill.physical.use | when a non-team entity uses a physical skill | attacker, defender, {skill}
combat.self.skill.physical.used | when a physical skill is used against self | attacker, {skill}
combat.ally.skill.physical.used | when a physical skill is used against an ally | attacker, defender, {skill}
combat.enemy.skill.physical.used | when a non-team entity uses a physical skill | attacker, defender, {skill}
combat.self.skill.magical.use | when using a magical skill | defender, {skill}
combat.ally.skill.magical.use | when ally uses a magical skill | attacker, defender, {skill}
combat.enemy.skill.magical.use | when a non-team entity uses a magical skill | attacker, defender, {skill}
combat.self.skill.magical.used | when a magical skill is used against self | attacker, {skill}
combat.ally.skill.magical.used | when a magical skill is used against an ally | attacker, defender, {skill}
combat.enemy.skill.magical.used | when a non-team entity uses a magical skill | attacker, defender, {skill}
combat.self.skill.duration.begin | when a skill that persists through more than one turn is cast by self | defender, {skill, turns}
combat.ally.skill.duration.begin | when a skill that persists through more than one turn is cast by an ally | combat.attacker, defender, {skill, turns}
combat.enemy.skill.duration.begin | when a skill that persists through more than one turn is cast by a non-team entity | attacker, defender, {skill, turns}
combat.self.skill.duration.beginAt | when a skill that persists through more than one turn is cast at self | attacker, {skill, turns}
combat.ally.skill.duration.beginAt | when a skill that persists through more than one turn is cast at an ally | attacker, defender, {skill, turns}
combat.enemy.skill.duration.beginAt | when a skill that persists through more than one turn is cast at a non-team entity | attacker, defender, {skill, turns}
combat.self.skill.duration.end | when a skill that persists, cast by self, fades | defender, {skill}
combat.ally.skill.duration.end | when a skill that persists, cast by ally, fades | attacker, defender, {skill}
combat.enemy.skill.duration.end| when a skill that persists, cast by non-team entity, fades | attacker, defender, {skill}
combat.self.skill.duration.endAt | when a skill that persists, cast at self, fades | attacker, {skill, turns}
combat.ally.skill.duration.endAt | when a skill that persists, cast at ally, fades | attacker, defender, {skill}
combat.enemy.skill.duration.endAt | when a skill that persists, cast at non-team entity, fades | attacker, defender, {skill}
combat.battle.start | when the battle starts | battleTurnOrder
combat.battle.end | when the battle ends | battleTurnOrder
combat.round.start | when a new round begins | battleTurnOrder
combat.round.end | when the current round ends | battleTurnOrder
combat.self.turn.start | when self turn starts | playersWhoseTurn
combat.ally.turn.start | when ally turn starts | playersWhoseTurn
combat.enemy.turn.start | when any non-team entity turn starts | playersWhoseTurn
combat.self.turn.end | when self turn ends | playersWhoseTurn
combat.ally.turn.end | when ally turn ends | playersWhoseTurn
combat.enemy.turn.end | when any non-team entity turn ends | playersWhoseTurn
combat.party.win | party receives this if they win | losingParty
combat.party.lose | party receives this if they lose | winningParty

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