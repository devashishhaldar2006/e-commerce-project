# E‑Commerce Project

A full‑stack e‑commerce application consisting of a Node/Express backend with a SQLite (via Sequelize) datastore and a React + Vite frontend. This root README documents the overall structure, setup, and usage.

## Repository Structure

- `ecommerce-backend/`: Express server, Sequelize models, REST APIs, and static assets (product images). Also serves production frontend build from `dist/`.
- `ecommerce-frontend/ecommerce-project/`: React app (Vite) that consumes the backend APIs.

## Tech Stack

- Backend: Node.js, Express, Sequelize, sql.js-as-sqlite3 (SQLite), CORS
- Frontend: React 19, Vite 6, React Router, Axios
- Tooling: ESLint, Vitest / Testing Library (frontend), Nodemon (backend)

## Prerequisites

- Node.js 18+ and npm
- Windows PowerShell or any shell

## Quick Start (Local Development)

Open two terminals in the project root.

1) Backend
```bash
cd ecommerce-backend
npm install
npm run dev # starts on http://localhost:3000
```

2) Frontend
```bash
cd ecommerce-frontend/ecommerce-project
npm install
npm run dev # Vite dev server (prints host/port, e.g. http://localhost:5173)
```

Notes:
- The backend serves images from `/images` and exposes REST APIs under `/api/*`.
- For production, the backend serves static files from `dist/`. You can build the frontend and copy or point `dist/` to the backend when deploying.

## Backend

Location: `ecommerce-backend/`

Scripts:
- `npm run start`: start server
- `npm run dev`: start with nodemon
- `npm run zip`: create zip using `zipFiles.js`

Default Port: `3000` (configurable via `PORT` env var)

Data Storage:
- SQLite via Sequelize. A `database.sqlite` file is created/used in the backend folder.
- On first start (or empty DB), default data is seeded from `defaultData/`.

Static Assets:
- Images: served from `/images` (folder: `ecommerce-backend/images`)
- Production frontend: served from `dist/` if present

### API Overview (REST)
Base URL: `http://localhost:3000/api`

- `GET /products?search=...` — list products; optional case‑insensitive search by name/keywords
- `GET /delivery-options` — list delivery options
- `GET /cart-items` — list cart items; `?expand=product` to include product details
- `POST /cart-items` — add to cart: `{ productId, quantity }` (1–10)
- `PUT /cart-items/:productId` — update `{ quantity?, deliveryOptionId? }`
- `DELETE /cart-items/:productId` — remove item from cart
- `GET /orders` — list orders (most recent first); `?expand=products` to include product details
- `POST /orders` — create order from current cart; empties cart
- `GET /orders/:orderId` — fetch order; `?expand=products` to include product details
- `GET /payment-summary` — computed totals for the current cart
- `POST /reset` — reset database to defaults (for development/testing)

Error Handling:
- Standard JSON errors with appropriate HTTP status codes.

## Frontend

Location: `ecommerce-frontend/ecommerce-project/`

Scripts:
- `npm run dev`: start Vite dev server
- `npm run build`: production build
- `npm run preview`: preview production build locally
- `npm run lint`: run ESLint

Key Libraries:
- React 19, React Router 7, Axios, Day.js

## Running End‑to‑End

- Start backend (`npm run dev` in `ecommerce-backend`)
- Start frontend (`npm run dev` in `ecommerce-frontend/ecommerce-project`)
- Open the Vite URL printed in the terminal (e.g., `http://localhost:5173`)
- The frontend will call the backend at `http://localhost:3000`

If you proxy API calls via Vite or deploy the frontend under the backend, adjust URLs accordingly.

## Building for Production

1) Build frontend
```bash
cd ecommerce-frontend/ecommerce-project
npm run build
```
This produces a `dist/` folder.

2) Serve via backend
- Copy or link the frontend `dist/` to `ecommerce-backend/dist/` (or configure deployment to place it there).
- Start backend with `npm run start`. The backend will serve the SPA and APIs from the same origin.

## Troubleshooting

- Backend port in use: set `PORT=3001` (or another) before `npm run dev`.
- No products or images: ensure first run seeded data; check `defaultData/` and `images/` folders.
- CORS issues in dev: ensure backend runs on `3000` and frontend on a different port; CORS is enabled.
- SQLite issues on Windows: delete `database.sqlite` to reset, or ensure file permissions.

## Project Paths Reference

- Backend server entry: `ecommerce-backend/server.js`
- Backend routes: `ecommerce-backend/routes/*`
- Backend models: `ecommerce-backend/models/*`
- Frontend app entry: `ecommerce-frontend/ecommerce-project/src/main.jsx`
- Frontend pages: `ecommerce-frontend/ecommerce-project/src/pages/*`
- Frontend components: `ecommerce-frontend/ecommerce-project/src/components/*`

## License

This project is for educational/demo purposes. Add a license if you intend to distribute.
