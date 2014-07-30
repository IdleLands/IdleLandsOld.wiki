Some events have custom text to indicate what happened, and who it happened to, and it can turn gender variables into the correct gender. Here is a list of the current variables usable by events:

Variable | Expansion
-------- | ---------
%player  | the name of the player involved in the event (if any)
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

It is planned to have other variables available as well, such as `$randomPlayerInGame`, `$person:1`, `$person:2`, `$person-team:1` to allow for random players to be picked from a given list. The exact syntax and breadth of this feature has not been fully decided.