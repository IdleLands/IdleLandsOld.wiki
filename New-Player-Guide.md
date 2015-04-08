Welcome!
========
_If you haven't yet joined an IRC channel for the game, check [this page](https://github.com/IdleLands/IdleLands/wiki/IRC-Info) for more info on where to go! Also, this guide is more tailored for IRC users. However, the [FAQ](#faq) is very useful to everyone!_

The first thing every new player should do is register a character. That's pretty simple, just do `/msg IdleMaster !idle-register YourCharacterName`. **Beware, if your nickname is the same as your character name, you will be getting a lot of nick alerts.**

Idle Lands, while not very complex (since you just idle), does have some other facets that players should know about. Here is a brief listing of topics to browse:

* [Custom Strings](#custom-strings)
* [Gender](#gender)
* [Guilds](#guilds)
* [Inventory Management](#inventory-management)
* [Personalities](#personalities)
* [Pets]
* [Priority Points](#priority-points)
* [PushBullet](#pushbullet)
* [Secure Actions](#secure-actions)
* [FAQ](#faq)

Please note, all commands **should be prefixed with `/msg IdleMaster`** to make sure you're sending them to the right place.

If you're looking for more information on anything (commands are included), check the [doks](http://doks.idle.land).

Additionally, the community would appreciate if you give your feedback on [these issues](https://github.com/IdleLands/IdleLands/labels/needs%20discussion) - they need some discussion so we can figure out the best way to implement them. If you have a feature suggestion, feel free to add it to the tracker!

Want to make some content? Check out [this guide](https://github.com/IdleLands/IdleLands/wiki/Content-Crafting)! We love new content submissions!

Custom Strings
==============
Player strings are a way for a player to say things at certain times. Currently, you can only add strings for when you kill other players (`kill`), die in combat (`death`), when you flee (`flee`) and a tagline for the website (`web`).

You can also set a string for any time you cast a spell by using that spells name as a key. So, instead of `web`, you would use `TripleFire` for example.

The doks can be found [here](http://idlelands.github.io/IdleLands/#!/Client/IRC%20Commands/idle-string).

Gender
======
You can set your player gender. It affects what pronouns are used in events. The game recognizes `male`, `female`, and anything else is treated as `other`.

The doks can be found [here](http://idlelands.github.io/IdleLands/#!/Client/IRC%20Commands/idle-gender).

Guilds
======
You can create guilds and eventually spend money on buffs for your guildmates. You can [create](http://idlelands.github.io/IdleLands/#!/Client/IRC%20Commands/Guild%20Creation), [manage](http://idlelands.github.io/IdleLands/#!/Client/IRC%20Commands/Guild%20Management), [leave/join](http://idlelands.github.io/IdleLands/#!/Client/IRC%20Commands/Guild%20Status), or [invite](http://idlelands.github.io/IdleLands/#!/Client/IRC%20Commands/Guild%20Invitations) people to your guild.

Guilds require 100k to create, and the name must be between 3 and 50 characters.

Guilds have 3 ranks: Owner, Admin, and Member. Owners and Admins are able to do any administrative action, however Admins cannot be kicked out of the guild unless they are demoted first.

Obviously, if you are dissatisfied with your guild, you can leave it. If you are the owner of the guild, you will be disbanding the guild. You can forcibly disband the guild as well.

Inventory Management
====================
You can move items between your inventory and your equipment. If you find an item you want to hold on to (say it has a good luck score), and you don't want to worry about it being affected by a switcheroo, you'll want to add it to your inventory.

The doks can be found [here](http://idlelands.github.io/IdleLands/#!/Client/IRC%20Commands/idle-inventory).

Personalities
=============
Personalities are the current driving force that lets players control with a slight bit of granularity how their character is going to act. There are a plethora of personalities to choose from, but take care to read through the pre-requisites - not all personalities are free.

The doks can be found [here](http://idlelands.github.io/IdleLands/#!/Client/IRC%20Commands/idle-personality), and a listing of personalities can be found [here](http://idlelands.github.io/IdleLands/#!/Player/Personalities).

Priority Points
===============
Priority points can be distributed to make your character prioritize certain stats more, which means you're more likely to get items with that particular stat. The stats you can choose from are:

* str
* agi
* dex
* con
* wis
* int

You start with 1 point in each stat, and to re-distribute, you must first remove points from one stat to add them to another.

Luck is *not* included, because everyone would always prioritize luck. 

The doks can be found [here](http://idlelands.github.io/IdleLands/#!/Client/IRC%20Commands/idle-priority).

PushBullet
==========
Currently, we offer PushBullet integration as a means to keep up with your character while you're on the go. Most people will use this with a ZNC and IRC, then just get notifications on their phone, but you can use it however. This guide will only go into how you do it with IRC; if you're using a different client, the method of adding an API key vary.

Want to use [PushBullet](https://www.pushbullet.com/)? Cool, that's easy to do. The API key from [here](https://www.pushbullet.com/account) is what's used in the pushbullet command.

The doks can be found [here](http://idlelands.github.io/IdleLands/#!/Client/IRC%20Commands/idle-pushbullet).

Secure Actions
==============
Secure actions allow you to set a password from IRC, with which you can access your character from other clients.

The doks can be found [here](http://idlelands.github.io/IdleLands/#!/Client/IRC%20Commands/idle-secure).

FAQ
===
**Q**: How do I select a class?

**A**: You don't. There are class trainers hanging out on the map, and if you meet one, you have a chance to become that class.

**Q**: I have a negative stat, now I can't do anything, right?

**A**: Wrong! Your negative stats are actually treated as a value of **1**. The website shows you your totals, not actual values.

**Q**: Events aren't happening for me, why?!

**A**: Relax. It's an idling game, something will happen to you eventually. Just give it some time! Low luck means a low chance to have an event.

**Q**: Okay, so if events don't happen, I'm not doing anything?

**A**: That is absolutely not the case. You have one action every 10 seconds, during which you take a step (and get that sweet, sweet xp), and try to do an event. If at first you don't succeed, try again in 10 seconds!

**Q**: I'm not making any progress! Am I doomed?

**A**: **Absolutely not**. I run simulations for this game all the time, and players always, always make positive progress, no matter how long it takes. Hang in there!

**Q**: Player Relativity? Item Relativity? Where's Einstein when you need him?

**A**: Fear not, brave idler, for these are not nearly so complicated. Player Relativity is how good an items current score is, in comparison to your maximum equipment capabilities. Item relativity is how good an item is compared to when it was first found.

**Q**: What's this perceived value and real value mumbo jumbo?

**A**: Perceived value is the value of an item from the standpoint of your class (Mages prefer items with INT, Fighters prefer items with STR). The real value is an unbiased calculation of the score, and it is what determines if you can equip an item.

**Q**: I just got an achievement worth +1 xp, that sounds like total garbage, what gives?

**A**: Well, actually, that means you get +1 xp _every time you get XP_ (which includes every step you take). Doesn't seem so bad now, huh?

**Q**: The bot isn't responding to my commands, what's up with that?

**A**: The bot might be under a lot of stress. Wait until it's calmed down (ie, no combat!) and if you haven't gotten a message by then, let @seiyria or someone else know.

**Q**: All of my personalities got turned off, what gives?

**A**: You probably got mindwiped. It happens, though not very often. Lets hope your real mind remembers what your personalities were!

**Q**: I have no idea what these stats do or mean.

**A**: Fine observation point, reader! Though it wasn't a question, you can find more information on the stats [here](https://github.com/IdleLands/IdleLands/wiki/Stats).

**Q**: What is a `providence`?

**A**: A providence is a great thing that is awesome and probably the worst thing on the planet in your equipment. It comes from the Fate Pools, and the only way to remove it is by finding a Fate Pool and getting lucky. Enjoy!

**Q**: Yo, what are all these weird things on my equipment?

**A**: Those are equipment effects! You can find a full listing of them [here](http://idlelands.github.io/IdleLands/#!/Item/Equipment%20Effects). They do fun things!

**Q**: I don't get how battles work. What are all these things happening?

**A**: Well, battle is when parties come together and fight for glory. A lot of calculations happen and you can find out how they work [here](https://github.com/IdleLands/IdleLands/wiki/Battle-Calculations).

**Q**: So I had this really cool item, and then something replaced it! Why did that happen, and what happened to the old item?

**A**: Well, cool as it may be, there's always something cooler! You found something that **your character** thinks is better than the item that got replaced. The numbers don't lie! Speaking of numbers not lying -- your old item got sold to a wandering merchant that's always right behind you, so your old item is gone into the abyss.

**Q**: Hey, why do I have something like `poison(-1)` or, really, any negative special effect? What does this do?

**A**: All this does is reduce the chance for that effect to trigger for you. If you have -1 poison, it will never trigger. If you have an item with +1 poison and -1 poison on another, it will _still_ never trigger. If you have a net total greater than 0, though, it _will_ trigger!

**Q**: What does praying to RNGesus do, and what is superstition?

**A**: I'm afraid I've got no idea what you're talking about, sorry!