# Dynamic Shopify GraphQL Dashboard

This setup replaces manual CSV sharing with a dynamic, config-driven pipeline:

`Shopify Admin GraphQL (shopifyqlQuery) -> JSON collection runner -> dashboard JSON output`

## What is dynamic now

- Stores are loaded from JSON config (`config/stores.example.json`)
- Widgets are loaded from JSON config (`config/widgets.json`)
- No hardcoded store/widget logic in code
- Output JSON is refreshed on each run (`data/dashboard-latest.json` by default)

## 1) Install

```bash
npm install
```

## 2) Configure environment

Copy `.env.example` values into your environment:

- `SHOPIFY_ADMIN_API_VERSION`
- `SHOPIFY_STORES_CONFIG`
- `SHOPIFY_WIDGETS_CONFIG`
- `DASHBOARD_OUTPUT_PATH`

## 3) Configure stores

Edit `config/stores.example.json`:

- `shopDomain`: `your-store.myshopify.com`
- `adminAccessToken`: Admin API token with `read_reports`
- `timezone` and `currency` per store

## 4) Configure widgets (queries)

Edit `config/widgets.json`.

Each widget has:

- `id`
- `title`
- `chartType`
- `queryTemplate`

Placeholders supported in queries:

- `{timezone}`
- `{currency}`

## 5) Run report generation

```bash
npm run report:run
```

This executes all widgets for all enabled stores and writes a fresh JSON snapshot to `DASHBOARD_OUTPUT_PATH`.

## 6) Open dashboard UI in Chrome

Run both API + frontend:

```bash
npm run dev:all
```

Then open:

`http://localhost:5173`

The UI reads data from `GET /api/dashboard`, which serves `data/dashboard-latest.json`.

## 7) Automate

Run on schedule:

- GitHub Actions cron
- Vercel cron job
- Windows Task Scheduler

Suggested cadence: every hour.

## Notes

- Shopify query endpoint uses `shopifyqlQuery` (Admin GraphQL).
- Required scope: `read_reports`.
- If `parseErrors` are returned, they are captured per widget in output handling.
- Use the generated JSON directly in your frontend API route to avoid any manual export workflow.
