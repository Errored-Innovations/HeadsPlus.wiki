# HeadsPlus v7 

Despite my almost endless inactivity, version 7.0.0 of HeadsPlus is right around the corner. But, what should we expect? How much longer will it take? And after it, what do we expect?

### Contents:
- About
- Planned features
- Following projects

## About

HeadsPlus, as many people know, is my first major plugin on Spigot that I released late April in 2017. For those two years, I've managed to keep less-than-weekly updates rolling including bug fixes, new features, and several improvements ranging from performance to configuration.

However, since the start of September when I first entered my A-Levels, I became too burned out to work on the plugin at all, and had to suspend updating it nearly completely. At the same time, there are three other projects I'm developing. These ones being namely HeadsPlusCREATION (Premium), ProjectPG SE-0 (Premium) and MailingManager (Free). Not to mention that recently, my laptop had its hinge snapped, so I'm typing this up on my mum's laptop, which doesn't have an IDE or even a Minecraft launcher, so I can't work on the plugin right now. (I'm still able to use it, but I'm away on holiday currently, and I ended up deciding to not take it with me to work on my projects)

HeadsPlus v7 is what I'm naming my final "major" update of them all, but I'll be continuing to fix bugs, improve performance and actually add in any new features that people are suggesting after this. However, it won't be on the same level as this. I won't suddenly vanish from Spigot, I'll always be here, working on my other projects instead. 

And to just add some hype for HeadsPlusCREATION - the premium spin-off of HeadsPlus - I'm adding some features from said plugin into HeadsPlus. 

Let me begin...

## Features
### PHASE-1

- Animated heads will become a thing, however the feature itself will be closely monitored in case of any concerns in performance. 
  - This will include both inside the inventory or placed on the ground.
  - Animation will also try to be as fail-safe as possible, and will halt if it notices any TPS drops below 15.00, or any other value configured.
- heads.yml will be reset completely to allow easier configuration for masks, heads themselves, the new animations feature and rings.
  - There will be a section in the config - namely `heads` - that will be dedicated to creating unique heads to be used in mob drops, crafting and so on.
  - In this `heads` section, you will have a layout similar to this:
###   
    heads:
        head1:
            head-id: @section_name
            selling-price: 10
            display-name: &8[&6Cool Mask&8]
            lore:
            - Some lore!
            chance: 10
- - `head1` is the ID of which we will use in the config.
  - `head-id` is either a player's name to be used in the head (e.g. `Thatsmusic99`), or if it begins with a `@` sign, it will point to either a head in customheads.yml or to a **head bundle**, where `section` is the name of the bundle, and `name` is the name of the head inside that bundle. Head bundles will be better explained further in this list of features.
  - `selling-price` indicates that the head can be sold using /sellhead. If the price of it is set to 0.0, it will not appear in said menu.
  - `display-name` sets the display name for the head. Kind of self-explanatory.
  - `lore` creates an item lore for the head. 
  - `chance` returns the chance of a head falling from an entity (if it comes from a mob).
##
- - Another section is named `accessories`, of which are used in creating masks and rings.
  - In case you weren't already aware, masks come into effect when being worn on your head, however, rings are a new feature to be added in v7, and can be activated just by holding them in your inventory.
  - In which case, here's a snippet of the section for masks:
###
    accessories:
        mask1:
            heads:
            - head1
            - head2
            type: MASK
            animate-whilst-worn: true
            effects:
            - SPEED,1
            - RESISTANCE,2
- - `mask1` is the ID of the accessory that we will use when applying them in mob drops/crafting.
  - `heads` is the kind of heads created that will have the properties provided.
  - `type` is the type of accessory we want - it can be either MASK or RING.
  - `animate-whilst-worn` means the accessory will have its animations played whilst being worn (correctly).
  - `effects` lists the effects that the accessory will apply. This is done in the format `EFFECT,AMPLIFIER`. Please not that amplifier `0` means `1` when applying the actual effect, so to receive Speed II, you want `SPEED,1`.
##
- - The third section is `mobs`, of which handles the drops from mobs themselves.
  - The concept is similar to the old heads.yml format:
###
    mobs:
        blaze:
        - mask1