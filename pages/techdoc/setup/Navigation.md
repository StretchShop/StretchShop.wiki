# Main navigation

Navigation for top menu of site.

`./resources/navigation/navigation-main.js`
```
"use strict";

module.exports = {
	main: {
		items: [
			{
				codename: "home",
				typeName: "--link", // uses value in slugParams
				slugParams: "/",
				langs: {
					sk: {
						name: "Domov"
					}, 
					en: {
						name: "Home",
					}
				}
			}, 
			{
				codename: "info",
				typeName: "pageDetailShort", // uses page with URL slug "info" - "pageDetailShort" is name of the component used on frontend
				slugParams: {
					slug: "info"
				},
				langs: {
					sk: {
						name: "Info"
					}, 
					en: {
						name: "Info",
					}
				}
			}, 
			{
				codename: "products",
				typeName: "productsHome", // uses special root category - "productsHome" is name of the component used on frontend
				slugParams: null,
				langs: {
					sk: {
						name: "Produkty"
					}, 
					en: {
						name: "Products",
					}
				}
			}, 
			{
				codename: "services",
				typeName: "servicesHome", // uses special root category - "servicesHome" is name of the component used on frontend
				slugParams: "services",
				langs: {
					sk: {
						name: "Služby"
					}, 
					en: {
						name: "Services",
					}
				}
			}
		]
	}
};
```
