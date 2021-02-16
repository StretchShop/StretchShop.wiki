[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# Cart

Cart is tool for visitor that holds items that are about to be bought.

## Meaning of cart

Idea of cart comes from real life shopping. Aim is to make shopping easy - see the prices, edit items and their amount.

Listing and searching for items, they can be added or removed from cart:
 - products - physical or digital products to buy.
 - subscriptions - products or services that reorder them regularly.
 - any other product types you define.

Cart is independent. When visitor logs out, or leaves site and returns, cart waits for next 30 days with items as they were left, so the shopping can continue, where left.

# Order

Order is process of buying items in cart. StretchShop order receives your order data and returns you your progress (or status of your order) - what steps you passed and what data were not valid.

## Steps and options

Number of steps and setup of order options.

### Steps
More steps of the order the higher is chance the order will not be finished. Therefore it's important to balance: 
1. displaying as much information in one step as possible 
2. readability and clarity of informations being displayed.

Right now Stretchshop is able to reduce order process to 3 steps:
1. **User** - data about user. Those are the most important data to any order - name and address that are needed for invoice and taxes.
2. **Delivery & Payment** - data about how are good to be delivered and payed. Payment type, payment address and  Second most important data for order, most important for payment and expedition.
3. **Summary** - display order with all selected options in one screen in the most readable way possible. The most important data from this step is the act of confirmation - user agrees with order as displayed and related terms and conditions.

![](https://raw.githubusercontent.com/wiki/StretchShop/StretchShop/images/techdoc/order/Order-code-flow/order-flow.png)
