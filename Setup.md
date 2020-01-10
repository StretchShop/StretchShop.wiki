How to set up shop with custom your own settings, resources, and frontend.

```
NODE_ENV=development
PORT=3000
NAMESPACE=stretchshop
LOGLEVEL=info
JWT_SECRET=jwt-secret-SOMETHING
SERVICEDIR=services

TRANSPORTER=nats://yourNATSname:yourNATSpassword@nats-server:4222
MONGO_URI=mongodb://yourMONGOlogin:yourMONGOpassword@mongo:27017/stretchshop?authMechanism=DEFAULT&authSource=admin
ASSETS_PATH=assets/_data/
ASSETS_URL=http://localhost:8888

SITE_URL=http://localhost:8080
SITE_NAME=StretchShop
SITE_SUPPORT_EMAIL=support@example.tld
SITE_IMG_LOGO=logo.svg
SITE_IMG_EMAIL_HEADER=stretchshop_email_header.jpg

EMAIL_DEFAULTS_FROM="Your support" <support@example.tld>
EMAIL_DEFAULTS_SUBJECT='StretchShop - '
EMAIL_SMTP_HOST=smtp.example.tld
EMAIL_SMTP_PORT=587
EMAIL_SMTP_SECURE=false
EMAIL_SMTP_AUTH_USER=support@example.tld
EMAIL_SMTP_AUTH_PASS=yourPASS4smptACCOUNT
EMAIL_SMTP_CIPHERS=SSLv3

SENDING_ORDER_URL=https://example.tld/api/v1/orders
SENDING_ORDER_PORT=80
SENDING_ORDER_LOGIN=yourOrdersUser
SENDING_ORDER_PWD=yourPASS4ordersUSER

PAYPAL_ENV=sandbox
PAYPAL_CLIENT_ID=paypalCLIENTid
PAYPAL_SECRET=YOURpaypalSECRET

RECAPTCHA_URL=https://www.google.com/recaptcha/api/siteverify
RECAPTCHA_SECRET=YOURrecaptchaSECRET

PATH_RESOURCES=../resources
PATH_PUBLIC=./public
PATH_DICTIONARY=./public/project_dictionary.json
```