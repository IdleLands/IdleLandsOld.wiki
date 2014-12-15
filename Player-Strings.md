Players can set strings that get emitted when they die, when they kill another entity, and they can also have a tagline that shows up on the web interface. Strings are limited to 100 characters.

This guide will only go into how to use it with IRC. If you are using an external client, the methods for creating custom strings should be shown there.

IRC
===
Here are some sample commands:
```
/msg IdleMaster !idle-string set web I am t3h b3st!!11!
/msg IdleMaster !idle-string set kill Neener neener, yer dead!
/msg IdleMaster !idle-string set death Alas, I am slain!
/msg IdleMaster !idle-string set flee Later, suckers!
/msg IdleMaster !idle-string set monsterbattle Ewww, monsters!
```

You can also set a special message for when you cast a spell, by using the class name of that spell followed by your message. For example, if you wanted to say "BUUUUUUUUUUUUUURN EVIL TROGLODYTE" any time you cast "triple fire," you would do this:
```
/msg IdleMaster !idle-string add TripleFire BUUUUUUUUUUUUUURN EVIL TROGLODYTE
```

If you want to remove a string, you can do so like this:
```
/msg IdleMaster !idle-string remove StringType
```

You can look up the class names of the respective spells [here](https://github.com/seiyria/IdleLands/tree/master/src/character/spells).