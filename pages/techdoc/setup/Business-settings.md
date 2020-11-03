[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Setup](https://github.com/StretchShop/StretchShop/wiki/Setup)

# Business settings

Setup information about your business - invoice information and contacts.

`./resources/settings/business.js`
```
"use strict";

module.exports = {
	invoiceData: {
		eshop: {
			numberCodePrefix: "5" // prefix for invoices from this shop (would be "5" + invoice number 9 numbers)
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
			orgId: "52887481",
			taxId: "2121175287",
			taxVatId: "SK 2121175287",
			registration: "Okresný súd Banská Bystrica, Vložka číslo: 38180/S",
			account: {
				bank: "Fio banka a.s.",
				iban: "SK 8383300000002401765353",
				swift: "FIOZSKBAXXX",
				number: "2401765353 / 8330"
			},
			contacts: {
				phone: "+421 902 153 160",
				email: "support@stretchshop.app",
				web: "https://stretchshop.app/"
			}
		}
	}, 
	taxData: {
		global: {
			taxDecimal: 0.2, // 
			taxType: "VAT" // VAT - tax included in price, IT - tax not included
		}
	}
};
```
