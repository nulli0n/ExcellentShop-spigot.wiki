## What is it?
In VirtualShop, there is **Global** and **Player** product **Stock** features available per each product individually.  
Basically, it allows you to define how much of certain product can be sold/purchased in a certain time interval globally or/and per a player.

If you set restock interval to negative value (like -1), it will never be restocked automatically.

## Global Stock
This is **TOTAL** amount of the product to sale/purchase in a shop for **ALL** players. Global stock has a priority over Player stock. This means, if player can sold/purchase this product `X` more times, but in global stock there is `Y` amount less than `X`, player will be able to sold/purchase only `Y` of the product.

**Example:** You set `10` **Global Purchases**, `20` **Global Sales** with `1 day` **Interval**. Now, every time a player purchases/sold this product, the corresponding product stock amount will be changed depends on amount a player sold/purchased, and the product restock timer will start. If there is 0 product left for sale/purchase, players will be unable to sold/purchase it until it's restocked.

**Note:** Product restock timer will be actived as soon as there is any changes in the stock. So, it don't have to reach 0 for sales/purchases to be able to restock.

**Note #2:** In Global Stock, every purchase will decrease the Purchases Amount, but increase Sales Amount, and vice versa. So, players can restock product amount themselves.

## Player Stock
To make things clear, it's like '**Personal Player Limit**'. So, like in **Global Stock**, you set amount of product sales/purchases and refresh interval. The only difference is this is individual for each player and it **CAN NOT** be restocked by selling/purchasing this product back like in **Global Stock** (see Note #2 above).

**Example:** You set `10` **Per Player Purchases**, `20` **Per Player Sales** with `1 day` **Interval**. Now, every time a player purchases/sold this product, the corresponding product stock amount will be changed **FOR THIS PLAYER ONLY** (but it will also affect the Global Stock is present) depends on amount a player sold/purchased, and the product restock timer will start. If there is 0 product left for sale/purchase, player will be unable to sold/purchase it until it's restocked.

**Note:** Product restock timer will be actived as soon as there is any changes in the stock. So, it don't have to reach 0 for sales/purchases to be able to restock.

**Note #2:** There is no reason to set **Player Stock** values greater than **Global Stock** values, because, as said above, Global Stock has priority over the Player Stock. In simple words, player can not purchase/sell more products, than Global Stock has.