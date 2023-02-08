# Currency Plugins
List of currency plugins supported by ExcellentShop to use in your shops and auctions:
* `Vault` - With a compatible Economy plugin allows to use it as a currency.
* `PlayerPoints` - Use points from the [PlayerPoints](https://www.spigotmc.org/resources/playerpoints.80745/) plugin.
* `GamePoints` - Use points from the [GamePoints](https://www.spigotmc.org/resources/84121/) plugin.
* `GemsEconomy` - Use currencies from the [GemsEconomy](https://www.spigotmc.org/resources/95658/) plugin.
* `EliteMobs` - Use coins from the [EliteMobs](https://www.spigotmc.org/resources/40090/) plugin.

# Virtual Shop

## Citizens
You can assign your Virtual Shop to be opened when clicking on NPCs. This can be done using the in-game editor: `/shop editor`.  
Also, you can add a [Trait](https://github.com/nulli0n/ExcellentShop-spigot/wiki/Citizens-Traits) for the Virtual Shop main menu.

# Chest Shop

## WorldGuard
In ChestShop `settings.yml` you can enable option for shop creation in player claims only. This setting will override the flag value in any region. So you have to either disable that option or remove **WorldGuard** from the list of claim plugins to use flags below.

**Region Flags:**
* `chest-shop-create [deny/allow]` - Allow/Disallow Chest Shop creation in region.

## Lands, GriefPrevention
In ChestShop `settings.yml` there is an option called `In_Player_Claims_Only.Enabled`. When enabling this option, players can create shops only inside their own claims of these plugins.

# Auction

## Citizens 
You can add a [Trait](https://github.com/nulli0n/ExcellentShop-spigot/wiki/Citizens-Traits) for the Auction main menu.