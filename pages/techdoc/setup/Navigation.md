[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Setup](https://github.com/StretchShop/StretchShop/wiki/Setup)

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

Navigation for footer navigation of site.

`./resources/navigation/navigation-footer.js`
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
	}, 
	links: {
		items: [
			{
				codename: "github",
				typeName: "--link",
				slugParams: "https://github.com/Wradgio/StretchShop",
				langs: {
					sk: {
						name: "GitHub"
					}, 
					en: {
						name: "GitHub",
					}
				}
			},
			{
				codename: "twitter",
				typeName: "--link",
				slugParams: "https://twitter.com/stretchshop",
				langs: {
					sk: {
						name: "Twitter"
					}, 
					en: {
						name: "Twitter",
					}
				}
			},
			{
				codename: "linkedin",
				typeName: "--link",
				slugParams: "https://www.linkedin.com/company/42739834/",
				langs: {
					sk: {
						name: "LinkedIn"
					}, 
					en: {
						name: "LinkedIn",
					}
				}
			},
			{
				codename: "facebook",
				typeName: "--link",
				slugParams: "https://facebook.com/StretchShop",
				langs: {
					sk: {
						name: "Facebook"
					}, 
					en: {
						name: "Facebook",
					}
				}
			},
		]
	}
};
```
