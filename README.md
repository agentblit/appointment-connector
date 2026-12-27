# Appointment Connector

Standalone HTTP connector for Agentblit appointment booking.

## HTTP contract

| Endpoint | Method | Auth |
|----------|--------|------|
| `/api/1.0/tools/list` | GET | `X-API-Key` |
| `/api/1.0/tools/call` | POST | `X-API-Key` |
| `/api/1.0/resources/read` | GET | `X-API-Key` |
| `/api/1.0/appointments` | GET | `X-API-Key` |
| `/api/health` | GET | None |

In the dashboard (`/`): configure settings, add multiple entities with per-entity availability, and manage **API keys**. Paste a key into AgentBlit when connecting the Appointment connector.

Agents call `list_entities` first, then book against a specific `entity_id`.

List appointments for a booker (query params):

- `email` (required)
- `timezone` (optional IANA timezone for local time fields)

## Local development

Postgres runs in Docker; the app runs locally with hot reload:

```bash
cp .env.example .env
docker compose up -d
pnpm install
pnpm dev
# app: http://localhost:3080
# postgres: localhost:5433
# db:migrate (generate + apply) runs automatically on pnpm dev / container start
```

Reset the database (drops appointment, auth, and drizzle schemas; keeps `drizzle/` SQL files):

```bash
pnpm db:clean
pnpm dev   # re-applies migrations
```

## Environment

| Variable | Purpose |
|----------|---------|
| `DATABASE_URL` | Postgres connection |
| `PUBLIC_BASE_URL` | App base URL (Better Auth) |
| `BETTER_AUTH_SECRET` | Better Auth signing secret (required) |
| `GOOGLE_CLIENT_ID` | Google OAuth client id (Calendar + Meet) |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret |

### Google Meet (online entities)

Each online entity connects its own Google account from the dashboard. On booking, the connector creates a Google Calendar event with a Meet link on that entity's calendar.

1. Create a Google Cloud OAuth client (Web application).
2. Enable the Google Calendar API.
3. On the OAuth consent screen, add scopes `calendar` and `userinfo.email` (creating Meet links needs full calendar access, not only `calendar.events`).
4. Add this exact redirect URI in Google Cloud Console (Authorized redirect URIs):

   `{PUBLIC_BASE_URL}/api/workspace/integrations/google/callback`

   Example for local: `http://localhost:3080/api/workspace/integrations/google/callback`
5. Set `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`.
6. Edit an entity → connect Google (reconnect after any scope change) → switch meeting mode to **Online**.

Offline entities store an address and/or Google Maps URL instead; no Google connection is required.

## Production deploy

Runs in every region (India, US, Singapore) at `https://appointment-connector.<region>.agentblit.com`
(app + Postgres), from `infra/regions/base/connectors/appointment-connector.yaml`. Secrets go in
`infra/regions/<region>/connectors/appointment-connector-secret.yaml` (copy
`infra/regions/base/connectors/appointment-connector-secret.example.yaml`); "Login with Agentblit" uses
that region's console, which has its own OAuth client for `appointment-connector`.

Every region runs the `latest` image. Build once, push it, then restart each region:

```bash
cd appointment-connector
image=registry.agentblit.com/appointment-connector
tag=$(git rev-parse --short HEAD)
docker build --platform linux/amd64 --provenance=false -t $image:latest -t $image:$tag .
docker push $image:$tag && docker push $image:latest
for r in in us sg; do
  kubectl --kubeconfig ~/.kube/agentblit-$r.yaml -n internal rollout restart deployment/appointment-connector
  kubectl --kubeconfig ~/.kube/agentblit-$r.yaml -n internal rollout status deployment/appointment-connector
done
```

The commit tag is the same image, kept for rollback: tag an older one as `latest`, push it and
restart. No change in `infra` is needed.

Health: `https://appointment-connector.in.agentblit.com/api/health` (likewise `.us.` and `.sg.`).
