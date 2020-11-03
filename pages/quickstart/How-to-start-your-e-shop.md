[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

This guide has ambition to show how to run your e-shop for free. It will just run in basic mode, on the development environment, with demo data.

You are probably here, because you want to have an e-shop and hope for simple way to run it. But before we get into technical details, try to think about what you need StretchShop for.

# Who should use StretchShop?
StretchShop is for business that wants to have full control over their e-shop - design, mechanics, logic, size and deployment.

![](https://raw.githubusercontent.com/wiki/StretchShop/StretchShop/images/quickstart/How-to-start-your-e-shop/info-target-customers.png)

Therefore - first of all - make sure you want this much control. For small business (like selling handmade goods or t-shirt designs), there are options like generic e-shops, that enable you to set up your online business in minutes and can save you money and time. 
If you want more control and you understand what it takes, make sure to try StretchShop.

## Index

To start your e-shop using StretchShop, it takes 3 steps:
1. Installation
2. Customization
3. Static files setup

# Installation

## Preparations
To work with StretchShop, you would need at least 2 environments - development and production:
1. For **development**, you can use computer that can run Docker, MongoDB and Node.js (with NPM).
2. For **production**, you need a server, that can run Docker (recommended) or MongoDB & Node.js. Most cloud services and hosting companies offer virtual servers for fair price.

## Installation for Development
To install StretchShop for development environment, follow instructions in [Installation](https://github.com/StretchShop/StretchShop/wiki/Installation#npm). For this guide and development purposes, we will use the NPM installation.

After installation you have your own development environment, a copy of StretchShop, that can be easily extended (while core can be updated to latest version).

# Customization

## E-shop Setup
Most of the setup is done using JSON objects and their properties - means you should be familiar with them.

To customize your shop, you need to change:
- environment variables:
    - open `./.env` file.
    - change your environment variables - required are those related to mongoDB, Recaptcha, google analytics, PayPal. For more details visit [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup).
- business settings:
    - open `./resources/settings/business.js` file.
    - change `company` and `taxData` according to your company's.
    - for more details visit [Business settings](https://github.com/StretchShop/StretchShop/wiki/Business-settings).
- order settings:
    - open `./resources/settings/order.js` file.
    - change `deliveryMethods` - array of delivery methods, their prices and to what type of products they are related.
    - change `paymentMethods` - array of delivery methods, their prices and to what type of products they are related.
    - for more details visit [Order settings](https://github.com/StretchShop/StretchShop/wiki/Order-settings).
- languages, countries and currencies in `./resources/settings/locals-default.js`. For more details visit [Locals](https://github.com/StretchShop/StretchShop/wiki/Locals-settings).
- you may want to change navigation in `./resources/navigation/navigation-main.js` and `./resources/navigation/navigation-footer.js`. For more details visit [Navigation](https://github.com/StretchShop/StretchShop/wiki/Navigation).

You may also need to setup other files like:
- files inside `./resources/` directory:
    - PDF templates for invoices.
    - page templates.
    - email templates.
- files inside `./public/assets/_site/` directory:
    - logos.
    - icons.
    - specific files for static pages. Pages edited using WYSIWYG editor upload their assets into folder defined as static in `./.env` file.

## Front-end customization

StretchShop comes with compiled FrontEnd that should suit to small needs. StretchShop Backend comes with full REST API and so you can customize Front-end by creating your own. But if you don't have that much time, you can buy ready-to-use Front-end source code, that can be customized much faster and is available from https://stretchshop.app/en/products .

# Static files setup
Whether it's products (images), categories (images), pages (images), users (image) or invoices (PDF), they all have some static files that are uploaded, removed and need to be stored. Recommended way is to keep those file separated from application file structure and served by separated and very fast server (eg. Nginx).

In `./.env` file you can find two assets settings - I will use them to explain it more:
```
ASSETS_PATH=assets/data/ # directory in public where application can access it
ASSETS_URL=http://localhost:8888 # url on which browser can access it
```
To make both of these locations the same, let's say we create symbolic link from `./public/assets/data` to `/vars/static`. The second one will be where the files will be really stored, isolated and from where we want to serve them. Make Nginx to look for all requests starting http://localhost:8888 in `/vars/static` directory.

Now when you upload the file (eg. product image), browser sends it to the application to check and save. App needs location to store it and uses the `ASSETS_PATH` from .env file. It will save that file into `./public/assets/data/products/bestproduct.jpg`, which is in fact only symbolic link and real location, where the file can be found is `/vars/static/products/bestproduct.jpg`.
After saving, the browser will get response and try to get and display the file (product image) using http://localhost:8888/products/bestproduct.jpg, which will look for `/vars/static/products/bestproduct.jpg` and display it.

Using symlink and Nginx, we have system for serving static files, that is separated from application, but can be used by it.

# Summary

That's in short how you can start your e-shop using StretchShop.

Those 3 steps also represent some evolution of how much close to production you want to get it:
1. Installation is used to just check the StretchShop project and see how it works.
2. Customization means you feel like StretchShop can represent your business.
3. Static files setup is being solved when decided to use StretchShop you solve details about storing it files on production.

If you find issues in any of these steps, let us know in https://github.com/StretchShop/StretchShop/issues