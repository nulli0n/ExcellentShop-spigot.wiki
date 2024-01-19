**[]** - Optional, **<>** - Required

# 🛠 Main Plugin
* `/excellentshop [help]` - List of all plugin commands.
* `/excellentshop reload` - Reload the plugin and all modules.

# 🛒 Virtual Shop
The main module command name can be changed in the `/modules/virtual_shop/settings.yml`. By default it's `virtualshop`, or `vshop`.

* `/vshop open <shop> [player]` - Opens specified shop (for specified player).
* `/vshop menu <player>` - Opens main shop menu for specified player.
* `/vshop editor` - Opens in-game editor for Virtual Shop.
* `/vshop reload` - Reload the Virtual Shop module.
* `/sellgui` - Opens Sell GUI. (Command alias configurable)
* `/sellall` - Quickly sell inventory. (Command aliases are configurable)
* `/sellhand` - Quickly sell hand item. (Command aliases are configurable)
* `/shop [shop]` - Quick access to the main menu or specified shop. (Command aliases are configurable)

# 📦 Chest Shop
The main module command name can be changed in the `/modules/chest_shop/settings.yml`. By default it's `chestshop` or `cs`.

* `/chestshop create` - Creates shop in the chest you're looking at.
* `/chestshop remove` - Removes shop from the chest you're looking at.
* `/chestshop open` - Open inventory of the target shop.
* `/chestshop bank [player]` - Open [player's] bank.
* `/chestshop list [player]` - Open GUI with player's shops.
* `/chestshop browse` - Open player shops GUI.
* `/chestshop reload` - Reload the Chest Shop module.

# ⚖ Auction
The main module command name can be changed in the `/modules/auction/settings.yml`. By default it's `auction`, `auc`, or `ah`.

* `/auction [help]` - Display a list of all Auction commands.
* `/auction reload` - Reload the Auction (with configs and database).
* `/auction expired [player]` - Open a GUI with your or speicifed player's expired listings.
* `/auction history [player]` - Open a GUI with your or specified player's sales history.
* `/auction open` - Open main Auction GUI.
* `/auction sell <price>` - Add item you hold on the Auction for specified price.
* `/auction selling [player]` - Open a GUI with your or specified player's active listings.
* `/auction unclaimed [player]` - Open a GUI with your or specified player's unclaimed items.