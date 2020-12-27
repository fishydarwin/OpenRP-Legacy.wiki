# OpenRP Chat Set-up.

For the sake of simplicity, OpenRP Chat will be referred to as simply _Chat_ from now on.

> _**What commands does Chat add, and how do I use them?**_  
Chat adds commands based on the channels from your config.yml!  
Indeed, you can have entirely new commands by making a new channel!  
Examples of commands from the _default_ configuration:  
`/looc (message)`  
`/l (message)`  
`/local (message)`  
_(all of these commands point to the same channel in this case, so they're the same!)_

> _**How do I add a new channel?**_  
This can be done very easily. Let's take a look at an _example_ configuration, the default one:
```yaml
# OpenRP Chat

bypass-cooldown-perm: orpchat.bypasscooldown

default: in-character

channels:

   in-character:
      display-name: In Character Chat
      commands: []
      use-perm: orpchat.default
      read-perm: orpchat.default
      color-code-perm: orpchat.usecolors
      format: '[IC] &e{player} &fwould say: "{message}&f"'
      range: 15
      cooldown: 3

   local-out-of-character:
      display-name: Local OOC
      commands:
      - looc
      - l
      - local
      use-perm: orpchat.default
      read-perm: orpchat.default
      color-code-perm: orpchat.usecolors
      format: '&e[L] &f{player}&8: &7{message}'
      range: 15
      cooldown: 3
```

***

Let's take the in-character channel separately, to analyse it a bit!
This is the structure of a generic channel.
```yaml
in-character:
   display-name: In Character Chat
   commands: []
   use-perm: orpchat.default
   read-perm: orpchat.default
   color-code-perm: orpchat.usecolors
   format: '[IC] &e{player} &fwould say: "{message}&f"'
   range: 15
   cooldown: 3
```

We can identify the channel by it's identifier, `in-character`.  
Each option has a meaning.

> `display-name`  
This is used when you see the text logs in console, or by some expansions.  
It's recommended you just make this something short and easy-to-understand.

> `commands`  
These are the usable commands, which is a list of text.  
In the case of "in character", we don't want any commands, because it is our `default` channel.  
If we wanted to have commands, we simply type out a list.
```yaml
commands:
- incharacter
- ic
# etc. . .
```

> `use-perm`  
This is a permission node that checks whether the player can talk in this chat channel.

> `read-perm`  
This is a permission node that checks whether the player is allowed to read other players' messages sent in the chat channel.

> `color-code-perm`
This is a permission node that checks whether the player is allowed to use color codes _(e.g. `&0`, `&1`, `&2`, `&a`, `&b` and so on)_ in this specific chat channel (without this permission the color codes get removed).

> `format`  
This is what the channel looks like when sent in the chat!  
The `{player}` gets replaced by the player's username, the `{message}` is replaced with what the player said in the channel, and you can also use `{orpdesc_(field)}` _(see the next Wiki page for info. . .)_ to get the value of a player's character!  
You can also use values from plugins like _PlaceholderAPI_ and _MVdWPlaceholderAPI_, which essentially means you can use values from any plugin that supports them!

> `range`  
This number represents how close a player has to be to you, in blocks, when sending the message, for them to be able see it.  
This is to mimic the obvious fact that speaking does not have an infinite range, and can only be heard by the ones around you.  
If you want to make a channel that has no range _(e.g. a global out-of-character channel)_ then you can simply remove this line entirely!

> `cooldown`
This number represents how many seconds a player has to wait before they are allowed to send a message in this channel again.  
This can be helpful to prevent spamming.

***

Now, armed with this knowledge, let's go ahead and create our own _*custom*_ channel!  
The example below is a global out-of-character channel: 
```yaml
global-out-of-character:
   display-name: Global OOC
   commands:
   - ooc
   - global
   - gooc
   use-perm: orpchat.default
   read-perm: orpchat.default
   color-code-perm: orpchat.usecolors
   format: '&6[G] &f{player}&e: &e{message}'
   cooldown: 12
```

Now, let's add our channel to our configuration.  
This is what we end up with, full:
```yaml
# OpenRP Chat

bypass-cooldown-perm: orpchat.bypasscooldown

default: in-character

channels:

   in-character:
      display-name: In Character Chat
      commands: []
      use-perm: orpchat.default
      read-perm: orpchat.default
      color-code-perm: orpchat.usecolors
      format: '[IC] &e{player} &fwould say: "{message}&f"'
      range: 15
      cooldown: 3

   local-out-of-character:
      display-name: Local OOC
      commands:
      - looc
      - l
      - local
      use-perm: orpchat.default
      read-perm: orpchat.default
      color-code-perm: orpchat.usecolors
      format: '&e[L] &f{player}&8: &7{message}'
      range: 15
      cooldown: 3

   global-out-of-character:
      display-name: Global OOC
      commands:
      - ooc
      - global
      - gooc
      use-perm: orpchat.default
      read-perm: orpchat.default
      color-code-perm: orpchat.usecolors
      format: '&6[G] &f{player}&e: &e{message}'
      cooldown: 12
```

**VERY IMPORTANT:** You must keep the spacing the same! YAML is a language that is _sensitive to spaces and line breaks_.

That is basically it! You know now how to add your own custom channels to OpenRP!

***

> _**What about the other stuff from config.yml?**_  
Simple! There's only two other things you have to worry about.  

> `bypass-cooldown-perm`  
This permission node checks whether a player ignores the `cooldown` values for the channels or not.  
This is usually a very useful permission node for staff to have.

> `default`  
Set this to the channel identifier of the channel you want people to speak in when simply typing in chat without any commands.  
It's recommended to just use the "in character" channel for this, since it'll make it very easy for people to roleplay fast!