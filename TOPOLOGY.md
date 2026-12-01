# Topology

Zone: **`pacestreak.com`**, on Cloudflare (free plan). Nameservers
`dante.ns.cloudflare.com` / `grace.ns.cloudflare.com`.

## DNS records

| Name | Type | Content | Proxy | Why |
| --- | --- | --- | --- | --- |
| `pacestreak.com` | CNAME | `pacestreak.pages.dev` | Proxied | Must resolve so the redirect rule can fire. The target is never fetched — the rule answers at the edge first. |
| `www` | CNAME | `pacestreak.pages.dev` | Proxied | Canonical public site. |
| `blog` | CNAME | `pacestreak-blog.pages.dev` | Proxied | Blog. |
| `app` | CNAME | `pacestreak-app.pages.dev` | Proxied | The product. Written by attaching the custom domain to the Pages project, not by hand. |
| `docs` | CNAME | `pacestreak-docs.pages.dev` | Proxied | These documents as a website (`infra/site`). Written by attaching the custom domain to the Pages project, not by hand. |
| `api` | Workers custom domain | `pacestreak-api` Worker | Proxied | Created by `wrangler deploy` from the `custom_domain` route in `api/wrangler.jsonc`; never create it by hand. |
| `status` | CNAME | `pacestreak.github.io` | **DNS only** | GitHub Pages must validate the domain to issue its certificate; it cannot do that through Cloudflare's proxy. |
| `pacestreak.com` | MX ×3 | `mx.zoho.in`, `mx2`, `mx3` | DNS only | Mail. |
| `pacestreak.com` | TXT | `v=spf1 include:zoho.in ~all` | DNS only | SPF. |
| `zmail._domainkey` | TXT | `v=DKIM1; …` | DNS only | DKIM. |
| `_dmarc` | TXT | `v=DMARC1; p=reject; …` | DNS only | DMARC. |
| `brevo1._domainkey`, `brevo2._domainkey` | CNAME | `b1`/`b2.pacestreak-com.dkim.brevo.com` | DNS only | DKIM for the app's mail, sent through Brevo. |
| `pacestreak.com` | TXT | `brevo-code:…` | DNS only | Brevo domain verification. |
| `pacestreak.com` | TXT | `google-site-verification=…` | DNS only | Search Console. |

### Two senders, one SPF record

SPF lists only Zoho (`include:zoho.in`). Brevo, which sends the app's mail
(verification codes, resets, digests, the monthly backup), is **not** in it,
and that is fine: Brevo sends from its own return-path domain, so its mail
passes DMARC through **aligned DKIM** (`d=pacestreak.com`, the `brevo1`/`brevo2`
keys), not SPF. With `p=reject`, deleting those two CNAMEs would get every app
email rejected. Adding Brevo to SPF is unnecessary and would only spend one of
SPF's ten DNS lookups.

### A CNAME at the apex is not normally legal

RFC 1034 forbids a CNAME coexisting with other records at a name, and the apex
must carry SOA, NS and — here — MX. Cloudflare's **CNAME flattening** resolves
the target server-side and answers with A/AAAA, which is why the apex CNAME and
the Zoho MX records can coexist.

**This is a Cloudflare feature.** Moving DNS to a provider without flattening
(or ALIAS/ANAME) means replacing the apex CNAME with hardcoded A/AAAA records
and maintaining them by hand.

### `status` is the one grey-cloud record

Proxying it would break GitHub's certificate issuance. Once the certificate is
issued the record *can* be proxied, but there is no reason to and it removes a
way for the status page to fail independently of Cloudflare — which is the point
of a status page.

## Redirect rule

### Rules → Redirect Rules → "Redirect apex to www"

```text
When:  Hostname equals pacestreak.com
Then:  Dynamic redirect, 301, preserve query string
       concat("https://www.pacestreak.com", http.request.uri.path)
```

Dynamic rather than static, so `pacestreak.com/pricing` reaches `/pricing`
instead of dumping everyone on the homepage.

**If this rule is deleted, the apex returns 522** — the DNS record points at a
Pages project that does not recognise `pacestreak.com` as a custom domain.

## Cloudflare Pages projects

| Project | Repo | Serves | Branch | Build | Output |
| --- | --- | --- | --- | --- | --- |
| `pacestreak-web` | `PaceStreak/web` | apex + `www` | `main` | `npm run build` | `dist` |
| `pacestreak-blog` | `PaceStreak/blog` | `blog` | `main` | `npm run build` | `dist` |
| `pacestreak-app` | `PaceStreak/app` | `app` | `main` | `npm run build` | `dist` |
| `pacestreak-docs` | `PaceStreak/infra` (root `site`) | `docs` | `main` | `npm run build` | `dist` |

All four are **Git-connected**, so a push to `main` deploys and a push to any
other branch gets a preview at `<branch>.pacestreak-<repo>.pages.dev`. None
needs a Cloudflare API token. Build commands were confirmed from the Pages API
on 2026-10-02, before the docs project existed (its settings are in
[AGENTS.md](./AGENTS.md#the-docs-site-site)); `web`'s build runs a post-build step
(`scripts/csp-style-hashes.mjs`), so the command must stay `npm run build`, not
`astro build`.

### The app's SPA routing

`app` is a single-page app. Its build generates `_redirects` from
`src/routes.json`: each known route prefix is rewritten to the shell, and
everything else gets a real 404 from `404.html`.

```text
/habits   / 200
/habits/* / 200
```

**The target is `/`, not `/index.html`.** Pages normalises `/index.html` to `/`
with a 308, and applies that to rewrite targets too: with `/index.html`, every
deep link (a reload, a shared link, a home-screen shortcut) was redirected to
the home page. That was true from the first deployment until 2026-10-02. See
the runbook.

### Naming

**The convention is `pacestreak-<repo>`**, and `pacestreak-web`,
`pacestreak-blog` and `pacestreak-app` follow it. The docs site is the one
exception: it is `pacestreak-docs`, named for the hostname it serves rather
than for `infra`, whose `site/` folder it builds.

**A Pages project CAN be renamed, from the dashboard.** This is worth stating
plainly because the CLI implies otherwise — `wrangler pages project` offers only
`list`, `create` and `delete`, and the project name appears in the
`<project>.pages.dev` hostname, which together read as "immutable". It is not.

What makes it safe: **the `pages.dev` subdomain does not follow the rename.**
`pacestreak-web` still serves `pacestreak.pages.dev`. Nothing is recreated, so
custom domains stay attached, certificates are untouched, and the Git connection
and deployment history survive. Renaming `pacestreak` to `pacestreak-web` caused
no downtime and no incident on the status page.

The consequence to remember is the inverse of the usual warning: the project
name and its `pages.dev` hostname can disagree permanently, so **do not infer
the project name from the `pages.dev` URL** — check `wrangler pages project
list`.

### `api.pacestreak.com`: a Worker with a custom domain

Since 19 October 2026 the API is the `pacestreak-api` Cloudflare Worker
(TypeScript, Hono) on the **Workers Free** plan (the owner's choice: try Free
first). It uses D1 `pacestreak` (location hint `apac`), R2 buckets
`pacestreak-photos` and `pacestreak-staging`, the queue `pacestreak-jobs` with
dead-letter queue `pacestreak-jobs-dlq`, and three cron triggers. The DLQ has a
consumer in the same Worker that records each dead letter as a crash group,
which the hourly `error_alerts` email reports alongside the app's own crash
reports. Mail is still Brevo, over its SMTP relay (`MAILER=smtp`, `smtp-relay.brevo.com:587`); the `brevo` HTTP-API transport exists in the code but is not selected. All of it is
declared in `api/wrangler.jsonc`.

The hostname is a Workers **custom domain**: `wrangler deploy` created the
proxied record and the certificate when it attached the route to a running
Worker. Unlike the old DNS-only CNAME, `dig +short api.pacestreak.com` shows
Cloudflare's anycast IPs and the API sits behind Cloudflare's edge.

**Deploys:** Workers Builds, on every push to `api` `main`: build
`pnpm run build`, then deploy `pnpm wrangler d1 migrations apply pacestreak --remote && pnpm wrangler deploy`. Migrations land
before the code (that step was added 2026-10-21; before it, migrations were
applied by hand). Staging is deployed by hand with `--env staging`. `wrangler triggers deploy` also counts as a production
deployment; don't run it casually. The scheduler is the cron triggers plus
the queue consumer inside the same Worker; there is no GitHub Actions worker.

**Free-plan limits shape the code:** 10 ms CPU per request or cron (no
`cpu_ms` setting), **50 D1 queries per invocation** (the code budgets 45), 50
subrequests, 100,000 requests a day, and 5 cron triggers per account.
Production uses three, so staging has none. Moving to Workers Paid is the
`PLAN` var in `api/wrangler.jsonc` plus the steps in
`api/docs/rewrite/CUTOVER.md`.

**Staging:** Worker `pacestreak-api-staging` at
`pacestreak-api-staging.alzywelzy.workers.dev`, D1 `pacestreak-staging`, its
own queues (`pacestreak-jobs-staging`, `-dlq`) and buckets, console mail, no
crons. Deploy with `--env staging`.

**Backups:** D1 Time Travel (7 days on Free) plus a nightly copy into Neon
Postgres schema `d1_backup` by `api/.github/workflows/backup.yml`. Neon is
used for nothing else.

History: GCP `e2-micro` VM (2026-09-27), FastAPI Cloud with Neon, Upstash and
an Actions worker (2026-10-11), Workers (2026-10-19). See
[DECISIONS.md](./DECISIONS.md). Whether the FastAPI Cloud app, the Upstash
database and the GHCR images have actually been shut down is **unconfirmed**.

### How `app` got its record

`app.pacestreak.com` was attached as a custom domain on the `pacestreak-app`
project once a real deployment existed, which let Cloudflare write the CNAME.
Never create a record ahead of a deployment: a proxied record pointing at
nothing returns `522`, which reads as a broken product.

> A direct-upload project **can** be connected to a repository afterwards,
> from the project's Settings. The API reports `source: NONE` until one is
> configured, which is easy to misread as "not possible".

## Certificates

| Hostname | Issuer | Notes |
| --- | --- | --- |
| `pacestreak.com` | Google Trust Services | Pages-issued, **separate** cert |
| `www.pacestreak.com` | Google Trust Services | Pages-issued, **separate** cert |
| `blog.pacestreak.com` | Google Trust Services | Pages-issued |
| `app.pacestreak.com` | Google Trust Services | Pages-issued |
| `docs.pacestreak.com` | Google Trust Services | Pages-issued (SAN `docs.pacestreak.com` only, checked 2026-11-30) |
| `api.pacestreak.com` | Google Trust Services | Cloudflare edge certificate, issued automatically for the Workers custom domain |
| `status.pacestreak.com` | Let's Encrypt | GitHub Pages, HTTPS enforced |

Cloudflare Pages issues **one certificate per custom domain**, not one with
multiple SANs — verified 2026-08-28: the apex cert's SAN list is
`[pacestreak.com]` and www's is `[www.pacestreak.com]`, with different
`notAfter` timestamps. That is why `PaceStreak/status` monitors both
independently. An expired apex certificate is a browser interstitial *before*
the redirect ever runs, so it matters even though the apex only redirects.

## Security headers

Every site ships a Content-Security-Policy from its `public/_headers`, and
none allows inline scripts.

| Site | `style-src` | `connect-src` | Notes |
| --- | --- | --- | --- |
| `www` | `'self'` plus the SHA-256 of its one inline stylesheet | `'self'` | The CSS is inlined for first paint; the hash is computed after each build and written into `dist/_headers`. `check-html.py` fails the build if a `<style>` block's hash is missing. |
| `blog` | `'self'` plus the SHA-256 of each inline stylesheet | `'self'` | Same as `www`, over every page in `posts/`, `tags/`, `category/` and `page/`. Shiki's colours become classes served from `/code.css`, so no `style` attribute ships. |
| `docs` | `'self'` | `'self'` | No inline CSS at all: stylesheets are files and Shiki's colours are classes in `/code.css`. |
| `app` | `'self'` | `'self'`, the API, Turnstile | Turnstile (`challenges.cloudflare.com`) is the one third-party script, on auth forms only. Photos go through the API, so R2 is not named. |

An inlined script or a `data:` URI is blocked by the browser **silently**,
which is why the sites run `check-html.py` in CI and Vite/Astro build with
`assetsInlineLimit: 0`.

### `Cache-Control: no-transform` on pages

Cloudflare Web Analytics was enabled on the zone and injected
`static.cloudflareinsights.com/beacon.min.js` into HTML responses. The CSP
blocks it, so it collected nothing and logged a console error on every page,
costing Lighthouse Best Practices points. Page routes now send
`no-transform`, which stops the edge rewriting the HTML. Scoped to page routes
(`/`, `/:page`, `/posts/:slug` …) so it never merges with the immutable
`/_astro/*` and `/assets/*` rules: when two `_headers` rules set the same
header, Pages joins the values with a comma rather than letting the more
specific rule win. Web Analytics was switched off in the dashboard on
2026-10-02; the header stays as a guard against any edge rewrite.

### Files for agents

`www` and `blog` serve `llms.txt` and `/.well-known/ai-catalog.json`, and
`www` registers one read-only WebMCP tool (`find_page`). All three are static
and say nothing about any user.
