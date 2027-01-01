# Demo seed data

`docs/seed-demo-data.sql` loads a ready-made storefront for demos: catalog, stock, suppliers, marketing and checkout configuration. Product and banner images are committed under `src/ECommerceApp.Web/wwwroot/uploads/`.

## What it contains

| Area | Rows |
|---|---|
| Categories / Brands | 5 / 4 |
| Products (8, one with two Color variants) | images, specifications, tags |
| Warehouse + opening stock | 1 warehouse, 9 inventory items |
| Suppliers + supplier products | 2 / 6 |
| Home page banners | 2 |
| Promotions | `WELCOME10` (10% off, min order 50), `SAVE20ELEC` (20 off electronics) |
| Tax rates / shipping methods | 2 / 3 |

It does not contain users, orders, payments, reviews, returns or purchase orders. Create those through the UI during the demo.

## How to load it

1. Apply migrations and start the app once, so roles, the SuperAdmin and store settings are seeded.
2. Run the script against the empty database:

   ```powershell
   sqlcmd -S "<server>" -d ECommerceAppDb -E -C -b -i docs/seed-demo-data.sql
   ```

The script is skipped if `Products` already has rows. It runs in one transaction.

## Demo flow

1. Log in as the SuperAdmin (credentials come from the `SeedAdmin` user secrets) and open `/Admin`. There is no link to it from the storefront.
2. Register two customers at `/Account/Register`.
3. As each customer: search, add to cart, apply a coupon, check out, and pay with test card `4242 4242 4242 4242` (`4000 0000 0000 0002` is declined).
4. As admin: ship and deliver orders under `/Admin/Orders`, then handle returns under `/Admin/Returns`.
