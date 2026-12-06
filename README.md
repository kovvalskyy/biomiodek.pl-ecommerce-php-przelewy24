# Biomiodek — online shop for an apiary

[Polski](README.pl.md)

A commercial online shop for an apiary in Poland's Warmia and Masuria region. Customers can browse products, choose a jar size, and place and pay for orders online.

**[Visit the live shop](https://biomiodek.pl/)**

![Biomiódek homepage introducing the apiary and linking to the shop](docs/screenshots/strona-glowna.png)

## Project scope

This was a solo project, from defining the requirements with the client to launching the shop on its production domain. The work included designing and building the storefront, backend, database, and administration panel, integrating payments and shipping, and selecting and configuring the hosting environment.

## Shopping and order management

![Biomiódek catalog showing category filters and honey product cards](docs/screenshots/katalog-produktow.png)

- **Catalog and cart** let customers filter products by category, select a jar size, and choose a delivery method at checkout.
- **Administration panel** supports managing products, photos, variants, availability, and discount codes. It also lets staff review orders and update their status.
- **Przelewy24** processes online payments. The backend verifies transactions and updates each order's payment status.
- **Furgonetka.pl** provides a pickup point map at checkout. The integration synchronizes orders for shipping and receives tracking numbers and shipment status updates.

![Acacia honey product page showing jar sizes, prices, and the add-to-cart button](docs/screenshots/karta-produktu.png)

### Administration panel

![Product administration view with variants, visibility, and availability controls](docs/screenshots/panel-admin-produkty.png)

![Order details with customer information obscured and delivery, payment, and order status visible](docs/screenshots/panel-admin-zamowienie.png)

## Scheduled tasks

Cron runs a maintenance script that checks orders awaiting payment in Przelewy24 and releases reserved stock after unpaid orders are cancelled. The same script processes email queues for order confirmations, shipment dispatch, and delivery notifications. Failed sends are retried.

## Technology

React and JavaScript power the storefront and administration panel. The PHP backend stores data in MariaDB. External integrations include Przelewy24 and Furgonetka.pl.

## Explore the live site

- [Product catalog](https://biomiodek.pl/sklep)
- [Product page with jar size options](https://biomiodek.pl/produkt/akacjowy)
