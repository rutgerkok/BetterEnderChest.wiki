### Do I need the converter?
Only if you are removing this plugin. Since BetterEnderChest 0.10 it's no longer needed when you are installing the plugin.

### I want to have a public chest only, and no private chests. How can I do that?
Enable the public chests in the config file, and, if you have Lockette or LWC installed, don't add the Ender Chest to the custom block list of those plugins. Now it is impossible to open the private chests.

### I want to have more than 6 rows / more or less columns / scrollbars. Could you implement that?
No. Client limitation. I also cannot at scrollbars as in the creative menu. Some "page control buttons" like you may have seen in other plugins are possible, but I'm not going to implement it. ([Pull requests](/rutgerkok/betterenderchest/pulls) are always welcome :) )

However, more than 6 rows are already possible, you just get some visual bugs. I haven't really found a limit yet but for BetterEnderChest I have set the limit at [20 rows](http://dev.bukkit.org/bukkit-plugins/ender-chest/images/1-too-many-rows/).

### Why does this plugin need an update on almost every Minecraft update?
I need to get access to the NBT in the item stacks to save and load them properly. There's no API in Bukkit for this, so I need to bypass it, which breaks the plugin on almost every Minecraft update. Yes, I can get all properties from items using Bukkit's ItemMeta API, but for every metadata feature (enchantments, books, colors, custom names and lore and a lot more) I would need to manually add support. Back when there weren't that many items with metadata (in Minecraft 1.2.5) I actually used this approach, but it became too much of a hassle. Using NBT also guarantees that either everything or nothing (in which case the Ender Chests won't even open), is saved and nothing in between.

### Can this plugin be used with Multiverse-inventories/MultiInv/etc.?
Yes, this plugin also has support for world groups. The plugin will automatically copy the group structure when it is run for the first time. You can modify the group structure in BetterEnderChest afterwards, see the [[Multiworld guide]].

### Promoted users have a larger Ender Chest. Will they lose items when I demote them?
No. When the demoted *owner* opens his/her Ender Chest, BetterEnderChest will simply throw all items on the ground that don't fit anymore.

### Why does the plugin have it's own file format?
Originally, back in the Minecraft 1.3 snapshots, there was one public Ender Chest. This plugin would make Lockette/LWC protected Ender Chests private. It had to save the Ender Chests somewhere, so I made a NBT saver and loader.

Jeb then made the Ender Chests private. I decided that I could still make this an useful plugin. I made a list of features that I would like to have. One of them was larger Ender Chests for certain players (I had already implemented this as a global option). This feature would still require separate chest saving.
Having my own save/load system made it also easier for me to work with offline players. And later on, I could add the "different Ender Chest inventories for different world groups"-feature.

There are also some downsides. The original implementation saved all chests at once, which could be quite slow for >20 loaded chests. And there is always the risk of having some bug that prevents loading or saving. And of course, there is the importing/exporting thing.

Still, I think that it is worth it.

### What are the upcoming features? Can you add this?
I still want to add MySQL support. I don't have any other features planned at the moment, but feel free to request them.