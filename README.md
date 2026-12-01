# SmartCart

A grocery shopping agent with a Next.js client and an Express API. It tracks inventory, forecasts run-out with a simple linear-regression helper, supports budget and vendor rules, and can search products through Amazon and Walmart APIs when keys are present, or fall back to mock data for a demo.

**Live demo:** [smartcart-akedo.vercel.app](https://smartcart-akedo.vercel.app)

Checkout is simulated. The app does not process card payments. If live retail API keys are missing, shopping search uses realistic mock data, as described in `API_SETUP.md`.

## Features

- Inventory management, including import from a receipt payload
- Run-out forecasting and a prioritised shopping list
- Transaction preview, approval and rejection, with a basic risk check
- Budget caps and vendor allowlists or blocklists
- Audit log and a simple compliance report
- Product search and price compare across Amazon and Walmart (live or mock)
- OCR-style receipt text parsing helpers
- Next.js 15 client (React 19, Tailwind CSS, Zustand, TanStack Query)
- Express API with Helmet, CORS and rate limiting
- Jest test suite under `tests/`

## Tech stack

- Client: Next.js 15, React 19, TypeScript, Tailwind CSS, Zustand, TanStack Query
- API: Node.js, Express
- Tests: Jest and Supertest
- Hosting: Vercel (`vercel.json` builds the client)

## Project structure

```
smartcart-akedo/
├── client/          # Next.js app (demo UI)
├── src/             # Express API
│   ├── controllers/
│   ├── routes/
│   ├── services/
│   ├── models/
│   └── middleware/
├── api/             # Serverless entry used on Vercel
├── tests/
├── API_SETUP.md
└── README.md
```

## Quick start

```bash
# API
npm install
cp .env.example .env
npm run dev          # http://localhost:3001

# Client (in another terminal)
cd client
npm install
npm run dev          # http://localhost:3000
```

```bash
npm test
npm run test:coverage
```

## Environment variables

From `.env.example` (API):

- `PORT`
- `NODE_ENV`
- `LOG_LEVEL`
- `CORS_ORIGIN`
- `RATE_LIMIT_WINDOW_MS`
- `RATE_LIMIT_MAX`

Optional retail keys, documented in `API_SETUP.md`:

- `AMAZON_ACCESS_KEY`
- `AMAZON_SECRET_KEY`
- `AMAZON_TAG`
- `WALMART_API_KEY`
- `WALMART_CONSUMER_ID`

Do not commit filled `.env` files or API keys.

## API overview

The Express server defaults to port 3001. Routes include:

- `GET /api/health`
- Inventory: `POST/GET /api/inventory`, `GET /api/inventory/:id`, `PUT /api/inventory/:id`, `DELETE /api/inventory/:id`, `GET /api/inventory/expiring-soon`, `GET /api/inventory/by-category/:category`, `GET /api/inventory/total-value`, `POST /api/inventory/import-receipt`
- Forecast: `GET /api/forecast/shopping-list`, `GET /api/forecast/item/:id`, `POST /api/forecast/record-usage`, `GET /api/forecast/usage-history/:id`, `GET /api/forecast/recommended-quantity/:id`
- Transactions: `POST /api/transactions/preview`, `POST /api/transactions/create`, `POST /api/transactions/:id/approve`, `POST /api/transactions/:id/reject`, `GET /api/transactions/pending`, `GET /api/transactions/history`, `GET /api/transactions/:id`
- Shopping: `GET /api/shopping/search`, `GET /api/shopping/compare/:item`, Amazon and Walmart search or detail routes, `POST /api/shopping/build-cart`
- Audit: `GET /api/audit/log`, `GET /api/audit/report`, `GET /api/audit/by-action/:action`, `GET /api/audit/by-date`

Errors use `{ "success": false, "error": { "message": "..." } }`.

## License

ISC
