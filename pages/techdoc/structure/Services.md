[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure)

# Services

Services are the main blocks when it comes to business logic.

See **[Architecture](https://github.com/StretchShop/StretchShop/wiki/Architecture)** for diagrams of request flow, inter-service calls, mixins, and deployment modes.

For every part of business, there is a service, with a model and related business logic. Service can be defined as single file (best for simple ones), or folder with complex structure. Every service, is defined by actions file (something like controller *.service.js) and related files (methods, helpers, ...). It all can be also stored in single file for smaller services.

Every service has defined its:
 - name - simple string that matches the first part of file name.
 - mixins - pieces of code shared across services.
 - settings - model fields and validator and other specific settings.
 - actions - reachable blocks of logic which can be called from outside if routed in API.
 - methods - private functions specific for that service.
 - events - trigger that will be called when event is called.

## List of services

In this version, StretchShop consists these services (in alphabetical order):

- [API](https://github.com/StretchShop/StretchShop/wiki/api.service) - gateway service for calls from outside.
- [Cart](https://github.com/StretchShop/StretchShop/wiki/cart.service) - service to handle cart actions.
- [Categories](https://github.com/StretchShop/StretchShop/wiki/categories.service) - grouping products and pages.
- [Metrics](https://github.com/StretchShop/StretchShop/wiki/metrics.service) - collects a lot of internal & process values (eg. logs).
- [Orders](https://github.com/StretchShop/StretchShop/wiki/orders.service) - business logic for order and its payments.
- [Pages](https://github.com/StretchShop/StretchShop/wiki/pages.service) - static or dynamic information.
- [Products](https://github.com/StretchShop/StretchShop/wiki/products.service) - items that can be add to cart and ordered.
- [Subscriptions](https://github.com/StretchShop/StretchShop/wiki/subscriptions.service) - logic of regular re-ordering and payment.
- [Users](https://github.com/StretchShop/StretchShop/wiki/users.service) - user management (registration, login).