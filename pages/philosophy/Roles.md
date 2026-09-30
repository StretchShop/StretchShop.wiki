[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# 4 Roles

StretchShop has 4 basic roles — visitor, user, admin, and developer. They differ in access and privileges:

1. **Visitor** - is an unregistered visitor of the webpage and potential customer. They can:
    * View Pages.
    * View & Filter Lists of Products.
    * View Product Detail.
    * Add Product into Cart. 
    * View Cart Detail.
    * Complete **guest checkout** (email + address) and pay; order access uses cookie `order_no_verif`.
2. **User** - a user that registered or a customer that made an order. Same as Visitor, plus:
    * Update Profile with Addresses.
    * View List of Orders (authenticated).
    * Detail of Order (and invoices when available).
3. **Admin** - manage editable content:
    * Pages - Create and Delete the page and Edit the WYSIWYG part of the Page.
    * Categories - Create, Update, and Delete.
    * Product - Create, Update, and Delete.
    * Orders - Cancel, Change, or Assign Unpaid Order to Customer (https://github.com/StretchShop/StretchShop/issues/9).
    * **Impersonate** non-admin users (login as) and restore their own session — see [Admin impersonation](https://github.com/StretchShop/StretchShop/wiki/Admin-impersonation).
    * Sign in with email, password, **and** a one-time code sent to that email.
4. **Developer** - do more technical actions, not suitable for admin:
    * Use API for Pages (Insert, Update, or Delete).
    * Use API for Categories (Insert, Update, or Delete).
    * Use API for Products (Insert, Update, or Delete).
    * Do other changes to data according to access to files and database.
    * Set **route restrictions** on a user document — the profile API does not accept `restrictions`. See [Route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions).

## User types in the data model

Stored on the user document as `type` (and optional `subtype` for price levels):

| `type` | Notes |
|--------|--------|
| `user` | Default registered customer |
| `admin` | Full admin privileges |
| `author` | Used for some upload/author checks |

`superadmined` is **not** a role — it is an impersonation flag while an admin is impersonating another user.

`restrictions[]` on a user denies specific API paths. It is a database field, not something the profile API can change. See [Route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions).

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
    * login as a customer to reproduce issues without sharing passwords.
4. **Developer**
    * Javascript for backend and frontend.
    * easy way to reach required actions and data after developer authorization.
