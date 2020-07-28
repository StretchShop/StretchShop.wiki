This guide has ambition to show how to run your e-shop for free. It will just run in basic mode, on the development environment, with demo data.

# Starting your e-shop

You are probably here, because you want to have an e-shop and hope for simple way to run it. But before we get into technical details, try to think about what you need StretchShop for.

## Who should use StretchShop?
StretchShop is for business that wants to have full control over their e-shop - design, mechanics, logic, size and deployment.

![](https://raw.githubusercontent.com/wiki/StretchShop/StretchShop/images/quickstart/How-to-start-your-e-shop/info-target-customers.png)

Therefore - first of all - make sure you want this much control. For small business (like selling handmade goods or t-shirt designs), there are options like generic e-shops, that enable you to set up your online business in minutes and can save you money and time. 
If you want more control and you understand what it takes, make sure to try StretchShop.

## Preparations
To work with StretchShop, you would need at least 2 environments - development and production:
1. For **development**, you can use computer that can run Docker, MongoDB and Node.js (with NPM).
2. For **production**, you need a server, that can run Docker (recommended) or MongoDB & Node.js. Most cloud services and hosting companies offer virtual servers for fair price.

## Installation for Development
To install StretchShop for development environment, follow instructions in [Installation](https://github.com/StretchShop/StretchShop/wiki/Installation#npm). For this guide and development purposes, we will use the NPM installation.

After installation you have your own development environment, a copy of StretchShop, that can be easily extended (while core can be updated to latest version).

# Customization

## E-shop Setup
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
- you may want to change navigation in `./resources/navigation/navigation-main.js` and `resources/navigation/navigation-footer.js`. For more details visit [Navigation](https://github.com/StretchShop/StretchShop/wiki/Navigation).