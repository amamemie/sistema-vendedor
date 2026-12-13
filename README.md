# MarketPlace Paceño

Multi-vendor marketplace where shoppers buy from several La Paz stores in a single cart. University project for the Taller Técnico Superior course, led by [@amamemie](https://github.com/amamemie).

[Live demo](https://amamemie.github.io/sistema-vendedor/) (simulated backend, changes are not saved) · [Español](README.es.md)

![Marketplace home page](docs/capturas/portada.png)

## Features

- **Shopper:** catalog, cart, simulated checkout, order tracking, reviews and chat with stores.
- **Seller:** products, stock, orders, sales analytics and reports.
- **Administrator:** users, sellers, approvals, commissions and PDF or Excel reports.

## Stack

React, Vite, PHP 8, MySQL / MariaDB, Docker.

## Run locally

Requires Node.js 20+ and Docker. Port 80 must be free.

```bash
git clone https://github.com/amamemie/sistema-vendedor.git
cd sistema-vendedor
npm install
docker compose up -d --build    # API and database with demo data
npm run dev
```

Open `http://localhost:5173`.

## Test accounts

| Role | Email | Password |
|---|---|---|
| Administrator | `admin@sistema.com` | `hash_admin_123` |
| Seller | `vendedor1@gmail.com` | `hash_vend_1` |
| Shopper | `comprador1@hotmail.com` | `hash_comp_1` |

## Limitations

Academic project, not ready for production: payments are simulated, shopper passwords are stored in plain text and the API has no session tokens.

## Credits

Product photos from Wikimedia Commons, with [authors and licenses](backend/uploads/productos/CREDITOS.md). Icons by [Tabler](https://tabler.io/icons) (MIT).
