![](https://i.imgur.com/4DjCHmg.png)
# Welcome!

Here lies the guide to HeadsPlus, an advanced heads plugin of which aims to fill in the gaps that many other plugins have previously failed to manage. The documentation here on Github continues to be a work in progress, however it is starting to take final shape and I hope it can be of some sort of use to everyone visiting.

## Requirements
➤ Your server version must be a minimum of 1.8 to a maximum of 1.15.2 (last updated: 09/04/2020). HeadsPlus will always be primarily tested on the latest version, which is 1.15.2, so any bugs on older versions are less likely to be caught and rely on your input.

➤ 1.7.10 is out of the question. No. Please update your server. In addition to this point, skulls were made more effective and useful in 1.8, whilst the system for them in 1.7.10 and older was awful.

➤ A Java version of 8 or later. HeadsPlus is written in Java 8, however it is tested using OpenJDK 11.

➤ If you want to enable the head selling feature, you will need the plugin [Vault](https://dev.bukkit.org/projects/vault) and a second economy plugin which utilises Vault's API. Common examples include Essentials, Ultimate Economy, eWallet and others that can be found in the following link.

➤ You will also need a permissions plugin if you want to assign players to groups when they complete challenges; if you want to host a big and public server too, permission plugins are often considered essential. I personally recommend using [LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/) as it is frequently updated and more accessible compared to other permission plugins.

## Installation

Installing the plugin is like every other plugin you'll ever install:

➤ Download the plugin off [SpigotMC](https://www.spigotmc.org/resources/headsplus-1-8-x-1-15-x.40265/), or one of the snapshots on [Github](https://github.com/Thatsmusic99/HeadsPlus/releases).

➤ Upload the jar file into the plugins folder of your server. If you do not have this folder, it is likely that you either haven't accepted the EULA (which is required before starting your server and is very important!), or you are running a Vanilla server; HeadsPlus runs on Spigot servers and is compatible with hopefully all of the Spigot forks (Paper, Tuinity, TacoSpigot and many more). It is not intended to work on Bukkit, but does have a few fail-safes for Spigot methods, however I cannot guarantee its functionality.

➤ Restart the server, and the plugin will set itself up. 

➤ If you want to allow crafting on your server, please make sure you have all creative mode worlds blacklisted (/hp blacklistwadd \<World name\>), then change "craft-heads" in config.yml (Perks section) to true, then reload the configuration (/hp reload). If you do not blacklist creative mode worlds, you open yourself up to a lot of exploits.

## Support

Including this documentation, we do have several support services for HeadsPlus.

➤ Our primary and most active is on [Discord](https://discord.gg/eu8h3BG), as it is real-time and I often have notifications enabled so I will be able to respond quickly. As of currently, we also share our server with [AdvancedTeleport](https://www.spigotmc.org/resources/advanced-teleport.64139/) ([Niestrat99](https://www.spigotmc.org/members/niestrat99.190540/) and [Thatsmusic99](https://www.spigotmc.org/members/thatsmusic99.318719/)), [AdvancedOreGenerator](https://www.spigotmc.org/resources/advancedoregenerator.51153/) and [ChatPings](https://www.spigotmc.org/resources/chatpings.76261/) ([Niestrat99](https://www.spigotmc.org/members/niestrat99.190540/)). Our Discord is also a small community not only for support, but also to connect with other players and users. Come on and say hello!

➤ I also answer queries and respond to bug reports on HP's [Spigot Discussion Thread](https://www.spigotmc.org/threads/headsplus-1-8-x-1-15-x.237088/), and whilst I do have email notifications enabled so I can respond quickly, this is not always the case. There has even been an instance where I was asked for support and didn't notice it at all until a week later. Regardless, this is a rare occurrence and you are 100% welcome to ask anything there.

➤ If you want to open an issue on Github for what you think could be a bug or want to request a feature, you are free to do so, but please do follow the template and avoid deleting all of it.

## Currently supported languages
➤ English (Thatsmusic99)

➤ Romanian, Română (DariusTK) 

➤ Hungarian, Magyar (Toldi/montlikadani)

➤ Spanish, Español (AlansS53)

➤ German, Deutsch (Niestrat99)

➤ French, Français (Alexisparis007/Cyrix)

➤ Polish, Polski (Gurbiel, Mistermychciak, YouHaveTrouble)

➤ Russian, русский (Stashenko) 

➤ LOLCat (take a guess)

➤ Dutch, Nederlands (Tepoloco)
