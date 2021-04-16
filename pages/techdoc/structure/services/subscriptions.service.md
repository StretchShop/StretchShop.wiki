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

## Code flows

Subscriptions have 3 triggers, that contain processes that we try to explain deeper in this block:
1. **ordered** - when ordered and agreed to regular payments.
2. **paid** - received payment.
3. **check** - checks for subscriptions with missing or late payments.

### Flow map #1 - ordering subscription product
After adding product to cart:
1. **order is finished** (steps 1-8) - that means backend saved order and products were converted to subscription. Frontend displays information that order was finished.
2. **payment approval url** (steps 8-10) - frontend asks frontend for payment approval url to redirect. If needed, backend makes requests for required data in background and returns payment approval url to frontend.
3. **redirect and approval** (steps 11-12) - after frontend received url, user is redirected to third-party payment provider site (eg. PayPal) to approve the payment (for product or regular payment).
4. **payment processing** (steps 12-14) - user approved payment and is redirected back to our shop url (defined on payment provider's site). After that order and related data are updated and user is redirected to detail of order.
5. **more approvals (optional)** (return to step 8) - if cart contains more than one subscription or combination of product and subscription, user has to approve all these parts separately. Frontend will asks for next approval url and whole process automatically goes again from step 8, stoping only when user needs to make action. If only one subscription was in cart and nothing more (another subscription or product), it stays on order detail page.

![](https://raw.githubusercontent.com/wiki/StretchShop/StretchShop/images/techdoc/structure/services/subscription-flow-ordered.png)

### Flow map #2 - subscription was paid

StretchShop has defined web hook url in its API, that listens to messages from payment provider. After message was received and verified, it starts the process of updating related subscription and order.

![](https://raw.githubusercontent.com/wiki/StretchShop/StretchShop/images/techdoc/structure/services/subscription-flow-paid.png)

### Flow map #3 - check

Regularly checks for subscriptions, that are active, but not paid and stops them.

![](https://raw.githubusercontent.com/wiki/StretchShop/StretchShop/images/techdoc/structure/services/subscription-flow-check.png)

# Code notes

Next paragraphs will try to explain logic of some selected parts of this service.


## CRONs

Regular actions that run on specific time

### SubscriptionsCheck
Regular action that runs checkSubscriptions() - deactivates subscriptions that are active but not paid. See part "Flow map #3 - check" for scheme.

## Actions

### orderToSubscription
Converts order to subscriptions. Picks order items (products) that have type set to "subscription", gets its subscription settings and creates new subscription from it.

### checkSubscriptions
Gets subscriptions that were not paid in time, that did not end, but have status set to active. Then suspend them by changing their status and suspending them at the payment supplier.

### save
If object to save have ID parameter, existing record with same ID is updated. If it has no ID, it is inserted as new record.

### calculateDates
Calculated dates of expected next payment and end of the subscription.

