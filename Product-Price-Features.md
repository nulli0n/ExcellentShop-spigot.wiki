# 🧮 Price Type
There are currently 3 price types that can be used in your shop products:
- Flat
- Float
- Dynamic

Each price type has it's own features and mechanics. Explanation for each of them is below.

## 🪧 Flat
This is just plain price values. 

<blockquote>
<b>👀 Example:</b> You set 50 as buy price, and 20 as sell price. Product price will stay at these values. It still can be affected by shop's discounts.
</blockquote>

## 🍃 Float
This price type will generate new price values at certain times in a certain range. You have to set min. and max. values for both, buy and sell prices. Then provide day(s) and time(s) when it should be refreshed. 

<blockquote>
<b>👀 Example:</b> You set 50-100 for Buy price, and 25-50 for Sell price. You added Monday 14:00 as a refresh time. Now, each monday at 14:00 product price will be generated between 50 and 100 for Buy price, and between 25 and 50 for Sell price.
</blockquote>

## 💹 Dynamic
This type will change product price on certain value every purchase/sell. You have to set min. and max. values for both, buy and sell prices. Set initial value for both prices. Then provide for both of them step amount on which price will be adjusted after a purchase/sale.

<blockquote>
<b>👀 Example:</b> You set 25-100 for Buy price, and 5-20 for Sell price. Set initial price to 50 for Buy, and 10 for Sell. Set step value to 5 for both of them. Now, every time a player purchases this product, Buy and Sell prices will be increased by 5. When player sold this product, Buy and Sell prices will be decreased by 5. But price values will never exceed the min/max. limit you set for them.
</blockquote>

<blockquote>
⚠ <b>Note:</b> This price type works on the total amount of product sales/purchases. This amount is stored in the database. This means, that product price won't be increased while total sales amount is greater than total purchases amount, and the same for decreasing (while purchases > sales).
</blockquote>