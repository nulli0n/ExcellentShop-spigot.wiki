# Virtual Shop
* `excellentshop.virtual` - Full access to Virtual Shop module
    * `excellentshop.virtual.mainmenu` - Access to main shop menu.
    * `excellentshop.virtual.shop.*` - Access to all module shops.
    * `excellentshop.virtual.cmd` - Access to all module commands.
        * `excellentshop.virtual.cmd.open` - Access to /shop open command. 

# Chest Shop
* `excellentshop.chestshop` - Full access to Chest Shop module
    * `excellentshop.chestshop.cmd` - Access to all module commands.
        * `excellentshop.chestshop.cmd.list` - Access to /chestshop list command.
        * `excellentshop.chestshop.cmd.search` - Access to /chestshop search command. 
    * `excellentshop.chestshop.teleport` - Allows to teleport to your own shops.
    * `excellentshop.chestshop.teleport.others` - Allows to teleport to other player shops.
    * `excellentshop.chestshop.create` - Allows to create chest shops.
    * `excellentshop.chestshop.remove` - Allows to remove your own shops.
    * `excellentshop.chestshop.remove.others` - Allows to remove other player shops.
    * `excellentshop.chestshop.type.*` - Allows to create any type shops.
        * `excellentshop.chestshop.type.player` - Allows to create player shops.
        * `excellentshop.chestshop.type.admin` - Allows to create admin shops.
    * `excellentshop.chestshop.editor.type` - Allows to change shop type in editor.
    * `excellentshop.chestshop.editor.product.currency` - Allows to change currency of a shop product.
    * `excellentshop.chestshop.editor.product.price` - Allows all price operations of a shop product.
        * `excellentshop.chestshop.editor.product.price.randomizer` - Allows to set up a price randomizer for a shop product.
        * `excellentshop.chestshop.editor.product.price.negative` - Allows to set a negative price for a shop product.

# Auction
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