[Home](https://github.com/StretchShop/StretchShop/wiki/Home) -
[Order settings](https://github.com/StretchShop/StretchShop/wiki/Order-settings)

# Packeta

Packeta is the first delivery supplier. The shop can offer pickup points, create a packet when an admin marks the order expeded, store the label PDF, and refresh tracking.

Code:

| Piece | Role |
|-------|------|
| `services/orders/delivery/registry.js` | Looks up a supplier by delivery codename. Strips secrets before a method is sent to the browser. Keeps a pickup point only when the method asks for one |
| `services/orders/delivery/suppliers/packeta.js` | Packeta REST XML (`https://www.zasilkovna.cz/api/rest`): `createPacket`, label PDF, `packetTracking` |
| `order-fulfillment.methods.js` | `prepareExpedition`, label storage, `attachDeliveryTracking` |

A delivery method with no supplier (courier, personal pickup, download) stays a status change. Adding another carrier means a file next to `packeta.js` and one line in the registry.

## Settings

`resources/settings/orders.json` → `deliveryMethods` entry with `"codename": "packeta"` and `"type": "physical"`.

`data` fields the browser is allowed to see:

| Field | Meaning |
|-------|---------|
| `destinationSelectionPlugin` | `true` requires a pickup point on the order |
| `widgetApiKey` | Packeta’s **public** widget key (sometimes called `PACKETA_API_KEY`). This is not an environment variable |
| `trackingUrl` | Default `https://tracking.packeta.com/{lang}/{trackingId}`. Also accepts `{tracking_number}` |
| `widget.language` | Widget language (example file uses `sk`) |
| `widget.view` | Example file uses `modal` |
| `widget.vendors` | Countries and groups the widget offers (example: SK, SK Z-BOX, CZ) |

`data.eshop` is the sender name registered in Packeta when `PACKETA_ESHOP` is unset. `data.defaultWeightKg` is the shipment weight (example: `1`). Those two are not copied into the public method payload.

**Do not** put `PACKETA_API_PASSWORD` in `orders.json`. That file is sent to the browser. The API password stays in the environment and is used for `createPacket`, the label, and tracking.

```bash
PACKETA_API_PASSWORD=yourPacketaApiPassword
PACKETA_ESHOP=my-eshop.com
# PATH_LABELS=./data/labels
```

`PATH_LABELS` defaults to `labels/` under `PATH_RESOURCES` (usually `resources/labels`).

The Content-Security-Policy allows the Packeta widget script, frames, and connect hosts, and `Permissions-Policy` allows geolocation for those widget origins so the map can center on the shopper. See [Security](https://github.com/StretchShop/StretchShop/wiki/Security).

## Pickup point

When `destinationSelectionPlugin` is true, checkout keeps `deliveryData.destination` only if it validates. Required strings, each trimmed:

| Field | Max length |
|-------|------------|
| `supplier` | must be `packeta` |
| `externalId` | 32 |
| `name` | 120 |
| `street` | 160 |
| `city` | 80 |
| `zip` | 20 |
| `country` | 8 |

A method that does not ask for a destination has `destination` removed.

## Expedition

Admin action `POST /api/v1/order/invoice/expeded/:orderId` (`orders.expede`) calls `prepareExpedition`, then sets status `expeded`.

`createPacket` needs a customer name and surname, email, phone, a pickup-point `externalId`, and an eshop name (`PACKETA_ESHOP` or `data.eshop`). Cash on delivery sends the order amount when the payment codename is `cod`; every other payment sends `0.00`.

For Packeta that:

1. Skips the API when `data.deliveryData.expedition.trackingId` is already set.
2. Creates the packet and stores `expedition` (`supplier`, `trackingId`, `packetId`, status, `trackingUrl`).
3. Fetches the label PDF. A label error is logged and the packet id is kept (`labelStored: false`).
4. Writes `{orderId}.pdf` under `PATH_LABELS`.

`POST /api/v1/order/delivery/label/:orderId` is admin-only. It streams the stored PDF, or asks Packeta again when the packet id exists and the file does not.

Opening a single expeded order refreshes tracking (`attachDeliveryTracking`). A supplier error keeps the stored barcode and link. Status `delivered` sets `dates.dateDelivered` when Packeta returns a delivery time.

Cash on delivery is passed through on `createPacket` when the order’s payment codename is COD.

## Related

- [Order settings](https://github.com/StretchShop/StretchShop/wiki/Order-settings)
- [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup)
- [Assets](https://github.com/StretchShop/StretchShop/wiki/Assets) — label files
