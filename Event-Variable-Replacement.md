Simple Variables
================
Some events have custom text to indicate what happened, and who it happened to, and it can turn gender variables into the correct gender. Here is a list of the current variables usable by events:

Variable | Expansion
-------- | ---------
%player  | the name of the player involved in the event (if any)
%pet     | the name of the players pet, or placeholder text if the player doesn't have a pet
%guild   | the name of the current players guild, or a random guild if the player is not in a guild
%guildMember | a random member from the current players guild, or a random player if not in a guild
%hisher  | the gender of the player involved in the event, in the form of "his", "her", or "their"
%himher  | the gender of the player involved in the event, in the form of "him", "her", or "theirs"
%hishers | the gender of the player involved in the event, in the form of "his", "hers", or "theirs"
%she     | the gender of the player involved in the event, in the form of "he", "she", or "it"
%Hisher  | the gender of the player involved in the event, in the form of "His", "Her", or "Their"
%Himher  | the gender of the player involved in the event, in the form of "Him", "Her", or "Theirs"
%Hishers | the gender of the player involved in the event, in the form of "His", "Hers", or "Theirs"
%She     | the gender of the player involved in the event, in the form of "He", "She", or "It"
%item    | the name of the item specified passed in as `extra.item` (just the string, not the whole item object)
%xp      | the amount of XP involved in the event, passed in as `extra.xp`
%gold    | the amount of gold involved in the event, passed in as `extra.gold`
%partyName | the name of the party involved in the event, passed in as `extra.partyName`
%party | the string that represents the members of the party, passed in as `extra.party`

Dynamic Variables
=================
You can also specify dynamic variables, denoted with their encapsulation in `$`. They are split into domains, which have functions. You can also pass arguments to those functions (where applicable), and you can store results for later usage in a string. The general syntax is as follows:

```
$domain:function:arguments#cacheKey$
```

**Please note**, when specifying arguments, you should not put ANY spaces in your JSON. Additionally, all keys should be **single** quoted (not double quoted).

However, some calls are extended to allow you to 'dig' into the parent, like the party call:
```
$random:party#0 party:member#0$
```

Below is a full listing of calls. Please note, anything in the `dict` domain can be lowercase or Capitalized to get an appropriately-cased word (ie, you can do `$dict:noun` or $dict:Noun$`).

Call | Returns
---- | -------
$dict:adjective$ | A random adjective
$dict:noun$ | A random, lowercase noun
$dict:nouns$ | A random, lowercase, plural noun
$dict:article$ | A random article
$dict:conjunction$ | A random conjunction
$dict:preposition$ | A random preposition
$combat:party$ | A random party name
$combat:party party:member$ | A random member from a random party
$random:pet$ | A random pet name
$random:activePet$ | A random, active pet name
$random:deity$ | A random deity and their flavor text
$random:guild$ | A random guild name
$random:map$ | A random map
$random:party$ | A random party name
$random:party party:member$ | A random party member from a random party
$random:item$ | A random item
$random:item:{'type':itemType}$ | A random item of the type itemType
$random:monster$ | A random monster name
$random:ingredient$ | A random ingredient
$random:ingredient:{'type':ingType}$ | A random ingredient of the type ingType
$random:placeholder$ | A random piece of placeholder text

**Additionally**, [the whole ChanceJS API](http://chancejs.com/) is available for use within the `chance` domain, ie, `$chance:name:{'middle':true}$`

CacheKey availability notes:
* When dealing with parties, it is not guaranteed to have a party. Empty parties are replaced with placeholder text.
* When dealing with parties in combat, you are not guaranteed to have more than 2 parties.
* When dealing with party members, it is not guaranteed to have more than 1 member (located at `#0`). The leader will always be at position 0. If you dig too deep (ie, `#10` is probably too far), then you will get placeholder text.