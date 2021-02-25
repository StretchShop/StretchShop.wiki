[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) - 
[Services](https://github.com/StretchShop/StretchShop/wiki/Services)

# Subscriptions service

This service holds logic for subscriptions - regular payments for special type of products. Like paying for Netflix every month.

Creating a product type of subscription is same as creating any other product. First set its type to subscription and add 3 more properties into data.subscription property of product object:
- **cycles** - how many times it repeats. Zero (0) means infinity.
- **period** - how often should be paid - eg. day, week, month, year
- **duration** - how many periods does one cycle have - eg. 5 days, 4 weeks, 3 months.
Result should look something like this:
```json
{
  ...
  "type": "subscription",
  ...
  "data": {
    "subscription": {
      "cycles": 3,
      "duration": 2,
      "period": "day"
    }
  }
  ...
}
```
You can add subscription products into cart and order like any other product.

Subscription service holds logic to find this type of products from orders and convert them them into subscription records. That way it's more easy to track and manage related actions - agreements and regular payments, orders for regular payments, invoices and regular checking up with notifications.

## Processes and flows

Subscriptions have 3 triggers, that contain processes that we will try to explain deeper in this block:
1. **ordered** - when ordered and agreed to regular payments.
2. **paid** - received payment.
3. **CRON check** - checks for subscriptions with missing or late payments.

### Process of ordering subscription product
![](https://raw.githubusercontent.com/wiki/StretchShop/StretchShop/images/techdoc/structure/subscription-flow-ordered.png)


Next paragraphs will try to explain logic of some selected parts of this service.

## Settings