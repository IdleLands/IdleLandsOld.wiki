On the map, there are a lot of things to explain. There are layers, and on each layer, there can be any number of regions, interactables, or terrain.

* The bottom-most layer is Terrain. On this, there is nothing collidable.
* The next layer is the Blocking layer. Here, Air, Brick, and Mountains are dense and cannot be walked through.
* The third layer is the Interactables layer. On this, you will find things like Bosses, Doors, Teleports, Collectibles, Treasure, and Trainers.
* The fourth -- and optional -- layer is the Regions layer. Here, you will find squares that denote certain map regions. They're mostly cosmetic, but they have to have a name.

There is a little bit of information required or optional by each of the things on the Interactables layer.

* Trainers simply need their name to correspond with the class that they are. The Mage trainer for example, is named `Mage`, and has the type `Trainer`.
* Collectibles are similar to Trainers. They only need a name and to be the type `Collectible`.
* Bosses are similar to Trainers and Collectibles in that they only need a name and the type `Boss`, but they need to specify additional information in [`boss.json`](https://github.com/IdleLands/IdleLands/blob/master/config/boss.json) and [`bossitems.json`](https://github.com/IdleLands/IdleLands/blob/master/config/bossitems.json). More on that later.
* Treasure is remarkably similar to Bosses, in that they only need a name and the type `Treasure`. There needs to be some extra data specified in [`treasure.json`](https://github.com/IdleLands/IdleLands/blob/master/config/treasure.json). More on this later.
* Doors are open-canvas. They can do pretty much everything that Treasure can.
* Teleports need to specify either `toLoc` (this is a specified teleport location) or `destx`, `desty`, and `map` (the name of the map). There also has to be a `movementType` (either `ascend`, `descend`, `teleport`, or `fall`). Optionally, a `destName` can be specified - this would be the display name of the new location. They should be named, but that's optional. Here are some examples: 

![](http://puu.sh/duGi6/02275c4a92.png =250x300) ![](http://puu.sh/duGYi/66b71b2b33.png =250x300)