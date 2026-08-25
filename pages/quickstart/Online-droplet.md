[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

> **Not available.** The DigitalOcean 1-click StretchShop droplet is no longer listed on the Marketplace. This page is kept so older links still explain what that option used to be. If demand returns, a similar image may appear again.

For a shop you can run today, use [Installation](https://github.com/StretchShop/StretchShop/wiki/Installation) (npm, Docker, or Git) or the public demo at https://demo.stretchshop.app/ .

# Historical: 1-click droplet

This used to be an easy way to run StretchShop online: a Marketplace droplet with demo data and a default admin user, billed by DigitalOcean (price and listing are outdated).

Typical steps when it existed:

1. Register on DigitalOcean.
2. Create a StretchShop droplet from the Marketplace.
3. **Change the admin password immediately.**

Production extras (still true for any self-hosted shop): put real `STRIPE_*` keys in `.env`, restart the process manager, replace demo catalog content.

You still needed someone who understood the Node/Mongo/PM2 stack — the droplet only skipped the first server install.
