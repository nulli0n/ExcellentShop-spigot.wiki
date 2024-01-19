# 🛠 Plugin
* `excellentshop.*` - Access to all the plugin functions and modules.
    * `excellentshop.command` - Access to all the main plugin commands.
    * `excellentshop.command.currency` - Access to the **/excellentshop currency** command (without sub-commands).
        * `excellentshop.command.currency.give` - Access to the **/excellentshop currency give**.
        * `excellentshop.command.currency.take` - Access to the **/excellentshop currency take**.
        * `excellentshop.command.currency.create` - Access to the **/excellentshop currency create**.
    * `excellentshop.command.reload` - Access to the **/excellentshop reload**.

# 🛒 Virtual Shop
* `excellentshop.virtual.*` - Full access to the Virtual Shop module
    * `excellentshop.virtual.shop.*` - Access to all Virtual Shops.
        * `excellentshop.virtual.shop.[shopId]` - Access to specified Virtual Shop.
    * `excellentshop.virtual.command.*` - Access to all the Virtual Shop commands.
        * `excellentshop.virtual.command.editor` - Access to the **/virtualshop editor** command.
        * `excellentshop.virtual.command.open` - Access to the **/virtualshop open** command.
        * `excellentshop.virtual.command.menu` - Access to the **/virtualshop menu** command.
        * `excellentshop.virtual.command.sellmenu` - Access to the **Sell Menu** command(s).
        * `excellentshop.virtual.command.sellall` - Access to the **Sell All** command(s).
        * `excellentshop.virtual.command.sellhand` - Access to the **Sell Hand** command(s).
        * `excellentshop.virtual.command.shop` - Access to the **Shop Shortcuts** commands.
    * `excellentshop.virtual.bypass.*` - Bypasses all Virtual Shop restrictions.
        * `excellentshop.virtual.bypass.worlds` - Allows to use shops in any world.
        * `excellentshop.virtual.bypass.gamemode` - Allows to use shops in any gamemode.

# 📦 Chest Shop
* `excellentshop.chestshop.*` - Full access to Chest Shop module.
    * `excellentshop.chestshop.command.*` - Access to all the Chest Shop commands.
        * `excellentshop.chestshop.command.list` - Access to the **/chestshop list** command.
        * `excellentshop.chestshop.command.browse` - Access to the **/chestshop browse** command. 
        * `excellentshop.chestshop.command.open` - Access to the **/chestshop open** command. 
        * `excellentshop.chestshop.command.bank` - Access to the **/chestshop bank** command. 
        * `excellentshop.chestshop.command.bank.others` - Access to the **/chestshop bank** command on other players. 
    * `excellentshop.chestshop.teleport` - Allows to teleport to your own shops.
    * `excellentshop.chestshop.teleport.others` - Allows to teleport to other player shops.
    * `excellentshop.chestshop.create` - Allows to create chest shops.
    * `excellentshop.chestshop.remove` - Allows to remove your own shops.
    * `excellentshop.chestshop.remove.others` - Allows to remove other player shops.
    * `excellentshop.chestshop.edit.others` - Allows to edit other player shops.
    * `excellentshop.chestshop.type.*` - Allows to create any type shops.
        * `excellentshop.chestshop.type.player` - Allows to create player shops.
        * `excellentshop.chestshop.type.admin` - Allows to create admin shops.
    * `excellentshop.chestshop.price.*` - Allows all price operations of a shop product.
        * `excellentshop.chestshop.price.flat` - Allows to use Flat produce price.
        * `excellentshop.chestshop.price.float` - Allows to use Float produce price.
        * `excellentshop.chestshop.price.dynamic` - Allows to use Dynamic produce price.
    * `excellentshop.chestshop.bypass.*` - Bypasses all ChestShop restrictions.
        * `excellentshop.chestshop.bypass.creation.claims` - Allows to create shops outside of your claims.

# ⚖ Auction
* `excellentshop.auction` - Access to all the Auction functions.
* `excellentshop.auction.listing.remove.others` - Allows to remove other player's listings.
* `excellentshop.auction.command` - Access to all the Auction commands.
    * `excellentshop.auction.command.expired` - Access to **/auction expired** command.
    * `excellentshop.auction.command.expired.others` - Access to **/auction expired** command of other players.
    * `excellentshop.auction.command.selling` - Access to **/auction selling** command.
    * `excellentshop.auction.command.selling.others` - Access to **/auction selling** command of other players.
    * `excellentshop.auction.command.unclaimed` - Access to **/auction unclaimed** command.
    * `excellentshop.auction.command.unclaimed.others` - Access to **/auction unclaimed** command of other players.
    * `excellentshop.auction.command.history` - Access to **/auction history** command.
    * `excellentshop.auction.command.history.others` - Access to **/auction history** command of other players.
    * `excellentshop.auction.command.open` - Access to **/auction [open]** command.
    * `excellentshop.auction.command.sell` - Access to **/auction sell** command.
* `excellentshop.auction.currency` - Allows to use all enabled currencies on Auction.
    * `excellentshop.auction.currency.[currencyId]` - Allows to use specified currency on Auction.
* `excellentshop.auction.bypass` - Bypass all the plugin restrictions.
    * `excellentshop.auction.bypass.listing.tax` - Bypass listing taxes.
    * `excellentshop.auction.bypass.listing.price` - Bypass listing price limits.
    * `excellentshop.auction.bypass.disabled_worlds` - Bypass world restrictions to use Auction.
    * `excellentshop.auction.bypass.disabled_gamemodes` - Bypass GameMode restrictions to add items on Auction.