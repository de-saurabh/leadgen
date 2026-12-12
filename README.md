# LeadGen

Form → WhatsApp conversation platform for any business: a customer fills a short form, a
rule-based WhatsApp bot takes over, and the conversation ends in a qualified lead or a booking.
Owners manage everything in a dashboard.

See [docs/implementation-plan.md](docs/implementation-plan.md) for scope, architecture and milestones.

## Repo layout

| Path              | What                                                                |
| ----------------- | ------------------------------------------------------------------- |
| `apps/api`        | Express 5 API (TypeScript), webhooks, bot engine, background jobs   |
| `apps/web`        | React + Vite dashboard (Tailwind, shadcn/ui, TanStack Query)        |
| `packages/shared` | Code shared by both: campaign schema, WhatsApp limits, placeholders |
| `docker/`         | Local Postgres init scripts                                         |

## Prerequisites

- Node 24+
- pnpm 11 (`corepack enable` picks the version from `package.json`)
- Docker (for local Postgres)

## Getting started

```sh
pnpm install
cp .env.example .env
pnpm db:up          # Postgres 18 on localhost:5433 (+ leadgen_test database)
pnpm dev            # API on :3000, dashboard on :5173 (proxies /api to the API)
```

Open http://localhost:5173 — the status page shows whether the API and database are reachable.

## Trying WhatsApp

**Without Meta (local, nothing is sent):** set `TOKEN_ENCRYPTION_KEY` (`openssl rand -base64 32`) and `WHATSAPP_DRY_RUN=true` in `.env`.
Outgoing messages are logged by the API instead of sent. You can post sample customer messages to `/webhook` yourself.

**With Meta's test number:**

1. In the Meta app, add the WhatsApp product and note the test number's **Phone number ID** and a **temporary access token**. Add your own phone as a test recipient.
2. Expose the API: `ngrok http 3000`.
3. Set `TOKEN_ENCRYPTION_KEY`, `META_VERIFY_TOKEN` (any long string) and `META_APP_SECRET` (App settings, Basic) in `.env`, and leave `WHATSAPP_DRY_RUN` unset. Restart the API.
4. In the Meta app, set the webhook callback URL to `https://<your-ngrok-host>/webhook` with your `META_VERIFY_TOKEN`, and subscribe to **messages**.
5. Connect the number (as a business owner) in the dashboard under Settings: Phone number ID, the number customers see, the **WhatsApp Business Account ID** ("Messaging account ID" in Meta) and the access token. The token is stored encrypted and never shown again. Giving the account ID subscribes this app to the account; without that, Meta keeps sending replies to its own sample app and nothing reaches you. Meta's test tokens expire daily: submit the same form again to replace one.
6. Create and publish a campaign in the dashboard (or use the demo data), choosing that number.
7. Open `/f/<campaign-slug>`, submit the form with your test-recipient number, and tap **Continue on WhatsApp**.

In test mode (`WHATSAPP_TEMPLATE_MODE=test`, the default) the only template sent is Meta's `hello_world`.

## Demo data and the simulator

`pnpm demo:seed` builds three sample businesses (a clinic, a restaurant, a pub) with live campaigns and
about three weeks of leads, chats and bookings. It is safe to repeat; `pnpm demo:reset` removes them.
Logins and the demo script are in [docs/demo-runbook.md](docs/demo-runbook.md). Everyone signs in with
`DEMO_PASSWORD` (set it in `.env`; there is a default in the seed for local use only).

**Try it** in the dashboard plays a customer against a published campaign. It runs the real bot but sends
nothing to WhatsApp (made-up numbers start with `0000`).

## Scripts

| Command             | What it does                                        |
| ------------------- | --------------------------------------------------- |
| `pnpm dev`          | Run API + dashboard in watch mode                   |
| `pnpm build`        | Build all packages                                  |
| `pnpm test`         | Run all Vitest suites                               |
| `pnpm typecheck`    | Type-check all packages                             |
| `pnpm lint`         | ESLint                                              |
| `pnpm format`       | Prettier (write)                                    |
| `pnpm check`        | Format check + lint + typecheck + test (used in CI) |
| `pnpm db:up / down` | Start / stop local Postgres                         |
| `pnpm demo:seed`    | Rebuild the sample businesses and history           |
| `pnpm demo:reset`   | Remove the sample businesses                        |

## Production image

A single Docker image builds everything and runs the API, which also serves the built dashboard:

```sh
docker build -t leadgen .
docker run -p 3000:3000 -e DATABASE_URL=postgres://… leadgen
```

## Deploying

The image is host-neutral: any host that runs a container and gives it a Postgres database works.
The API runs its own migrations and background jobs (pg-boss, in the same database) on start, so
there is nothing else to run. Use one instance: live updates use an in-process event bus.

| Variable                                | Notes                                                           |
| --------------------------------------- | --------------------------------------------------------------- |
| `DATABASE_URL`                          | Postgres 14+ connection string                                  |
| `BETTER_AUTH_SECRET`                    | 32+ random characters                                           |
| `BETTER_AUTH_URL`                       | The public https URL of the app (cookies, form links, QR codes) |
| `WEB_ORIGIN`                            | Same as `BETTER_AUTH_URL` when the API serves the dashboard     |
| `WEB_DIST_DIR`                          | Set by the Dockerfile                                           |
| `PLATFORM_ADMIN_EMAIL` / `..._PASSWORD` | Created on first boot                                           |
| `TOKEN_ENCRYPTION_KEY`                  | `openssl rand -base64 32`. Without it WhatsApp is disabled      |
| `META_APP_SECRET`, `META_VERIFY_TOKEN`  | Webhook signature and verification                              |
| `WHATSAPP_TEMPLATE_MODE`                | `test` (default) sends only `hello_world`                       |
| `DEMO_PASSWORD`                         | Only for `pnpm demo:seed`                                       |

Point Meta's webhook at `https://<your-host>/webhook`. Behind a proxy or tunnel such as ngrok, set
`BETTER_AUTH_URL` to the public URL, not localhost, or sign-in cookies and share links break.
To load the demo data on a deployed instance, run `pnpm demo:seed` in the container.

## License

[MIT](LICENSE)
