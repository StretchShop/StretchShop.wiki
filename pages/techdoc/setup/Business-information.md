# Business information

Setup information about your business - invoice information and contacts.

`./resources/settings/business.js`
```
"use strict";

module.exports = {
	invoiceData: {
		eshop: {
			numberCodePrefix: "5"
		},
		company: {
			name: "StretchShop s.r.o.",
			address: {
				street: "Internátna 32",
				city: "Banská Bystrica",
				zip: "97404",
				country: "Slovakia",
				countryCode: "sk"
			},
			orgId: "12345678",
			taxId: "9876543210",
			taxVatId: "SK9876543210",
			registration: "Okresný súd Banská Bystrica, Vložka číslo: 38180/S",
			account: {
				bank: "Bank Bank",
				iban: "SK 1234567890123456789012",
				swift: "BREXSKXY",
				number: "123456 - 1234567890 / 1234"
			},
			contacts: {
				phone: "+012 987 654 321",
				email: "support@stretchshop.app",
				web: "https://stretchshop.app/"
			}
		}
	}
};
```

# Orders setup

Setup data for delivery and payment and destination where order data are being sent (eg. to get them into expedition center).

`./resources/settings/orders.js`
```
"use strict";
require("dotenv").config();

module.exports = {
	sendingOrder: {
		url: process.env.SENDING_ORDER_URL,
		port: process.env.SENDING_ORDER_PORT,
		login: process.env.SENDING_ORDER_LOGIN,
		password: process.env.SENDING_ORDER_PWD
	},
	deliveryMethods: [
		{
			codename: "personaly",
			type: "physical",
			name: {
				"en": "Personaly on Branch",
				"sk": "Osobne na Pobočke"
			},
			prices: [
				{
					"range": {"from": 0, "to": 1000000},
					"price": 0
				}
			]
		},
		{
			codename: "courier",
			type: "physical",
			name: {
				"en": "Courier",
				"sk": "Kuriér"
			},
			prices: [
				{
					"range": {"from": 0, "to": 500},
					"price": 5
				},
				{
					"range": {"from": 500, "to": 1000000},
					"price": 0
				}
			]
		},
		{
			codename: "download",
			type: "digital",
			name: {
				"en": "Download",
				"sk": "Stiahnuť"
			},
			prices: [
				{
					"range": {"from": 0, "to": 500},
					"price": 5
				},
				{
					"range": {"from": 500, "to": 1000000},
					"price": 0
				}
			]
		}
	],
	paymentMethods: [
		{
			codename: "cod",
			type: "product",
			name: {
				"en": "Cash On Delivery",
				"sk": "Platba Pri Doručení"
			},
			prices: [
				{
					"range": {"from": 0, "to": 500},
					"price": 10
				},
				{
					"range": {"from": 500, "to": 1000000},
					"price": 2
				}
			]
		},
		{
			codename: "online_paypal_paypal",
			name: {
				"en": "Pay online with Paypal (Card, PayPal)",
				"sk": "Zaplatiť online cez Paypal (Karta, PayPal)",
			},
			prices: [
				{
					"range": {"from": 0, "to": 500},
					"price": 2
				},
				{
					"range": {"from": 500, "to": 1000000},
					"price": 0
				}
			]
		}
	]
};

```