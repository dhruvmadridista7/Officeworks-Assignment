# Product Catalogue

Browse five featured products, explore a category, search the catalogue and send a product enquiry to sales. The Express API reads the catalogue from Fake Store. The browser requests catalogue data from Express and loads photos from the image URLs in its responses.

## Start with Docker

From a fresh checkout, start Docker Desktop (or Docker Engine with Compose). The first build needs internet access for images and packages. Browsing needs access to Fake Store.

```sh
cp .env.example .env
docker compose up --build -d --wait
```

In Windows PowerShell, use `Copy-Item .env.example .env` for the first command. Preserve your existing `.env` when restarting.

1. Open the [catalogue](http://localhost:8080). Choose a featured product or search for one.
2. Open its enquiry form, enter a name and email, then submit. The thank-you state confirms the API accepted the enquiry.
3. Open the [Mailpit inbox](http://localhost:8025) and select the new enquiry. Check the product in the subject, the customer under Reply-To and the enquiry details in the body. Mailpit captures the message locally.

Use `docker compose ps` to check all three services. The [API health endpoint](http://localhost:4000/api/health) returns `{"status":"ok"}`. Use `docker compose logs api` for API diagnostics and `docker compose down` to stop the stack.

## Run directly with Node

Use Node 22 LTS (verified with 22.23.5) and npm. Stop the Compose stack first if it occupies port 4000. From the repository root, copy the example environment file as above. Set `SMTP_HOST=` in the root `.env` for a Docker-free run. The API prints the complete email in its terminal, so use sample customer details. To deliver to a standalone local Mailpit instead, run it with its default ports and set `SMTP_HOST=localhost` and `SMTP_PORT=1025`.

```sh
npm ci
npm run dev
```

Open [Vite on port 5173](http://localhost:5173). Vite and Express run together until you press Ctrl+C. In PowerShell installations that block npm.ps1, use `npm.cmd` for the commands in this guide.

## Stack and layout

React renders the catalogue and enquiry form. Vite starts the development server and builds the static site that nginx serves. TypeScript checks both workspaces. Express keeps the HTTP layer small, and Zod checks data arriving from users, configuration and Fake Store. TanStack Query manages loading, retries and cached responses in the UI.

| Location | Responsibility |
| --- | --- |
| `apps/web/src/features`, `components`, `styles` | Pages, shared UI and design tokens |
| `apps/web/src/api` | Browser API client and queries |
| `apps/api/src/http`, `services` | Request validation, responses and catalogue/enquiry rules |
| `apps/api/src/domain`, `adapters` | Product and email interfaces, Fake Store and mail implementations |
| `apps/api/src/server.ts` | Connects adapters to services using validated configuration |
| `docker-compose.yml`, `apps/web/nginx.conf` | Starts the three services and routes browser API requests to Express |

## Configuration

[.env.example](.env.example) lists settings and sample values. The API reads them at startup. Vite embeds `VITE_API_URL` when it builds the site.

| Settings | Effect |
| --- | --- |
| `PORT`, `WEB_ORIGIN`, `VITE_API_URL` | Direct development uses API port 4000 and web origin 5173. The Docker web build uses relative `/api`. |
| `FEATURED_PRODUCT_IDS` | Five distinct product IDs in display order. An absent or invalid selection uses the five highest-rated products. |
| `FAKESTORE_BASE_URL`, `UPSTREAM_TIMEOUT_MS`, `UPSTREAM_RETRIES`, `CACHE_TTL_SECONDS` | Configure catalogue source, request deadline, retry count and cache duration. |
| `SALES_INBOX`, `EMAIL_FROM`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS` | Set mail addresses, transport and optional credentials. Compose supplies the local SMTP host. |
| `ENQUIRY_RATE_LIMIT_MAX`, `ENQUIRY_RATE_LIMIT_WINDOW_MS`, `TRUST_PROXY_HOPS` | Default quota is five enquiries per IP per minute. Direct development trusts zero proxies. Compose trusts its single nginx hop. |

## Verification and project notes

From the root after `npm ci`, run `npm test`, `npm run lint`, `npm run typecheck` and `npm run build`. API tests use fixtures, injected fakes and Supertest. Web tests exercise user journeys with React Testing Library and MSW. Run them with the example VITE_API_URL (http://localhost:4000/api), which matches the mock handlers.

See the [requirements and API contract](SPEC.md), [design decisions and limitations](DECISIONS.md), and [AI usage record and time breakdown](AI_USAGE.md).
