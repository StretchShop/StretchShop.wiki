[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# 4 Roles

StretchShop has 4 basic roles - user, customer, admin, and developer. They differ in what access and privileges they have:

1. **Visitor** - is an unregistered visitor of the webpage and potential customer. He can:
    * View Pages.
    * View & Filter Lists of Products.
    * View Product Detail.
    * Add Product into Cart. 
    * View Cart Detail.
2. **User** - a user that registered or a customer that made an order. It's the same as Visitor, plus:
    * Update Profile with Addresses.
    * Finish Order.
    * View List of Orders.
    * Detail of Order.
3. **Admin** - manage editable content:
    * Pages - Create and Delete the page and Edit the WYSIWYG part of the Page.
    * Categories - Create, Update, and Delete.
    * Product - Create, Update, and Delete.
    * Orders - Cancel, Change, or Assign Unpaid Order to Customer (https://github.com/StretchShop/StretchShop/issues/9).
4. **Developer** - do more technical actions, not suitable for admin:
    * Use API for Pages (Insert, Update, or Delete).
    * Use API for Categories (Insert, Update, or Delete).
    * Use API for Products (Insert, Update, or Delete).
    * Do other changes to data according to access to files and database.

# KISS *(Keep It Stupid Simple)*

Now how Stretchshop tries to make life easier for all these roles:

1. **Visitor**
    * no need to register until starting an order.
    * easy way to register.
    * simple UI.
2. **User**
    * see all your orders.
    * easy way to change Profile and Addresses.
    * option to pay an order not paid at the end of the order process.
3. **Admin**
    * easy way to edit content.
    * easy way to add products to content.
4. **Developer**
    * Javascript for backend and frontend.
    * easy way to reach required actions and data after developer authorization.