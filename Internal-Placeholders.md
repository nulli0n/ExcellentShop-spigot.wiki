**This is NOT for PlaceholderAPI!**

There are a bunch of placeholders related to certain plugin objects, which you can use in configs and messages.

**Currency Placeholders:**
* `%currency_id%` - Currency unqiue identifier.
* `%currency_name%` - Currency display name.

**Shop Global Placeholders:**
* `%shop_id%` - Shop unique identifier.
* `%shop_name%` - Shop display name.
* `%shop_buy_allowed%` - Displays if shop allows to purchase products.
* `%shop_sell_allowed%` - Displays if shop allows to sell products.
* `%shop_discount_available%` - Displays if shop has an active discount.
* `%shop_discount_amount%` - Displays the discount amount.
* `%shop_discount_timeleft%` - Displays time until the discount is ended.

**Shop Virtual Placeholders:**
* `%shop_permission_required%` - Displays if shop requires permission to use.
* `%shop_permission_node%` - Displays shop permission node.
* `%shop_icon_name%` - Displays shop icon name.
* `%shop_pages%` - Displays amount of shop pages.
* `%shop_view_size%` - Displays shop menu size.
* `%shop_view_title%` - Displays shop menu title.
* `%shop_npc_ids%` - Displays ids of the Citizens NPC attached to this shop.

**Shop Chest Placeholders:**
* `%shop_owner%` - Displays player name of the shop owner.
* `%shop_location_x%` - Displays value of the X coordinate of the shop location.
* `%shop_location_y%` - Displays value of the Y coordinate of the shop location.
* `%shop_location_z%` - Displays value of the Z coordinate of the shop location.
* `%shop_location_world%` - Displays world name of the shop location.
* `%shop_is_admin%` - Displays if shop is an admin shop.

**Product Global Placeholders:**
* `%product_price_buy%` - Displays current product buy price.
* `%product_price_buy_formatted%` - The same as above, but formatted with currency.
* `%product_price_sell%` - Displays current product sell price.
* `%product_price_sell_formatted%` - The same as above, but formatted with currency.
* `%product_price_buy_min%` - Displays the minimal product buy price.
* `%product_price_buy_max%` - Displays the maximal product buy price.
* `%product_price_sell_min%` - Displays the minimal product sell price.
* `%product_price_sell_max%` - Displays the maximal product sell price.
* `%product_discount_allowed%` - Displays if the product price can be affected by shop's discounts.
* `%product_price_random_enabled%` - Displays if the product price is generates randomly.
* `%product_price_random_days%` - Displays the days, when product price is randomized.
* `%product_price_random_times%`- Displays the times, when product price is randomzed between.
* `%product_item_meta_enabled%` - Displays if product respects metadata of the trade item.
* `%product_item_name%` - Displays the display name of product trade item.
* `%product_preview_name%` - Displays the display name of product preview item.

**Product Global Placeholders (with Player context):**
* `%product_price_sell_all%` - Displays sell price depends on player items in inventory.
* `%product_price_sell_all_formatted%` - The same as above, but formatted with currency.
* `%product_limit_buy_available%` - Displays how many of the product player can buy more.
* `%product_limit_sell_available%` - Displays how many of the product player can sell more.

**Product Virtual Placeholders:**
* `%product_commands%` - Displays commands that are executed on product purchase.
* `%product_limit_buy_amount%` - Displays product default buy limit.
* `%product_limit_sell_amount%` - Displays product default sell limit.
* `%product_limit_buy_cooldown%` - Displays product default buy limit expire cooldown.
* `%product_limit_sell_cooldown%` - Displays product default sell limit expire cooldown.

**Product Virtual Placeholders (with Player context):**
* `%product_limit_buy_reset%` - Displays the time before player product purchase limit is expired.
* `%product_limit_sell_reset%` - Displays the time before player product sale limit is expired.

**Auction Listing Placeholders:**
* `%listing_item_name%` - Listing item name.
* `%listing_item_lore%` - Listing item lore.
* `%listing_item_amount%` - Listing item amount.
* `%listing_item_value%` - Listing item Base64 value.
* `%listing_seller%` - Listing seller name.
* `%listing_price%` - Listing price formatted with the listing currency format settings.
* `%listing_date_creation%` - Listing first creation date.
* `%listing_expires_in%` - Time until listing expiration.
* `%listing_deletes_in%` - Time until listing deletion (For completed/expired listings only).
* `%listing_buyer%` - Listing buyer name (For completed listings only).
* `%listing_buy_date%` - Listing buy date (For completed listings only).

**Auction Category Placeholders:**
* `%category_id%` - Category unique identifier.
* `%category_name%` - Category display name.
* `%category_icon_name%` - Category icon item name.
* `%category_icon_lore%` - Category icon item lore.