[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

> **NOTICE:** This option is not available anymore. I keep it here as a reference and information that it was available in past and may be in future, in there is enough demand for it.

This is easy option to run your own shop online. StretchShop has its own 1-click droplet on DigitalOcean. That means, that if you want to have your own "ready to use" e-shop filled with demo data, but don't want to set up all the server things, [get it on DigitalOcean](https://marketplace.digitalocean.com/apps/stretchshop?refcode=25cbdc871fcc&action=deploy) - your own e-shop with hosting for $6 per month (+domain).

# Is 1-click droplet for you?

To use this this option you need to:
1. Register on DigitalOcean,
2. Create StretchShop droplet from their Marketplace. That gives you running StretchShop instance with demo data (products, pages, default admin user).
3. Change admin password!

If you want to use it for production, you need to:
1. For online payments with Stripe, register at stripe.com, acquire API keys, paste them into `.env` (`STRIPE_*` variables), and restart the site with `pm2 restart all` in the terminal.
2. Clear demo data and place your own content and products.

You don't need to have skills for setting up StretchShop on server, but you should be programmer, that knows StretchShop tech stack and how to use PM2 process manager.
