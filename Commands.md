A full list of commands in the plugin, from the usual stuff to the most complex commands.

Contents:
- [Standalone commands](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#standalone-commands)
  - [Head granting (/head)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#head-granting-head)
  - [Head Selector (/heads)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#head-selector-heads)
  - [Selling heads (/sellhead)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#selling-heads-sellhead)
  - [Granting your own head (/myhead)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#granting-your-own-head-myhead)
  - [Leaderboard command (/hplb)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#leaderboard-command-hplb)
  - [Challenges (/hpc)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#challenges-hpc)
- [Blacklist/Whitelist commands](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#blacklistwhitelist-commands)
  - [Blacklist addition (/hp blacklistadd)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#blacklist-addition-hp-blacklistadd)
  - [Blacklist removal (/hp blacklistdel)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#blacklist-removal-hp-blacklistdel)
  - [Enabling/disabling the blacklist (/hp blacklist)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#enablingdisabling-the-blacklist-hp-blacklist)
  - [Listing the blacklist contents (/hp blacklistl)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#listing-the-blacklist-contents-hp-blacklistl)
  - [World-Blacklist addition (/hp blacklistwadd)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#world-blacklist-addition-hp-blacklistwadd)
  - [World-Blacklist removal (/hp blacklistwdel)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#world-blacklist-removal-hp-blacklistwdel)
  - [Enabling/Disabling the World-Blacklist (/hp blacklistw)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#enablingdisabling-the-world-blacklist-hp-blacklistw)
  - [Listing the World-Blacklist contents (/hp blacklistwl)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#listing-the-world-blacklist-contents-hp-blacklistwl)
  - [Whitelist addition (/hp whitelistadd)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#whitelist-addition-hp-whitelistadd)
  - [Whitelist removal (/hp whitelistdel)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#whitelist-removal-hp-whitelistdel)
  - [Enabling/disabling the whitelist (/hp whitelist)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#enablingdisabling-the-whitelist-hp-whitelist)
  - [Listing the whitelist contents (/hp whitelistl)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#listing-the-whitelist-contents-hp-whitelistl)
  - [World-Whitelist addition (/hp whitelistwadd)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#world-whitelist-addition-hp-whitelistwadd)
  - [World-Whitelist Removal (/hp whitelistwdel)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#world-whitelist-removal-hp-whitelistwdel)
  - [Enabling/Disabling the World-Whitelist (/headsplus whitelistw)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#enablingdisabling-the-world-whitelist-headsplus-whitelistw)
  - [Listing the contents of the world whitelist (/headsplus whitelistwl)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#listing-the-contents-of-the-world-whitelist-headsplus-whitelistwl)
- [Debug commands](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#debug-commands)
  - [Dump](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#dump)
  - [Head](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#head)
  - [Player](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#player)
  - [Clear Inventory cache](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#clear-inventory-cache)
  - [Item](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#item)
  - [Delete](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#delete)
  - [Save](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#save)
  - [Transfer](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#transfer)
- [Misc commands](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#misc-commands)
  - [Main Command (/headsplus)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#main-command-headsplus)
  - [Reload command (/headsplus reload)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#reload-command-headsplus-reload)
  - [Information command (/headsplus info)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#information-command-headsplus-info)
  - [Profile command (/headsplus profile)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#profile-command-headsplus-profile)
  - [Conjure command (/headsplus conjure)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#conjure-command-headsplus-conjure)
  - [Head information command (/headsplus headinfo)](https://github.com/Thatsmusic99/HeadsPlus/wiki/Commands#head-information-command-headsplus-headinfo)

## Standalone commands

### Head granting (/head)

Usage: /head [Player name that the head is being given to] 

Description: Gives you a head based on a player name. 

Permission: headsplus.head 

Permission to give heads to others: headsplus.head.others

### Head Selector (/heads)

Usage: /heads 

Description: Displays a selection of heads. 

Permission: headsplus.heads

### Selling heads (/sellhead)

Usage: /sellhead [All|Entity|#] 

Description: Sells the head(s) in your hand. 

Permission: headsplus.sellhead

### Granting your own head (/myhead)

Usage: /myhead 

Description: Gives yourself your own head. 

Permission: headsplus.myhead

### Leaderboard command (/hplb)

Usage: /hplb [Total|Entity|Page #] [Page #] [Hunting|Selling|Crafting] 

Description: Displays the leaderboards. 

Permission: headsplus.leaderboards

### Challenges (/hpc)

Usage: /hpc 

Description: Displays your challenges. 

Permission: headsplus.challenges

## Blacklist/Whitelist commands

The blacklist in HeadsPlus (the main one) is what stops players from grabbing specific heads from /head that could be inappropriate or you just don't want them to be spawned in.

The whitelist (main one again) is what limits players to only the heads put in the whitelist.

The World-Blacklist stops heads dropping or being crafted in a specific world.

The World-Whitelist restricts heads dropping or being crafted in provided worlds.

### Blacklist addition (/hp blacklistadd)

Usage: /headsplus blacklistadd <Username>

Description: Adds a player name to the blacklist for /head. 

Permission: headsplus.maincommand.blacklist.add

### Blacklist removal (/hp blacklistdel)

Usage: /headsplus blacklistdel <Username> 

Description: Removes a player name from the /head blacklist. 

Permission: headsplus.maincommand.blacklist.delete

### Enabling/disabling the blacklist (/hp blacklist)

Usage: /headsplus blacklist [On|Off] 

Description: Toggles the blacklist on and off. 

Permission: headsplus.maincommand.blacklist.toggle

### Listing the blacklist contents (/hp blacklistl)

Usage: /headsplus blacklistl [Page no.] 

Description: Lists all the blacklisted heads from the config. 

Permission: headsplus.maincommand.blacklist.list

### World-Blacklist addition (/hp blacklistwadd)

Usage: /headsplus blacklistwadd 

Description: Adds a world to the world blacklist. 

Permission: headsplus.maincommand.blacklistw.add

### World-Blacklist removal (/hp blacklistwdel)

Usage: /headsplus blacklistwdel 

Description: Removes a world from the world blacklist. 

Permission: headsplus.maincommand.blacklistw.delete

### Enabling/Disabling the World-Blacklist (/hp blacklistw)

Usage: /headsplus blacklistw [On|Off] 

Description: Toggles the world blacklist. 

Permission: headsplus.maincommand.blacklistw.toggle

### Listing the World-Blacklist contents (/hp blacklistwl)

Usage: /headsplus blacklistwl [Page no.] 

Description: Lists blacklisted worlds. 

Permission: headsplus.maincommand.blacklistw.list

### Whitelist addition (/hp whitelistadd)

Usage: /headsplus whitelistadd <Username>

Description: Adds a player name to the /head whitelist. 

Permission: headsplus.maincommand.whitelist.add

### Whitelist removal (/hp whitelistdel)

Usage: /headsplus whitelistdel <Username> 

Description: Removes a player name from the /head whitelist. 

Permission: headsplus.maincommand.whitelist.delete

### Enabling/disabling the whitelist (/hp whitelist)

Usage: /headsplus whitelist [On|Off] 

Description: Toggles the whitelist on and off. 

Permission: headsplus.maincommand.whitelist.toggle

### Listing the whitelist contents (/hp whitelistl)

Usage: /headsplus whitelistl [Page no.] 

Description: Lists all the whitelisted heads from the config. 

Permission: headsplus.maincommand.whitelist.list

### World-Whitelist addition (/hp whitelistwadd)

Usage: /headsplus whitelistwadd 

Description: Adds a world to the world whitelist. 

Permission: headsplus.maincommand.whitelistw.add

### World-Whitelist Removal (/hp whitelistwdel)

Usage: /headsplus whitelistwdel 

Description: Removes a world from the world whitelist. 

Permission: headsplus.maincommand.whitelistw.delete

### Enabling/Disabling the World-Whitelist (/headsplus whitelistw)

Usage: /headsplus whitelistw [On|Off] 

Description: Toggles the world whitelist. 

Permission: headsplus.maincommand.whitelistw.toggle

### Listing the contents of the world whitelist (/headsplus whitelistwl)

Usage: /headsplus whitelistwl [Page no.] 

Description: Lists whitelisted worlds. 

Permission: headsplus.maincommand.whitelistw.list

## Debug commands

All of these commands below require the same permission: headsplus.maincommand.debug.

### Dump

Usage: /headsplus debug dump 

Description: Dumps a debug file.

### Head

Usage: /headsplus debug head 

Description: Dumps a debug file for a head (be sure to hold the head you want to debug in your main head).

### Player

Usage: /headsplus debug player 

Description: Dumps a debug file about a player.

### Clear Inventory cache

Usage: /headsplus debug clearim 

Description: Clears the inventory cache for /heads. This is used if you're experiencing a bug with the heads not working correctly.

### Item

Usage: /headsplus debug item

Description: Dumps a debug file about an item (make sure you're holding it in your hand)

### Delete

Usage: /headsplus debug delete <Username>

Description: Deletes the data for a player completely (delet this)

### Save

Usage: /headsplus debug save

Description: Saves all data stored in JSON files to their designated files.

### Transfer

Usage: /headsplus debug transfer database

Description: Transfers data from player data files to a database (requires MySQL to be enabled)

## Misc commands

### Main Command (/headsplus)

Usage: /headsplus 

Description: Main command with some sub-commands. 

Permission: headsplus.maincommand 

Alias: /hp

### Reload command (/headsplus reload)

Usage: /headsplus reload 

Description: Reloads configs. Permission: headsplus.maincommand.reload

### Information command (/headsplus info)

Usage: /headsplus info 

Description: Displays plugin info. 

Permission: headsplus.maincommand.info

### Profile command (/headsplus profile)

Usage: /headsplus profile [Player] 

Description: Displays your own or another player's profile. 

Permission: headsplus.maincommand.profile 

Permission to view other profiles: headsplus.maincommand.profile.others

### Conjure command (/headsplus conjure)

Usage: /headsplus conjure [Amount] [Index] [Colour] 

Description: Retreives a head of a specific type. 

Permission: headsplus.maincommand.conjure

### Head information command (/headsplus headinfo)

Permission: headsplus.maincommand.headinfo

Usage (view): /headsplus headinfo view [Name|Lore|Mask] [Page] Description: Displays information about a specific head.

Usage (set): /headsplus headinfo set <Chance|Price|Display-name|Interact-name> Description: Sets a specified value about the head.

Usage (add): /headsplus headinfo add <Name|Mask|Lore> <Value|Effect> [Colour|Amplifier] Description: Adds a value to lore/name for a head.

Usage (remove): /headinfo remove <Name|Mask|Lore> [Colour] Description: Removes a value from the lore/name for a head.