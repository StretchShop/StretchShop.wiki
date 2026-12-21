[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# Test scenarios

These are scenarios that should be tested for StretchShop. Every test can be referred by number, e.g. 7.1 refers to "_Try to login with wrong credentials_".

There is no `developer` user type in the codebase. Where this checklist mentions a **developer**, it means someone with direct access to the database or tooling (outside the admin UI) — for example to set `user.restrictions`, which the SPA does not expose.

Screenshots below were taken from a local frontend at `http://localhost:8080` and live under `images/contribute/Test-scenarios/`.

## Visitor role

### 1. Homepage

![](images/contribute/Test-scenarios/01-homepage.png)

1. Show content for active language
2. Switch language in the header and confirm homepage content updates
3. Switch currency in the header (if multiple currencies are configured)

### 2. Pages

![](images/contribute/Test-scenarios/02-pages.png)

1. Show content for active language
2. Switch language and confirm page content updates

### 3. Product list with paging & filter

![](images/contribute/Test-scenarios/03-product-list.png)

1. Show list of products for active category
2. Try paging of active category
3. Sort products using the available options: **Price Ascending**, **Price Descending**, **Latest**, **On Stock Amount**
4. Filter products of active category (search, price range, property filters)
5. Add product to cart from list of products (or open detail if the product requires options)

### 4. Product detail & add to cart

![](images/contribute/Test-scenarios/04-product-detail.png)

1. View product detail
2. Add product to cart from product detail

### 5. Order product as guest

![](images/contribute/Test-scenarios/05-guest-cart.png)

1. Open cart and complete checkout steps: **Your Address** → **Delivery & Payment** → **Summary**
2. On Your Address, try to continue with missing or invalid data (e.g. missing email, password not repeated correctly)
3. Choose a delivery method and a payment method (COD, bank transfer, or Stripe). Packeta asks for a pickup point when that method is selected
4. **COD path:** finish the order without Stripe; confirm order confirmation email
5. **Bank transfer path:** finish the order and confirm the order detail shows the account and a payment QR (PAY by square on SK/CZ shops, EPC otherwise). The invoice PDF includes the same QR after it is generated
6. **Stripe path:** finish the order, land on **order detail**, and complete payment with the embedded Stripe Payment Element (not a redirect to Stripe Checkout)
7. Check email for user account activation and order confirmation
8. Activate the account, log in, then open the order list and order detail (order list requires authentication)

## User role

### 6. Registration

![](images/contribute/Test-scenarios/06-registration.png)

1. Try to register with missing or invalid data (e.g. missing email, password not repeated correctly, password shorter than 8 characters, or a common password such as `password`)
2. Try to register with an existing email (e.g. `example@test.tld`)
3. Register a new user and check email for account activation
4. Open the activation link (`/user/verify/...`) and confirm the account becomes active

### 7. Login

![](images/contribute/Test-scenarios/07-login.png)

1. Try to login with wrong credentials
2. Try to login with correct credentials (a customer session starts immediately)
3. Use **Forgot your password? / Reset your password**. Requesting the email must **not** block login with the current password. Complete reset via email, and log in with the new password. A session from before the password change should no longer work

### 8. Edit user settings & addresses

![](images/contribute/Test-scenarios/08-user-profile.png)

1. In Profile:
    1. Change **username**, logout & login
    2. Change email, logout & login
    3. Change password (8–72 characters), logout & login. An older session in another browser should be rejected
2. Edit **Company Data**
3. Edit **Invoice Address**
4. In Delivery addresses:
    1. Add a new delivery address
    2. Edit a delivery address
    3. Remove a delivery address

### 9. Order product and subscription as registered user

![](images/contribute/Test-scenarios/09-user-order-cart.png)

1. Add a normal product to cart, complete Delivery & Payment + Summary
2. **COD:** finish without Stripe and confirm order in order list/detail
3. **Bank transfer:** finish the order and confirm the QR and bank account on the order detail
4. **Stripe:** finish order, pay on order detail with the Stripe Payment Element, confirm paid status
5. Add a **subscription** product to cart, complete checkout, pay on order detail if required
6. Confirm the subscription appears under **Subscriptions** (list and detail)

### 10. See list of orders and subscriptions

![](images/contribute/Test-scenarios/10-orders-subscriptions.png)

![](images/contribute/Test-scenarios/10b-subscriptions.png)

1. See list of orders
2. See detail of order (invoice download if available)
3. See list of subscriptions
4. See detail of subscription
5. On subscription detail, try **Suspend** and **Re-activate** (when available for that subscription)

## Admin role

### 11. Login as admin

![](images/contribute/Test-scenarios/11-admin-home.png)

1. Login as admin with email and password. The session must **not** start yet: an email with a 6-digit code arrives
2. Enter the code (or resend it) and confirm the admin session starts
3. Confirm admin options in the header/admin panel: **Settings**, **New Category**, **New Page**, **New Product**
4. A wrong or expired code must not issue a session

### 12. Settings

![](images/contribute/Test-scenarios/12-settings.png)

1. View and change Business settings
2. View and change Order settings
3. View and change Locals settings
4. View and change **Navigation Main** settings
5. View and change Navigation Footer settings
6. View and change Translates

### 13. Create and edit category

![](images/contribute/Test-scenarios/13-category-edit.png)

1. Create new category
2. Edit category (name, descriptions, image, parent)
3. Delete category

### 14. Create and edit page

![](images/contribute/Test-scenarios/14-page-edit.png)

1. Create new page
2. Edit page (name, descriptions, image, parents, WYSIWYG)
3. Save a page with empty WYSIWYG and confirm the public page has no blank paragraph
4. Delete page

### 15. Create and edit product

![](images/contribute/Test-scenarios/15-product-edit.png)

1. Create new product (type `product` and type `subscription`)
2. Edit product (name, stock, price, image, long description)
3. Delete product

### 16. Change order status

1. As admin, change the order status to **Shipped**
2. Confirm the order status is updated
3. For a Packeta order, confirm a tracking id is stored and the shipping-label PDF can be downloaded. Courier and personal pickup only change the status

### 17. Change subscription status

1. As admin, change the subscription status to **Suspended**
2. Confirm the subscription status is updated

### 18. Admin impersonation (login as user)

![](images/contribute/Test-scenarios/16-admin-impersonation.png)

1. As admin, open Profile → **Administration**
2. Login as a non-admin user by email — session should switch (`superadmined`), header shows return-to-admin indicator
3. Confirm you see that user’s profile/orders, and admin-only mutations fail while impersonating
4. Try to impersonate another admin — should be rejected
5. Confirm the impersonated user received the admin-login notification email (when email is configured)
6. Return to admin via restore — admin session restored
7. Logout while impersonating — both session cookies (`token` and `admin_token`) cleared

## Developer (technical access)

There is no admin UI to edit `user.restrictions`, and `PUT /api/v1/user` ignores the field (including `{ "restrictions": [] }`). A developer must set it on the user document in the database. Format examples: `"PUT /api/v1/products"` or `"/api/v1/user/impersonate"`. The same restriction also blocks an uppercase path such as `PUT /api/v1/PRODUCTS`. See [Route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions).

### 19. Set route restrictions

![](images/contribute/Test-scenarios/17-route-restrictions.png)

![](images/contribute/Test-scenarios/17b-restricted-admin-products.png)

1. On a test user document, set `restrictions` (e.g. `"PUT /api/v1/products"` or `"/api/v1/user/impersonate"`)
2. As that user, confirm restricted API calls fail with `RESTRICTION_VIOLATION`
3. Confirm matching admin nav items are hidden in the SPA (`v-restricted-check`) — e.g. `test-admin-2@test.tld` should be blocked from adding products
4. Note: if the SPA and API get out of date, the **API** still blocks mutations; the router guard is an extra UX layer
5. Clear `restrictions` and confirm access returns
