# Currency Plugins
List of currency plugins supported by ExcellentShop to use in your shops and auctions:
* `Vault` - With a compatible Economy plugin allows to use it as a currency.
* `PlayerPoints` - Uses points from the [PlayerPoints](https://www.spigotmc.org/resources/playerpoints.80745/) plugin.
* `GamePoints` - Uses points from the [GamePoints](https://www.spigotmc.org/resources/84121/) plugin.
* `GemsEconomy` - Use currencies from the [GemsEconomy](https://www.spigotmc.org/resources/95658/) plugin.

# ChestShop

## WorldGuard
In ChestShop `settings.yml` you can enable option for shop creation in player claims only. This setting will override the flag value in any region. So you have to either disable that option or remove **WorldGuard** from the list of claim plugins to use flags below.

**Region Flags:**
* `chest-shop-create [deny/allow]` - Allow/Disallow Chest Shop creation in region.

## Lands, GriefPrevention
In ChestShop `settings.yml` there is an option called `In_Player_Claims_Only.Enabled`. When enabling this option, players can create shops only inside their own claims of these plugins.