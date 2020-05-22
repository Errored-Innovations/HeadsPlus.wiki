A full list of permissions in the plugin, to put it simply...

Contents:
- [Wildcard permissions](https://github.com/Thatsmusic99/HeadsPlus/wiki/Permissions#wildcard-permissions)
- [Feature permissions](https://github.com/Thatsmusic99/HeadsPlus/wiki/Permissions#feature-permissions)
- [Main command permissions](https://github.com/Thatsmusic99/HeadsPlus/wiki/Permissions#main-command-permissions)
- [Debug permissions](https://github.com/Thatsmusic99/HeadsPlus/wiki/Permissions#debug-permissions)
- [Head Info permissions](https://github.com/Thatsmusic99/HeadsPlus/wiki/Permissions#head-info-permissions)
- [XP permissions](https://github.com/Thatsmusic99/HeadsPlus/wiki/Permissions#xp-permissions)
- [Bypass permissions](https://github.com/Thatsmusic99/HeadsPlus/wiki/Permissions#bypass-permissions)
- [Misc. permissions](https://github.com/Thatsmusic99/HeadsPlus/wiki/Permissions#misc-permissions)

# Wildcard permissions
### `headsplus.*`
**Description:** Provides access to every single HeadsPlus feature.  
**Default:** false  
**NOTE:** This will not provide access to the /hp headinfo, /hp debug and /hp xp subcommands.

***

### `headsplus.maincommand.*` 
**Description:** Wildcard permission for HeadsPlus subcommands.  
**Default:** OP  
**NOTE:** This will not provide access to the /hp headinfo, /hp debug and /hp xp subcommands.

***

### `headsplus.bypass.*` 
**Description:** Allows you to bypass the possible restrictions in HP.    
**Default:** false

***

### `headsplus.maincommand.debug.*`
**Description:** Provides access to HP's debugging subcommands.  
**Default:** false  
**NOTE:** Please do not assign this permission unless you know what you're doing; it is best you restrict use to these commands in the console.

***

### `headsplus.maincommand.headinfo.*`
**Description:** Provides access to HP's headinfo subcommands.  
**Default:** false  
**NOTE:** Please do not assign this permission unless you know what you're doing; it is best you restrict use to these commands in the console.

***

### `headsplus.maincommand.xp.*`
**Description:** Provides access to HP's XP subcommands.
**Default:** false  
**NOTE:** Please do not assign this permission unless you know what you're doing; it is best you restrict use to these commands in the console.

***

# Feature permissions
### `headsplus.craft` 
**Description:** Allows players to craft heads.  
**Default:** true

***

### `headsplus.head` 
**Description:** Allows players to use /head.  
**Default:** true

***

### `headsplus.head.others`
**Description:** Allows players to use /head and give heads to other players via this command.
**Default:** OP

***

### `headsplus.challenges` 
**Description:** Allows players to use /hpc.  
**Default:** true

***

### `headsplus.leaderboards` 
**Description:** Allows players to use /hplb.  
**Default:** true

***

### `headsplus.maincommand`
**Description:** Allows players to use the main /hp command and review the help menu, which will display commands based on their permissions.  
**Default:** false

***

### `headsplus.heads` 
**Description:** Allows players to use /heads.  
**Default:** true

***

### `headsplus.sellhead` 
**Description:** Allows players to use /sellhead.  
**Default:** true

***

### `headsplus.sellhead.gui`
**Description:** As long as it is enabled, you are allowed to use the /sellhead GUI.  
**Default:** true

***

### `headsplus.myhead`
**Description:** Allows players to use /myhead.
**Default:** true

***

# Main command permissions

### `headsplus.maincommand.blacklist.add` 
**Description:** Allows a player to add a head to the blacklist.  
**Default:** OP

***

### `headsplus.maincommand.blacklist.delete` 
**Description:** Allows a player to remove a head from the blacklist.  
**Default:** OP

***

### `headsplus.maincommand.blacklist.list`
**Description:** Lists blacklisted heads.  
**Default:** OP

***

### `headsplus.maincommand.blacklist.toggle` 
**Description:** Allows a player to toggle the blacklist on and off.  
**Default:** OP

***

### `headsplus.maincommand.blacklistw.add`
**Description:** Allows a player to add a world to the world blacklist.  
**Default:** OP

***

### `headsplus.maincommand.blacklistw.delete` 
**Description:** Allows a player to remove a world from the world blacklist.  
**Default:** OP

***

### `headsplus.maincommand.blacklistw.list` 
**Description:** Lists blacklisted worlds.  
**Default:** OP

***

### `headsplus.maincommand.blacklistw.toggle`
**Description:** Allows a player to toggle the world blacklist on and off.  
**Default:** OP

***

### `headsplus.maincommand.whitelist.add` 
**Description:** Allows a player to add a head to the whitelist.  
**Default:** OP

***

### `headsplus.maincommand.whitelist.delete` 
**Description:** Allows a player to remove a head from the whitelist.  
**Default:** OP

***

### `headsplus.maincommand.whitelist.list` 
**Description:** Lists whitelisted heads.  
**Default:** OP

***

### `headsplus.maincommand.whitelistw.add` 
**Description:** Allows a player to add a world to the world blacklist.  
**Default:** OP

***

### `headsplus.maincommand.whitelistw.delete`
**Description:** Allows a player to remove a world from the world whitelist.  
**Default:** OP

***

### `headsplus.maincommand.whitelistw.list` 
**Description:** Lists whitelisted worlds.  
**Default:** OP

***

### `headsplus.maincommand.whitelistw.toggle` 
**Description:** Allows a player to toggle the world whitelist on and off.  
**Default:** OP

***

### `headsplus.maincommand.whitelistw.toggle` 
**Description:** Allows a player to toggle the whitelist on and off.  
**Default:** OP

***

### `headsplus.maincommand.info` 
**Description:** Displays plugin information.  
**Default:** true

***

### `headsplus.maincommand.reload` 
**Description:** Allows you to reload the plugin.  
**Default:** OP

***

### `headsplus.maincommand.profile` 
**Description:** Allows a player to view their HeadsPlus profile.  
**Default:** true

***

### `headsplus.maincommand.profile.others` 
**Description:** Allows a player to view other players' profiles.  
**Default:** OP

***

### `headsplus.maincommand.complete` 
**Description:** Allows you to complete a challenge using /hp complete <Challenge name>.
**Default:** OP

***

### `headsplus.maincommand.complete.others`
**Description:** Allows you to complete challenges for other players.  
**Default:** OP

***

# Debug Permissions

### `headsplus.maincommand.debug` 
**Description:** Gives you access to the /hp debug subcommand, but does grant you access to each permission alone.  
**Default:** OP

***

### `headsplus.maincommand.debug.dump`
**Description:** Allows you to create a debug report using /hp debug dump.
**Default:** false

***

### `headsplus.maincommand.debug.player`
**Description:** Allows you to create a debug report regarding a player using /hp debug player <Player>.  
**Default:** false

***

### `headsplus.maincommand.debug.head`
**Description:** Allows you to create a debug report regarding a head using /hp debug head whilst holding that head in your hand.  
**Default:** false

***

### `headsplus.maincommand.debug.clearim`
**Description:** Clears inventory data regarding a player, but is currently considered a void action and may be removed in the near future.  
**Default:** false

***

### `headsplus.maincommand.debug.item`
**Description:** Allows you to create a debug report regarding an item using /hp debug item whilst holding that item in your hand.  
**Default:** false

***

### `headsplus.maincommand.debug.delete`
**Description:** Allows you to delete a player's data using /hp debug delete <Player>.  
**Default:** false

***

### `headsplus.maincommand.debug.save`
**Description:** Allows you to save any data stored in memory to their designated .json files.  
**Default:** false

***

### `headsplus.maincommand.debug.transfer`
**Description:** Allows you to use the transfer subcommand to switch data storage over from .json to MySQL (currently not vice versa).  
**Default:** false

***

### `headsplus.maincommand.debug.fix`
**Description:** Allows you to use the /hp debug fix subcommand, allowing you to assign the required metadata to a head in order to make it sellable.  
**Default:** false

***

# Head Info permissions

### `headsplus.maincommand.headinfo` 
**Description:** Allows you to use the /hp headinfo subcommand.  
**Default:** OP

***

### `headsplus.maincommand.headinfo.view`
**Description:** Allows you to view information about a (mob) head.  
**Default:** false

***

### `headsplus.maincommand.headinfo.set`
**Description:** Allows you to set information about a (mob) head.  
**Default:** false

***

### `headsplus.maincommand.headinfo.add`
**Description:** Allows you to add information about a (mob) head.  
**Default:** false

***

### `headsplus.maincommand.headinfo.remove`
**Description:** Allows you to remove information about a (mob) head.
**Default:** false

***

# XP Permissions
### `headsplus.maincommand.xp` 
**Description:** Allows you to use the /hp xp subcommand.  
**Default:** OP

***

### `headsplus.maincommand.xp.add`
**Description:** Allows you to give XP to a player.  
**Default:** false

***

### `headsplus.maincommand.xp.subtract`
**Description:** Allows you to take XP from a player.  
**Default:** false

***

### `headsplus.maincommand.xp.view`
**Description:** Allows you to see the XP of another player.  
**Default:** false

***

### `headsplus.maincommand.xp.reset`
**Description:** Allows you to reset a player's XP.  
**Default:** false

***

# Bypass Permissions

### `headsplus.bypass.blacklist` 
**Description:** Bypasses the blacklist.  
**Default:** false

***

### `headsplus.bypass.blacklistw` 
**Description:** Bypasses the world blacklist.  
**Default:** false

***

### `headsplus.bypass.whitelist` 
**Description:** Bypasses the whitelist.  
**Default:** false

***

### `headsplus.bypass.whitelistw` 
**Description:** Bypasses the world whitelist.  
**Default:** false

***

### `headsplus.bypass.cost`
**Description:** Bypasses the costs in /heads.
**Default:** false

NOTE: Remember you can negate some of these permissions for OPed users.

***

# Misc. Permissions

### `headsplus.help.viewperms`
**Description:** Allows you to view permissions in /hp help.  
**Default:** OP

***

### `headsplus.death.ignore`
**Description:** Allows you to ignore death messages when a player drops their head.  
**Default:** false

***

### `headsplus.notify` 
**Description:** Notifies players if a new update is available.  
**Default:** OP