# WooCommerce CRM Lite

Hack-AI-thon deliverable: sync WooCommerce **customers** and **orders** into a local **SQLite** database, apply **rule-based CRM tags** (VIP, Frequent buyer, Inactive, etc.), expose a **REST API**, and ship a **Vue** dashboard. Optional **OpenAI** enriches segments and suggests follow-up actions (agentic-style assist).

## Implementation plan (Phase 1 narrative)

| Item | Choice |
|------|--------|
| **Problem** | WooCommerce holds transactional data but not structured CRM workflows (tagging, follow-ups, single customer view). |
| **Solution** | A sync service pulls WC REST data, stores it locally, recomputes tags from order history, and serves a small dashboard plus an AI insight endpoint. |
| **Assumptions** | WooCommerce REST API enabled; HTTPS URL; API keys with read access to customers & orders; single store; 4-hour scope so auth is server-side only. |
| **Architecture** | `WooCommerce REST` → `Node (Express)` → `SQLite` → `Vue SPA` (proxied in dev). |

## Features

- **Customer list**: email, name, last order, order count, lifetime spend (from WC customer), **tags**, **engagement segment**.
- **Order history** per customer (modal).
- **Sync** button: full pull of customers + orders, then aggregate tags.
- **AI insight** (optional `OPENAI_API_KEY`): JSON segment + explanation + suggested actions; otherwise **rule-based** copy and actions.

## Setup

1. Copy `.env.example` to `.env` at the repo root (or set env vars). Fill WooCommerce keys and URL.

2. **Server**

   ```bash
   cd server
   npm install
   npm start
   ```

   API: `http://localhost:3001` (health: `GET /health`).

3. **Client**

   ```bash
   cd client
   npm install
   npm run dev
   ```

   Open the printed Vite URL (e.g. `http://localhost:5173`). The dev server proxies `/api` and `/health` to the backend.

4. In the UI, click **Sync from WooCommerce** once credentials are valid.

The server **migrates** older SQLite files by adding any missing columns (`tags_json`, `ai_segment`, etc.). If you still see DB errors, stop the server, delete `server/data/crm.sqlite`, and start again so tables are recreated.

Run the API from the `server` directory (`npm start`) so the default `server/data/crm.sqlite` path resolves correctly. If you use `SQLITE_PATH` in `.env`, prefer an absolute path or a path relative to where you start the process.

## API endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/health` | Liveness |
| `POST` | `/api/sync` | Pull customers & orders from WooCommerce, recompute tags |
| `GET` | `/api/customers` | List customers with tags |
| `GET` | `/api/customers/:wcId` | Customer + orders |
| `POST` | `/api/customers/:wcId/ai-insights` | AI or rule-based insight payload |

WooCommerce endpoints used: `GET /wp-json/wc/v3/customers`, `GET /wp-json/wc/v3/orders` (paginated).

## Tests

```bash
cd server
npm test
```

Covers **tagging rules** and **HTTP handlers** (in-memory DB).

## AI usage (for judges)

- **Development**: Cursor / Copilot for scaffolding and refactors.
- **Runtime**: Optional OpenAI chat completion for segment + actions; **deterministic rules** always apply tags and provide fallback when the key is missing or the API fails.

## Future improvements

- Webhooks for incremental sync instead of full pull.
- OAuth2 / per-tenant keys; admin UI for API settings.
- Email workflow triggers from tags (e.g. inactive win-back).
- Playwright E2E against dockerized WooCommerce.

## Project layout

- `server/` — Express, `better-sqlite3`, sync + tagging + AI.
- `client/` — Vue 3 + Vite dashboard.
"# kilowott-" 
