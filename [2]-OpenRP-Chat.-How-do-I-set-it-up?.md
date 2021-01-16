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
      format: '&e{player} &fwould say: "{message}&f"'
      range: 15
      cooldown: 3
      action:
         symbol: '*'
         replacement:
            outside-of-actions: '&f'
            for-actions: '&e*'
            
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
      
   out-of-character:
      display-name: OOC
      commands:
      - ooc
      - g
      - global
      use-perm: orpchat.default
      read-perm: orpchat.default
      color-code-perm: orpchat.usecolors
      format: '&6[G] &f{player}&8: &7{message}'
      range: 15
      cooldown: 3
      
   action:
      display-name: Action
      commands:
      - me
      use-perm: orpchat.default
      read-perm: orpchat.default
      color-code-perm: orpchat.usecolors
      format: '&e* &f{player} &e{message}'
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
   action:
      symbol: '*'
      replacement:
         outside-of-actions: '&f'
         for-actions: '&e*'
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

> `action`  
This section can be used to implement `*action*`-like messages in your channels!  

The `action` section contains the following:  
> `symbol`  
> Represents the symbol you want to use in this specific channel for actions.  

> `replacement`  
> This section has two required settings:  
- `outside-of-actions` which is how the text will be colored outside of actions or as soon as it leaves an action  
- `for-actions` which is how the text will be colored in between the symbols

***

Now, armed with this knowledge, let's go ahead and create our own _*custom*_ channel!  
The example below is an in-character _yelling_ channel, with a larger range, different format, and new action: 
```yaml
yelling:
   display-name: Yelling IC
   commands:
   - yell
   - y
   use-perm: orpchat.default
   read-perm: orpchat.default
   color-code-perm: orpchat.usecolors
   format: '&f{player}&a yells &f{message}'
   range: 40
   cooldown: 12
   action:
      symbol: '='
      replacement:
         outside-of-actions: '&f'
         for-actions: '&6='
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
      format: '&e{player} &fwould say: "{message}&f"'
      range: 15
      cooldown: 3
      action:
         symbol: '*'
         replacement:
            outside-of-actions: '&f'
            for-actions: '&e*'
            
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
      
   out-of-character:
      display-name: OOC
      commands:
      - ooc
      - g
      - global
      use-perm: orpchat.default
      read-perm: orpchat.default
      color-code-perm: orpchat.usecolors
      format: '&6[G] &f{player}&8: &7{message}'
      range: 15
      cooldown: 3
      
   action:
      display-name: Action
      commands:
      - me
      use-perm: orpchat.default
      read-perm: orpchat.default
      color-code-perm: orpchat.usecolors
      format: '&e* &f{player} &e{message}'
      range: 15
      cooldown: 3

   yelling:
      display-name: Yelling IC
      commands:
      - yell
      - y
      use-perm: orpchat.default
      read-perm: orpchat.default
      color-code-perm: orpchat.usecolors
      format: '&f{player}&a yells &f{message}'
      range: 40
      cooldown: 12
      action:
         symbol: '='
         replacement:
            outside-of-actions: '&f'
            for-actions: '&6='
```

**VERY IMPORTANT:** You must keep the spacing the same! YAML is a language that is _sensitive to spaces and line breaks_.

Now, you can use OpenRP to reload the chat channels: `/openrp reload chat`.  
But, I recommend you use a normal reload: `/reload`, or you restart the server, because that way the channel will not show up as "red" when typing into it.  
Of course, a channel can be still used even if you do not `/reload` or restart.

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

***

> _**I would like the player's character name to be visible, not their username. How do I do this?**_  
This is very simple. You just need to use the aforementioned `{orpdesc_(field)}` text to have it replaced with a player's field from their character.  
In much shorter terms, if you use the default configuration for Descriptions, then you can use `{orpdesc_name}` to get a player's character name!
```yaml
format: '[IC] &e{orpdesc_name} &fwould say: "{message}&f"'
```

> _**I cannot see the player's prefix in chat, what's going on?**_  
For this, we must use the power of Vault and PlaceholderAPI, two amazingly useful plugins that you might need in the future as well!  
Let's first install Vault. . .  
https://www.spigotmc.org/resources/vault.34315/  
and then PlaceholderAPI. . .  
https://www.spigotmc.org/resources/placeholderapi.6245/  

> Now, all we have to do is install the Vault expansion for PlaceholderAPI, by doing `/papi ecloud download Vault`!  
After the installation is completed and you follow the instructions in chat, you can use Vault to get a player's prefix & suffix!  
In Chat formats, anywhere you will type `%vault_prefix%` will now be replaced with the player's prefix!
```yaml
format: '[IC] %vault_prefix% &e{player} &fwould say: "{message}&f"'
```