[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# Setup

How to set up your Stretchshop with your own environment settings, business information, navigation and other resources.

1. [Environment Setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup)
1. [Business settings](https://github.com/StretchShop/StretchShop/wiki/Business-settings)
1. [Order settings](https://github.com/StretchShop/StretchShop/wiki/Order-settings)
1. [Locals settings](https://github.com/StretchShop/StretchShop/wiki/Locals-settings)
1. [Internationalization](https://github.com/StretchShop/StretchShop/wiki/Internationalization)
1. [Navigation](https://github.com/StretchShop/StretchShop/wiki/Navigation)

Production shops must set real `JWT_SECRET` and `COOKIES_KEY` — see [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup) and [Security](https://github.com/StretchShop/StretchShop/wiki/Security). Administrator sign-in also needs working outbound email, because the second step is a code sent to the admin address.

Optional integrations configured from the same files: [bank transfer](https://github.com/StretchShop/StretchShop/wiki/Bank-transfer) (company bank account), [Packeta](https://github.com/StretchShop/StretchShop/wiki/Packeta) (`PACKETA_API_PASSWORD` plus the delivery method), [e-invoice](https://github.com/StretchShop/StretchShop/wiki/E-invoice) (`E_INVOICE_URL`), and [server rendering](https://github.com/StretchShop/StretchShop/wiki/Server-rendering) (`SSR_RENDER_URL`).
