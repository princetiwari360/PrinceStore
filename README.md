# PrinceStore

A full-stack store with a React shopping experience and an Express API backed by MySQL. Customers can browse products, save items and place an order. The admin screens bring orders, inventory and sales totals together.

## Follow an order through the code

1. [Checkout](frontend/src/pages/Checkout.jsx) collects the order details.
2. The [order service](frontend/src/services/orderService.js) connects the UI to the Express [order routes](backend/routes/orderRoutes.js).
3. The [controller](backend/controllers/orderController.js) writes orders, updates their status and uses SQL aggregates for the [admin dashboard](frontend/src/pages/admin/AdminDashboard.jsx).

```mermaid
flowchart LR
  A[React storefront] --> B[Express API]
  C[Admin dashboard] --> B
  B --> D[(MySQL)]
```

## Local development

Use a local MySQL test database. The repository does not include a SQL schema dump. The API expects existing tables matching the queries in [controllers](backend/controllers). Use synthetic records.

In an untracked local environment, set `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` and `JWT_SECRET`. Set `PORT=8000` to match the product and order services. The server otherwise defaults to port 5000.

From the repository root, start the API and client in separate terminals.

```sh
npm ci --prefix backend
npm start --prefix backend
```

```sh
npm ci --prefix frontend
npm run dev --prefix frontend
```

Open the URL printed by Vite. The API root at http://localhost:8000/ reports whether Express is responding.
