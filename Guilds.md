Guilds are a group of players dedicated to stick together and probably, more likely, to game the system and get some great rewards. They have a lot of functionality. They're also expensive - a guild requires 100k gold to create.

Creating a Guild
----------------
Guilds require 100k to create, and the name must be between 3 and 50 characters.
```
/msg IdleMaster !idle-guild create Your Guild Name
```

Administering a Guild
---------------------
Guilds have 3 ranks: Owner, Admin, and Member. Owners and Admins are able to do any administrative action, however Admins cannot be kicked out of the guild unless they are demoted first.
```
/msg IdleMaster !idle-guild invite Player Name
/msg IdleMaster !idle-guild promote Player Name
/msg IdleMaster !idle-guild demote Player Name
/msg IdleMaster !idle-guild kick Player Name
```

Handling Guild Invites
----------------------
If you're a player who's been invited to join a guild, you can either accept or deny the invitation.
```
/msg IdleMaster !idle-guild manage-invite accept The Guilds Name
/msg IdleMaster !idle-guild manage-invite deny The Guilds Name
```

Leaving a Guild
---------------
Obviously, if you are dissatisfied with your guild, you can leave it. If you are the owner of the guild, you will be disbanding the guild. You can forcibly disband the guild as well.
```
/msg IdleMaster !idle-guild leave
/msg IdleMaster !idle-guild disband
```