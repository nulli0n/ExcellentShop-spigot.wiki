## 📤 What is it?
In **VirtualShop**, there is **Global** and **Player** product **Stock** features available per each product individually.  
Basically, it allows you to define how much of certain product can be sold/purchased in a certain time interval globally or/and per a player.

<blockquote>
<b>Note:</b> If you set restock interval to negative value (-1), it will never be restocked automatically.
</blockquote>

## 🌐 Global Stock
This is **TOTAL** amount of the product to sale/purchase in a shop for **ALL** players. Global stock has a priority over Player stock. This means, if player can sell/purchase this product `X` more times, but in global stock there is `Y` amount which less than `X`, player will be able to sell/purchase only `Y` of the product.

<blockquote>
<b>👀 Example:</b> You set 10 for <b>Purchases</b>, 20 for <b>Sales</b> with 1 day <b>Interval</b>. Now, every time a player purchases/sales this product, the corresponding product stock amount will be changed depends on amount a player sold/purchased, and the product restock timer will start. If there is 0 product left for sale/purchase, players will be unable to sold/purchase it until it's restocked.
</blockquote>

**Note:** Product restock timer will be actived as soon as there is any changes in the stock. So, it don't have to reach 0 for sales/purchases to be able to restock.

**Note #2:** In Global Stock, every purchase will decrease the Purchases Amount, but increase Sales Amount, and vice versa. So, players can restock product amount themselves.

## 🧑‍💼 Player Stock
To make things clear, it's like '**Personal Player Limit**'. So, like in **Global Stock**, you set amount of product sales/purchases and refresh interval. The only difference is this is individual for each player and it **CAN NOT** be restocked by selling/purchasing this product back like in **Global Stock** (see Note #2 above).

<blockquote>
<b>👀 Example:</b> You set 10 <b>Purchases</b> limit, `20`<b>Sales</b> limit with 1 day <b>Cooldown</b>. Now, every time a player purchases/sells this product, the corresponding product stock amount will be changed <b>FOR THIS PLAYER ONLY</b> (but it will also affect the Global Stock if present) depends on amount a player sold/purchased, and the product restock timer will start. If there is 0 product left for sale/purchase, player will be unable to sell/purchase it until it's restocked.
</blockquote>

**Note:** There is no reason to set **Player Stock** values greater than **Global Stock** values, because, as said above, Global Stock has priority over the Player Stock. In simple words, player can not purchase/sell more products, than Global Stock has.