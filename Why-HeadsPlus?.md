firstly because I couldn't find any damn good heads plugins so I made my own

# Introduction
Okay, the first point there was kind of a joke, but it was quite literally the reason I made this plugin - my server used to use a different plugin that used head drops, however over time the performance of this plugin degraded as Minecraft churned up more and more new updates, eventually making it useless. Another problem was that the textures of the heads never seemed to apply, leading me to search for a different solution... which I did, three bloody years later.

So, what actually sets the different heads plugins apart within the Spigot community, and would HeadsPlus be the right one for you?

## Contents
- [Mob Drops](https://github.com/Thatsmusic99/HeadsPlus/wiki/Why-HeadsPlus%3F#mob-drops)
- 

## Mob drops
One of the very first features of HeadsPlus was the ability to get head drops from mobs, which has grown in multiple ways to become more extensive and configurable, far more compared to other plugins.

Unlike many heads plugins, HeadsPlus takes into account the conditions of an entity itself, and does this for all entities. For example, you have several genes of pandas including the playful, lazy and worried gene, where each panda has a separate texture for those genes. With this example, HeadsPlus takes in the panda's gene and returns the head which is used for this gene. Other examples include parrots, cats, llamas and many more!

In addition to this, HeadsPlus also has a double-condition system for bees and villagers, meaning it can take in multiple conditions - for bees, this is whether the bee is angry or not, and also whether the bee has pollen. For villagers in versions 1.14 and above, this considers the profession of the villager and also the biome they're in. However, to cut down config size, this is not in the configuration by default and will be made available in the future on Github.

Another important feature in HeadsPlus's mob drops is also that they use a mixture of MHF heads (officially created by Mojang to cater towards map creators) but also custom textures which are uploaded onto Minecraft as skins originally. Because Mojang allows these textures to be added onto player heads, you're not just restricted to MHF heads and other player heads which are hard to find and also prone to changing; custom textures stay with you forever, no matter what. Unless Mojang removes them, which I doubt happens on a regular basis.

HeadsPlus also supports the looting enchantment, meaning that either head drop chances are increased or head drop numbers are increased.

Whilst mob drops are clearly highlighted quite a lot, I would also like to note that players are able to drop their heads as well when they die. However, it is often recommended to make it so that a killer is required for the head to drop, otherwise, you open yourself to potential exploits whilst the selling feature is enabled.

Does all of this sound fairly daunting? Don't worry; a lot of this is automatically set up for you, including all the textures, chances, prices and looting enchantment support (which is enabled by default). So just install the plugin, let it set itself up, and unless you want to make some changes to parts of the configuration, you're good to go!

In the future, I am looking to provide MythicMobs support. In HeadsPlus's future premium spin-off, HeadsPlusCREATION, head drops are expected to have a lot more decoration such as particles, animation and coloured glow, where some of these features may also appear in HeadsPlus.

The configuration file that handles the majority of this is called heads.yml, which is renamed to mobs.yml in v6.10.