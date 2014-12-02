So you want a bit more in-depth information about adding content to Idle Lands? This is the place to be. The guide is split into two portions: code development, and content development.

Code Development
================
##Setup
Here are the prerequisites:

* MongoDB, Git, and node.js (npm)
* coffee-script (npm install -g coffee-script)
* grunt (npm install -g grunt-cli)
* redis (**only if you want to use the API on your local machine**)

First, fork the repo (click Fork at the top of the screen).

Then open Git Bash and do:

```
git clone https://github.com/<yourgithubname>/IdleLands.git
cd IdleLands
npm install
npm start
```

If you're having problems starting the game (no players are joining, etc), make sure you've started MongoDB.

If you're interested in having the front end available (perhaps for debugging maps, movement, or the like), then you will want to install [idle.land](https://github.com/IdleLands/idle.land). Then you can watch your characters move around on the map more easily.

##Important
While writing code, make sure it passes `coffeelint` -- the easy shortcut for this is `grunt dev`. **Additionally, check out [CONTRIBUTING.md](https://github.com/IdleLands/IdleLands/blob/master/CONTRIBUTING.md) - it has guidelines for contributions and you should read it.**

##Debugging

While running LocalTest.coffee, you may press [ENTER] to enter an interactive session. This will pause the execution and allow you to execute code. By calling `getWrapper()`, you will be able to access the IdleGameWrapper object. You can get a direct hold on the current game instance with `inst()` and a reference to the API object with `api()`.

###Game Speed
Currently the game speed is set to 1ms, meaning it runs approximately 10000 times faster than the actual game in IRC. If you want to slow this down a bit (maybe to observe movement patterns, or just to slow it down a bit), modify the LocalTest file, near the top, DELAY_INTERVAL, and set that to the time interval you'd like to have. **Please do not commit changes to this file unless you're changing something else**.

###Identifier vs. Name
Some API functions require you pass an _identifier_ and not just a name. These functions are often ones that require the identifier to do some name-independent tasks (registration, login/logout, etc). For all console players, the identifier is `local-server/CharacterName`, ie, `local-server/Jeut`. When in doubt as to what a function accepts, check the signature in the [API](https://github.com/IdleLands/IdleLands/blob/master/src/system/API.coffee).

###Examples
####Change the class for all players
```js
for(var i=0; i<inst().playerManager.players.length; i++) inst().playerManager.players[i].changeProfession('Cleric')
```
####Add a personality to all players
```js
for(var i=0; i<inst().playerManager.players.length; i++) inst().playerManager.players[i].addPersonality('Evil')
```

####Change a player's info
```js
inst().playerManager.getPlayerByName('Danret').gainGold(100)            // add 100 gold
inst().playerManager.getPlayerByName('Jeut').changeProfession('Jester') // change classes
inst().playerManager.getPlayerByName('Xefe').levelUp()                  // force a levelup
```
For more player-related things, check the [Player class](https://github.com/seiyria/IdleLands/blob/master/src/character/player/Player.coffee).

####Force a battle to start
```js
gm().event.global('battle')     // PvP battle
gm().event.single('Danret', 'battle') // monster battle
> A battle is raging...
```

####Cause any event to happen
```js
gm().event.single('Danret', 'enchant')
gm().event.single('Danret', 'blessItem')
```

####Teleport all players to the Mage trainer
```js
gm().teleport.location.mass('mage')
```

####All Shortcuts
```js
api()       //returns the raw API object
inst()      //returns the game instance
player()    //returns the API.player object
gm()        //returns the API.gm object
game()      //returns the API.game object
```

For a full list of functions you can call from the terminal, [please check the API](https://github.com/IdleLands/IdleLands/blob/master/src/system/API.coffee).

**Please leave your game run for an hour or so in the console when you add a new class, spell, or otherwise, so the game can test it in numerous situations. You don't have to watch it, just make sure it doesn't crash.**

##Adding Achievements, Spells, Personalities, or Classes
There should be a sufficient amount of examples that display mostly any existing situation in the code, but for reference, [here are all of the reduction calls in the game](https://github.com/IdleLands/IdleLands/wiki/Reduction-Calls#reductions). When in doubt, check out how an existing spell works!

Content Development
===================
When creating events, take care to use variables to reference players and items. You can see a full list of event variables [here](https://github.com/IdleLands/IdleLands/wiki/Event-Variable-Replacement)!

If you would like to examine the maps, they are created with [Tiled](http://www.mapeditor.org/).

When creating items, note that there are a lot of variables you can use. You can use any of the [equipment effects](https://github.com/IdleLands/IdleLands/wiki/Equipment-Effects) (and set them to any number, regardless of whether they're a boolean or not), or any of the stats listed [here](https://github.com/IdleLands/IdleLands/wiki/Reduction-Calls#stats).

If you want to create monsters, you can do a lot of similar things to them as you would items, except you can also assign monsters a class.