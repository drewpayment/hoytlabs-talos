# Umami analytics

Self-hosted [Umami](https://github.com/umami-software/umami) v2 (upstream image,
Postgres build) for tracking traffic on client sites. Currently one website:
**afiusa.net** (hosted on Vercel).

| What | Where |
|---|---|
| Dashboard + ingest | `https://umami.hoytlabs.app` (public via Cloudflare tunnel; dashboard is login-protected) |
| Database | CNPG cluster `umami-db` (single instance, 5Gi node-local `openebs-hostpath-retain`) |
| Secrets | Doppler (`UMAMI_APP_SECRET`); DB password owned by CNPG |

Design notes, trade-offs, and the split-dashboard/split-ingest alternative live
as comments in `deployment.yaml`, `http-route.yaml`, and `cnpg-cluster.yaml`.
Reference setup worth revisiting: `mitchross/talos-argocd-proxmox`,
`my-apps/development-infra/umami/`.

## One-time setup before sync

1. Create the app secret in Doppler:
   ```bash
   doppler secrets set UMAMI_APP_SECRET="$(openssl rand -hex 32)"
   ```
2. Commit and push; the `apps` ApplicationSet picks up this directory and
   ArgoCD syncs it (CNPG wave 0, everything else after).

## First-time setup after sync

1. Wait for the `umami-db` cluster to be `Cluster in healthy state` and the
   `umami` pod to pass `/api/heartbeat` (migrations run on container start; the
   startup probe allows up to 5 minutes).
2. Open `https://umami.hoytlabs.app`, log in `admin` / `umami`.
3. **Change the password immediately**, then create the website:
   - Settings → Websites → Add website, domain `www.afiusa.net`
     (or `afiusa.net` — see the note below on www vs apex).
   - Copy its Website ID (a UUID).

## Instrumenting the client's site (Vercel)

Add to the site's layout/head (e.g. `app/layout.tsx` or `index.html`):

```html
<script
  defer
  src="https://umami.hoytlabs.app/script.js"
  data-website-id="WEBSITE-UUID"
></script>
```

Notes:

- Vercel and most CDNs add no CORS trouble here: Umami sends
  `Access-Control-Allow-Origin: *` on `/api/send` and the script is served
  cross-origin by design.
- Visitor IPs come from Cloudflare (`cf-connecting-ip`), which Umami reads
  automatically; geolocation falls back to Umami's bundled DB if the edge
  strips country headers.
- To exclude your own visits in a browser:
  `localStorage.setItem('umami.disabled', '1')`.

## Giving the client access

Umami v2 self-hosted is effectively single-tenant in the dashboard: every
logged-in user sees all websites. Options, cheapest first:

1. Share a dedicated `client`-role account you create for them (Settings →
   Users), rotated periodically.
2. Wait for/ask about org + per-website member permissions (a Umami Pro / v3
   area) before promising granular access.

## Ops notes

- **Backups**: none yet. The CNPG PV is node-local (`openebs-hostpath-retain`);
  losing the node loses the analytics data. Atlas has the same gap with a
  backup follow-up; wire up barman-cloud (S3) or periodic `pg_dump` to NFS when
  ready. Acceptable while this is only analytics for one site.
- **No session replay**: deliberately off (storage). If it's ever wanted, it
  needs a retention CronJob — self-hosted Postgres has no automatic replay
  purge (see mitchross's `replay-retention-cronjob.yaml`).
- **Rollouts**: the deployment uses `maxSurge: 0` because migrations run at
  pod start; don't "fix" it back to default RollingUpdate.
- **Upgrades**: bump the image tag deliberately in `deployment.yaml`; each bump
  may run migrations. Pin a digest once you trust a version.
- `/api/send` accepts client-supplied IP/UA fields, so counts are good enough
  for traffic reporting, not tamper-proof analytics.