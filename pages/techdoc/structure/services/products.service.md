[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) - 
[Services](https://github.com/StretchShop/StretchShop/wiki/Services)

# Products service

This service holds the logic for products - the elementary part of every e-commerce solution.

## Model
Most important about StretchShop product is to understand adjustable nature of its model. There are **core properties on 1st level**, that define basic attributes of the product. They are defined in `fields` and `entityValidator` settings of this service. Anything deeper than this specification is customizable.

That enables you to add custom properties and still have validation for required core of the model.

See the `entityValidator` property of the service, to learn about **what fields are required** and what type of data they need.

### Model descriptions

In short let's describe some of the product model properties:

- `type` defines what is the type of product object - eg. product (shoes, download), subscription (service like milk every Sunday, or access to repository).
- `subtype` defines nature of product like if it's physical (and needs delivery) or digital (can be downloaded after payment).
- `externalId` is ID that is used in your external system eg. accounting. It is not displayed and should help you with pairing the right data with other resources.
- `orderCode` is code that displayed by the product and it should represent something customer can refer to, when you communicate about with your order.
- `variantionGroupId` products that are just variations of same product like the have different color. Use same `variantionGroupId` for them and select with other variations would appear in UI.
- `slug` url string that represents the product (eg. "best-socks-ever-red").
- `publisher` contains email of user that created the product.
- `price` is the default price for a visitor (that means somebody not registered).
- `tax` is default tax as defined by shop's settings.
- `priceLevels` is object, that contains price for users defined by their user.type.
- `properties` are for data you want to display and should reflect properties of the product (like color, size, etc.).
- `data` can be used if you need to add **custom data** - it can contain any data you don't need to display to user (eg. period of subscription).
- `categories` is array of categories that can display the product represented their url slug strings.
- `activity` is optional with start and end dates and enables to show or hide product for visitors and users on specific dates. Administrators would always see these products.

## Services

### productsList
List products in category. The most common way of listing.

### findWithCount
List pages by specific filter.