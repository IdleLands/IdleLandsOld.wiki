IdleLands provides a REST API for developers to create external clients to interface with the game. Developers will have to make note of a few things, namely: you have to tell the game when you're taking your turn, and you will have a token that is generated every time you login, that you must use or subsequent requests will be denied. This is to avoid sending an identifier and password for every request.

Please note, the game does include a "heartbeat" mechanism, and if you do not send your next turn within 30 seconds, the game will log you out. External clients should include automatic login mechanisms for these situations, so players do not have to log back in manually. 

There are also some API limits:
* You cannot have more than one turn in a 10-second span
* You cannot create more than one character every 24 hours

These limits only apply to each individual user of the client, not the client as a whole, so you can definitely have concurrent users for your client.

API Routes
----------
Verb | Route | Action | Request Data | Return Data
---- | ----- | ------ | ------------ | -----------
PUT  | /player/auth | Register | {identifier, name, password} | {player, token}
PATCH| /player/auth | Change Password | {identifier, password, token} | {}
POST | /player/auth | Login | {identifier, password} | {player, token}
DEL  | /player/auth | Logout | {identifier, token} | {}
POST | /player/action/turn | Take Turn | {identifier, token} | {player}
PUT  | /player/manage/gender | Change Gender | {identifier, gender, token} | {}
PUT  | /player/manage/inventory | Add To Inventory | {identifier, itemSlot, token} | {}
DEL  | /player/manage/inventory | Sell From Inventory | {identifier, invSlot, token} | {}
PATCH| /player/manage/inventory | Swap With Inventory | {identifier, invSlot, token} | {}
PUT  | /player/manage/personality | Add Personality | {identifier, newPers, token} | {}
DEL  | /player/manage/personality | Remove Personality | {identifier, oldPers, token} | {}
PUT  | /player/manage/pushbullet | Add Pushbullet API Key | {identifier, apiKey, token} | {}
DEL  | /player/manage/pushbullet | Remove Pushbullet API Key | {identifier, token} | {}
PUT  | /player/manage/string | Set personal string | {identifier, type, msg, token} | {}
DEL  | /player/manage/string | Remove personal string | {identifier, type, token} | {}

API Notes
---------
* **Every** API call will return an object that contains at least `message` and `isSuccess`. They are omitted for the sake of brevity. 
* You do not have to log in after registering.
* Any time you are sent a `player` object, that is the cue that you should update your client.
* The game recognizes genders "male" and "female" - all other genders are treated as "other."

Sample Player Object
--------------------
If you would like to see a sample player object, check [this hastebin](http://hastebin.com/ibuquxekuy.dos).