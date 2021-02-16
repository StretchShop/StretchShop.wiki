[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) - 
[Services](https://github.com/StretchShop/StretchShop/wiki/Services)

# Subscriptions service

This service holds logic for subscriptions - regular payments for special type of products.

Creating a product type of subscription is same as creating any other product. Just add 3 more properties into data.subscription of product object:
- **cycles** - how many times it repeats. Zero (0) means infinity.
- **period** - how often should be paid - eg. day, week, month, year
- **duration** - how many periods does one cycle have - eg. 5 days, 4 weeks, 3 months.

Subscription service holds logic to get these types of products from orders. Converts them into subscription records, that help to manage related actions - agreements and regular payments, orders, invoices and regular checking up with notifications.

Subscriptions have 3 triggers:
1. **ordered** - when ordered and agreed to regular payments.
2. **paid** - received payment.
3. **CRON check** - checks for subscriptions with missing or late payments.

Next paragraphs will try to explain logic of some selected parts of this service.

## Settings