IMPORTANT
=========
This list is out of date. Please check the [doks](http://idlelands.github.io/IdleLands/#!/Item/Equipment%20Effects) for more, up to date info.

Combat Prefixes
===============
Some prefixes or items (most often the prefix is the same as the effect it represents) carry with them some special effects that take place in combat:

Effect | Combat
------ | ------
aegis | Prevent critical hits
crit | Critical chance +100*(crit modifiers present)
dance | Dodging chance is doubled
deadeye | Chance to overcome dodge is doubled
defense | Dodge and hit avoid chance +10% per point of defense
glowing | Dodge, overcome dodge, hit, overcome hit, damage, minimum damage +5% per point of glowing
offense | Minimum damage, maximum damage, hit chance, overcome dodge chance + 10% per point of offense
power | +10% maximum damage
prone | Chance to stun a foe for a turn
silver | +10% minimum damage
vorpal | +50% minimum / maximum damage

OOC Prefixes
============
There are also some prefixes that don't apply in combat, but still do things.

Name | Effect
---- | ------
haste | You get +1 step per turn for each point of haste you have
gold / goldPercent | Calculated like a stat, any time you get gold, you get a bonus (or reduction) depending on your gold value
forsaken | Any `blessItem`, `flipStat`, or `forsakeItem` events will hit this item only
sacred | This item cannot be affected by `blessItem`, `flipStat`, or `forsakeItem` events
sentimentality | Does nothing except take up points on your item score
xp / xpPercent | Calculated like a stat, any time you get xp, you get a bonus (or reduction) depending on your xp value

Special notes
-------------
* If you have multiple `forsaken` items, one will be chosen at random.
* If an item is both `sacred` and `forsaken`, `forsaken` will always apply first.
* Negative `haste` will always be counted as +0, so as to prevent players from being stuck.
* `haste` will only give you XP for 5 steps, but you will still get to walk the remaining steps.

Want to add to this list?
-------------------------
Check out [this comment](https://github.com/IdleLands/IdleLands/issues/58#issuecomment-49544220) for a list of potential item effects!