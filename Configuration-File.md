### bot/config.json

**This guide is updated for version 2.1.2**

`false` = off `true` = on

`"command_prefix": "~",`   
Set this to the prefix that commands will use. It must be **one** character in length

`"mod_command_prefix": ")",`   
Set this to the prefix mod commands will use. It must be **one** character in length

`"non_essential_event_listeners": true,`   
Turn this off if you don't want to track things like `serverNewMember` `channelUpdated` `userBanned` etc.

`"debug": false,`   
Show debug information.

`"show_warn": false,`   
Show discord.js warn data.

`"whitelist": [],`   
The ids of servers you don't want the bot to remove with `}remove-inactive`. (Strings)

`"banned_server_ids": [],`   
The ids of servers you don't want using your bot. (Strings)