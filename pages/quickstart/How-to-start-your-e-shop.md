[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

This guide shows how to run your e-shop in a **development** environment with demo data. It is not a production hardening checklist — see [Installation](https://github.com/StretchShop/StretchShop/wiki/Installation), [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup), and [Security](https://github.com/StretchShop/StretchShop/wiki/Security) before going live.

You are probably here, because you want to have an e-shop and hope for simple way to run it. But before we get into technical details, try to think about what you need StretchShop for.

# Who should use StretchShop?
StretchShop is for business that wants to have full control over their e-shop - design, mechanics, logic, size and deployment.

![](https://raw.githubusercontent.com/wiki/StretchShop/StretchShop/images/quickstart/How-to-start-your-e-shop/info-target-customers.png)

Therefore - first of all - make sure you want this much control. For small business (like selling handmade goods or t-shirt designs), there are options like generic e-shops, that enable you to set up your online business in minutes and can save you money and time. 
If you want more control and you understand what it takes, make sure to try StretchShop.

## Index

To start your e-shop using StretchShop, it takes 4 steps:
1. Preparation
2. Installation
3. Customization
4. Static files setup

> ### Environments
>
> This text describes creating development environment. Remember, that to run your e-shop, you would need at least 2 environments - development and production:
> 1. For **development**, you need computer that can run Docker and Node.js (with NPM) with MongoDB as an option if you don't run it from container. Here you can play, try, fail, debug and prepare for going into production.
> 2. For **production**, you need a server, that can run Docker (recommended) or MongoDB & Node.js. This is where your customers try to buy things and you don't want to scare them away fooling around with something you did not prepare before.
> 
> You should also think about **test** environment available for testing by others. If possible, it's also good to have another called **stage**, with data and settings like those on production.

# Preparation

Every e-shop needs to store data like registrations, orders etc. StretchShop uses MongoDB by default. Therefore you should have it running before you try to install it. There are two ways of using Mongo:
1. Installing MongoDB on your system (see MongoDB’s install docs for your OS).
2. Running MongoDB in a container, e.g. `docker container run -d -p 27017:27017 --name mongo -v ./db:/data/db mongo:7`

For development you also need **Node.js 22.23+** with npm — https://nodejs.org/en/download/ . StretchShop will not match `package.json` `engines` on older Node.

# Installation

## Installation for Development
To install StretchShop for development environment, follow instructions in [Installation](https://github.com/StretchShop/StretchShop/wiki/Installation#npm). For this guide and development purposes, we will use the NPM installation `npm i stretchshop`.

After installation you have your own development environment, a copy of StretchShop, that can be easily extended (while core can be updated to latest version).

# Customization

## E-shop Setup
Most of the setup is done using JSON objects and their properties - means you should be familiar with them.

To customize your shop, you need to change:
- environment variables:
    - open `./.env` file.
    - change your environment variables - required are those related to MongoDB, reCAPTCHA, Google Analytics, and Stripe. Bank transfer also needs the company bank account in business settings. Packeta, e-invoice submission, and server rendering stay off until you set their variables. For more details visit [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup).
- business settings:
    - open `./resources/settings/business.json` file.
    - change `company` and `taxData` according to your company's.
    - for more details visit [Business settings](https://github.com/StretchShop/StretchShop/wiki/Business-settings).
- order settings:
    - open `./resources/settings/orders.json` file.
    - change `deliveryMethods` - array of delivery methods, their prices and to what type of products they are related.
    - change `paymentMethods` - array of payment methods, their prices and to what type of products they are related.
    - for more details visit [Order settings](https://github.com/StretchShop/StretchShop/wiki/Order-settings).
- languages, countries and currencies in `./resources/settings/locals.json`. For more details visit [Locals](https://github.com/StretchShop/StretchShop/wiki/Locals-settings).
- you may want to change navigation in `./resources/navigation/navigation-main.json` and `./resources/navigation/navigation-footer.json`. For more details visit [Navigation](https://github.com/StretchShop/StretchShop/wiki/Navigation).

You may also need to setup or customize other files:
- files inside `./resources/` directory:
    - PDF templates for invoices.
    - page templates.
    - email templates.
- files inside `./public/assets/_site/` directory:
    - logos.
    - icons.
    - specific files for static pages. Pages edited using WYSIWYG editor upload their assets into folder defined as static in `./.env` file.

## Front-end customization

StretchShop ships a compiled SPA that covers small shops. UI **source** for that SPA is the private [stretchshop-front-vue](https://github.com/StretchShop/stretchshop-front-vue) repository — buy access at [https://stretchshop.app/en/products](https://stretchshop.app/en/products). The backend also exposes a full REST API (`/api/v1`) if you prefer another client.

# Static files setup
Product, category, page, and user images are uploaded files that need storage. Keep them outside the application tree and serve them with a fast web server (for example Nginx). Invoice PDFs are different: they are written under `PATH_INVOICES` and downloaded only by the logged-in owner or an admin, not from the public static URL.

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

Without preparation, remaining 3 steps also represent some evolution of how much close to production you want to get it:
1. Installation is used to just check the StretchShop project and see how it works.
2. Customization means you feel like StretchShop can represent your business.
3. Static files setup is being solved when decided to use StretchShop you solve details about storing it files on production.

If you find issues in any of these steps, let us know in https://github.com/StretchShop/StretchShop/issues . To change the code itself, follow [Contributing](https://github.com/StretchShop/StretchShop/wiki/Contributing).