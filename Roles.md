StretchShop has 4 basic roles - user, customer, admin, developer. They differ in what access and privileges they have:

1. **Visitor** - is an unregistered visitor of webpage and potential customer. He can:
    * View Pages.
    * View & Filter Lists of Products.
    * View Product Detail.
    * Add Product into Cart. 
    * View Cart Detail.
2. **User** - is a user that registered or customer that made order. It's same as Visitor, plus:
    * Update Profile with Addresses.
    * Finish Order.
    * View List of Orders.
    * Detail of Order.
3. **Admin** - manage editable content:
    * Pages - Create and Delete page and Edit WYSIWYG part of Page.
    * Categories - Create, Update and Delete.
    * Product - Create, Update and Delete.
    * Orders - Cancel, Change or Assign Unpaid Order to Customer (https://github.com/Wradgio/StretchShop/issues/9).
4. **Developer** - do more technical actions, not suitable for admin:
    * Use API for Pages (Insert, Update or Delete).
    * Use API for Categories (Insert, Update or Delete).
    * Use API for Products (Insert, Update or Delete).
    * Do other changes to data according to access to files and database.

