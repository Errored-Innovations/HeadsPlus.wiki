# Configuring HeadsPlus's main config

Whilst the others may be more straightforward, the main config, config.yml, isn't so straightforward. There are so many options and features that may change the plugin completely - perks and mechanics, dear GOD. But fear not - we've got you covered.

Contents:
- [Blacklisting](https://github.com/Thatsmusic99/HeadsPlus-Archived/wiki/Basic-Configuration#section-1-blacklist)
- [Whitelisting](https://github.com/Thatsmusic99/HeadsPlus-Archived/wiki/Basic-Configuration#section-2-whitelist)
- [MySQL setup](https://github.com/Thatsmusic99/HeadsPlus-Archived/wiki/Basic-Configuration#section-3-mysql)
- [Theme colours](https://github.com/Thatsmusic99/HeadsPlus-Archived/wiki/Basic-Configuration#section-4-theme-colours)
- [Perks](https://github.com/Thatsmusic99/HeadsPlus-Archived/wiki/Basic-Configuration#section-5-perks)
- [Mechanics](https://github.com/Thatsmusic99/HeadsPlus-Archived/wiki/Basic-Configuration#section-6-mechanics)
- [Addhead](https://github.com/Thatsmusic99/HeadsPlus-Archived/wiki/Basic-Configuration#section-7-addhead)

## Section 1: Blacklisting

This is what handles the blocking of heads or events.

Section "default" is what stops specific heads being given. For example:

    blacklist:
        default:
            enabled: true
            list: 
            - Thatmusic99

Whilst "enabled" (meaning the blacklist is on) is true, the head of player "Thatsmusic99" can't be retrieved from /head.

Section "world" stops heads from dropping and being dropped in that specified world.

    blacklist:
        world:
            enabled: true
            list: 
            - pvp

In the world called "pvp", heads cannot be dropped or crafted.
## Section 2: whitelist

This is the part of the plugin that restricts players to certain heads only they can use. You simply set it up in the same way you would as the blacklist, e.g:

    whitelist:
        default:
            enabled: true
            list: 
            - Thatmusic99

Whilst "enabled" is true, the head of player "Thatsmusic99" is the only head that can be retreived from /head.

Similarly for the world section:

    whitelist:
        world:
            enabled: true
            list: 
            - pvp

The world "pvp" is the only world that can drop heads and allow them to be crafted.
## Section 3: mysql

If you're familiar with MySQL, you're capable of storing data that HeadsPlus uses in your server's database(s). This will be able to store the data the plugin stores in a database other than the files that data is saved to by default.

It's pretty straightfoward overall:

### host 

The name of the database's host, e.g "localhost". Option "port": The port for the database, e.g 3306. 
### database

The name of the database that the data is being saved to. 
### username 

The name of the user that will allow the plugin to access the server database. 
### password 

The password that grants access to the user mentioned above. 
### enabled 

Decides whether the plugin should use MySQL or not.
## Section 4: theme-colours

Theme colours change the colours that come up in the help menu or head info menu and such. You shouldn't change the "plugin-theme-dont-change" option, otherwise your theme won't change!

You can either customise the themes yourself, or choose from the pre-made themes made (check further down for setting themes up):

- Classic
- Coal
- Iron
- Ruby
- Diamond
- Emerald
- Amethyst
- Ocean
- Beehive
- Nether
- Sapphire

## Section 5: Perks

Just before I get onto the boring mechanics - let's have some fun with the perks!
### sell-heads

Allows heads to be sold. If disabled, /sellhead will be disabled too.
### drop-heads

Allows heads to be dropped from all mobs that have the option enabled. Chances/head options are configured in heads.yml.
### ignore-players

If players are added to this list, that means their head won't be dropped regardless of chance.
### craft-heads

Allows heads to be crafted, and to avoid heavy exploiting, it is disabled by default. Just to give you an idea of what these exploits are, here they include crafting the heads in creative mode and then selling them.

Remember this DOESN'T DISABLE CRAFTING! The recipes will still be loaded.
### disable-crafting

Decides whether the plugin will load head recipes or not. If this is set to true, recipes won't load until the server restarts and the option is set to false by default.
### heads-selector

This will either enable or disable the use of /heads, but not ignore headsx.yml if you use custom heads in heads.yml or similar.
### challenges

Enables and disables /hpc (challenges).
### leaderboards

Enables and disables /hplb (leaderboards). This will not stop the plugin from counting up plugin activity, however, such as head drops, crafting and selling.
### levels

Enables and disables the plugin leveling system. Levels are based on how much XP you receive for using the plugin's features.
### player-death-messages

Enables and disables death messages being posted when a player drops their head after death.
### death-messages

The actual messages used for death messages when a player loses their head. Use {player} as a placeholder for the dead player, and {killer} for the player who killed them.
### smite-player-if-they-get-a-head

This was an April Fool's joke but the name says it all. I'm being serious. It does work. Trust me. For some reason I never got rid of it.
### mask-powerups

Allows mask effects to be applied when you place a specific mob's head on your head. Effects can be modified in heads.yml.
## Section 6: Mechanics

### larger-menus

Increases capacity of heads, challenges and sellhead menu. (Needs fixing?)
### theme

Sets the theme for the plugin, aka changing the colours of things such as the help menu.

Available themes include:

- CLASSIC
- COAL
- IRON
- RUBY
- DIAMOND
- EMERALD
- AMETHYST
- OCEAN
- BEEHIVE
- NETHER
- SAPPHIRE

### update

Manages the update checker. "Check" will check for an update in general and send a notification in console when an update is available. "Notify" will actually notify players in game who have the permission "headsplus.notify".
### allow-looting-enchantment

Decides whether to allow the looting enchantment to affect how many heads an entity drops on death.
### looting: ignored-entities

If the looting enchantment is enabled, you can choose some entities to ignore, e.g player heads.
### stop-placement-of-sellable-heads

Stops players from placing sellable/HeadsPlus heads. If you place a head and break it again, it is no longer sellable.
### sellhead-gui

Decides whether to use the sellhead GUI when typing /sellhead or to just sell the heads in your hand.
### debug: create-debug-files

When an error is thrown, it decides whether to create a debug file that can be sent to the author of the plugin. You can submit debug reports in the plugin discussion or Discord (NOT REVIEWS)
### debug: print-stacktraces-in-console

If true, all stacktraces caused by errors will be printed in the console.
### debug: console - debugging

Decides whether to enable debugger mode in the console, which will display information about the plugin's general activity as the server is running.
### debug: console - level

The level at which the debugging is enabled - level 1 being the least detailed, level 3 being the most.
### anvil-menu-search

Decides whether to enable the anvil GUI when searching for heads in the heads selector. This can cause issues, so it is disabled by default and replaced with the currently more reliable option: using the chat box.
### mythicmobs

Decides whether to not drop heads if an entity comes from MythicMobs - meaning that if it is a MM mob, it won't drop heads.

## Section 7: Autograb

Autograb was an interesting feature introduced by jascotty2, of which meant your players' heads could be added to customheads.yml. Options include:

### enabled

Decides whether the feature should grab players' heads as soon as they join.
### add-as-enabled

When the player's head is added to customheads.yml, it can also come up in /heads.
### section

Decides the section as to where the player's head goes in customheads.yml.
### title

Decides the title of the created section.
### price

Decides the default price of the player's head.