# Overview
Each currency has it's own config file located in the `/currency/` plugin sub-folder.  
For each supported external currency plugin, a config file will be created automatically on the plugin load in the `/currency/default/` folder.
Currency identifier is the same as currency file name (without extension).

# Available Currencies
A list of plugins/currencies available to be used as a Shop Currency:
* `Exp` - Built-in currency that uses player exp points.
* `Item` - Built-in currency that uses custom items (and you can create your own).
* `Vault` - With a compatible Economy plugin allows to use it as a currency.
* `PlayerPoints` - Use points from the [PlayerPoints](https://www.spigotmc.org/resources/playerpoints.80745/) plugin.
* `GamePoints` - Use points from the [GamePoints](https://www.spigotmc.org/resources/84121/) plugin.
* `GemsEconomy` - Use currencies from the [GemsEconomy](https://www.spigotmc.org/resources/95658/) plugin.

# Custom Item Currency
Item currency config files are located in the `/currency/custom_item/` folder. Here you can create as many item currencies as you want.  
You can also use in-game `/excellentshop currency` command to create an item currency of the item in your hand.