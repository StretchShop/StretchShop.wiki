[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# Test scenarios

These are scenarios, that should be tested for StretchShop. Every test can be refered by number, eg. 7.1 refers to "_Add product to cart from list of products_".

## 1. Homepage
1. Show content for active language

## 2. Pages
1. Show content for active language

## 3. Product list with paging & filter
1. Show list of products for active category
2. Try paging of active category
3. Filter products of active category

## 4. Product detail & add to cart
1. View product detail
2. Add product to cart from product detail

## 5. Registration
1. Try to register with missing data (eg. missing email, password not repeated correctly, ...)
2. Try to register to example@test.tld

## 6. Login
1. try to login with wrong credentials
2. try to login with your credentials

## 7. Add to cart from listing
1. Add product to cart from list of products
2. Add service to cart from list of services

## 8. Order product & service
1. Order product & service you have in cart until redirected to Stripe Checkout
2. Try to order only product & only service until redirected to Stripe Checkout
3. See your order in list of orders and see detail

## 9. Edit user settings & addresses
1. in Profile:
    1. change user name, logout & login
    2. change email, logout & login
    3. change password, logout & login
2. change User address
3. in Delivery addresses:
    1. try to add new delivery address
    2. try to edit delivery address
    3. try to remove delivery address

## 10. Edit category
1. change category name and descriptions (short + long)
2. add, change & remove category image
3. add category parent category

## 11. Edit page
1. change page name and descriptions (short + long)
2. add, change & remove page image
3. add page parent category & page
4. edit WYSIWYG part of page, trying formating, table and image

## 12. Edit product
1. change product name & short description
2. change product stock amount & price
3. add, change & remove product image
4. edit WYSIWYG long description of product, trying formating, table and image

## 13. Create category
1. same as edit category + check created category in listing

## 14. Create page
1. same as edit page + check created page in listing

## 15. Create product
1. same as edit product + check created page in listing
