# PaceStreak Infrastructure

DNS, Cloudflare configuration, deployment topology and operational runbooks for
[PaceStreak](https://www.pacestreak.com).

Copyright (c) 2026 PaceStreak. Licensed under [AGPL-3.0](./LICENSE).

> **This repository is documentation, not automation — for now.** Nothing here
> is applied automatically. The live configuration lives in Cloudflare and
> GitHub; this records what it is, why, and how to recover it. See
> [Why not Terraform yet](#why-not-terraform-yet).

## What is deployed

| Hostname | Serves | Source | Platform |
| --- | --- | --- | --- |
| `www.pacestreak.com` | Public site (**canonical**) | [`web`](https://github.com/PaceStreak/web) | Cloudflare Pages |
| `pacestreak.com` | 301 → `www` | Redirect Rule | Cloudflare |
| `blog.pacestreak.com` | Blog | [`blog`](https://github.com/PaceStreak/blog) | Cloudflare Pages |
| `status.pacestreak.com` | Public status page | [`status`](https://github.com/PaceStreak/status) | GitHub Pages |
| `app.pacestreak.com` | The product | [`app`](https://github.com/PaceStreak/app) | Cloudflare Pages (`pacestreak-app`) |
| `docs.pacestreak.com` | These documents as a website | [`infra`](https://github.com/PaceStreak/infra) `site/` | Cloudflare Pages (`pacestreak-docs`) |
| `api.pacestreak.com` | Backend: TypeScript (Hono) Worker | [`api`](https://github.com/PaceStreak/api) | Cloudflare Workers (**Free** plan, `pacestreak-api`): D1, R2, Queues, cron triggers; Workers Builds deploys on push to `main`, migrations first (a hand `wrangler deploy` is the fallback, and how staging is deployed) |

Mail has two senders. **Zoho** receives and sends `hello@` (`MX`, SPF, DKIM
`zmail._domainkey`); **Brevo** sends the app's mail over SMTP from the API Worker (DKIM
`brevo1`/`brevo2`).
DMARC is `p=reject`. **Do not touch these when changing web hosting**: they
are unrelated and easy to delete by accident, and deleting Brevo's DKIM makes
every app email fail DMARC. See [TOPOLOGY.md](./TOPOLOGY.md).

## Documentation

- **[TOPOLOGY.md](./TOPOLOGY.md)** — DNS records, what each one is for, and the
  non-obvious reasons behind them
- **[RUNBOOK.md](./RUNBOOK.md)** — what to do when something breaks, ordered by
  how often it has actually happened
- **[OPERATING-GUIDE.md](./OPERATING-GUIDE.md)** — the Workers API, email,
  plans, secrets and backups in day-to-day use
- **[DECISIONS.md](./DECISIONS.md)** — choices that are expensive to reverse,
  and why they were made
- [CONTRIBUTING.md](./CONTRIBUTING.md), [SECURITY.md](./SECURITY.md),
  [CHANGELOG.md](./CHANGELOG.md)

## Website

These documents are also published as a website at
[docs.pacestreak.com](https://docs.pacestreak.com) (not indexed by search
engines), built from this Markdown by the Astro site in [`site/`](./site).
The Markdown stays the source: edit it here, and the site follows on the next
build. The site adds search, a decision index, a runbook failure-mode index, a
topology diagram, and pages for every PaceStreak repository and the stack.

## The short version

Four things account for most of the surprises here:

1. **A proxied DNS record with nothing behind it returns `522`, which is worse
   than no record at all.** Before, the hostname does not exist; after, it
   serves a Cloudflare error page that reads as "this product is broken". This
   is why `app`, `docs` and `api` got their records by attaching a custom
   domain to a running deployment (a Pages project, or the Worker's
   `custom_domain` route on `wrangler deploy`), never by hand.
2. **Cloudflare Pages issues a separate certificate per custom domain.** The
   apex and `www` certificates have different SAN lists and different expiry
   dates. One check cannot cover both, which is why the status page monitors
   both.
3. **`GITHUB_TOKEN` can never write to `.github/workflows/`**, no matter what
   the organization's Actions permissions say. That needs a PAT with the
   `workflow` scope.
4. **Cloudflare's edge cache outlives a deploy.** Removing a file from the
   origin does not remove it from the edge; it can keep serving for days.

Each is expanded in the runbook with the symptom that led to it.

## Why not Terraform yet

Terraform for Cloudflare is worth it when there are enough resources that
drift becomes invisible. Right now there are four Pages projects, one
Worker (declared in `api/wrangler.jsonc`, with a staging copy), about fifteen
DNS records and one redirect rule: still small enough
that a written record is honest and an unapplied `.tf` file would be a lie
waiting to happen.

The first trigger, a second environment, has fired: the API has had a
staging Worker since 2026-10-20. It did not tip the balance, because staging
is declared in `api/wrangler.jsonc` next to production, not in the dashboard,
so the drift Terraform would catch is not there. The trigger now is the first
change made in the dashboard that nobody can date or explain, or a second
environment for the Pages sites or DNS. See
[DECISIONS.md](./DECISIONS.md#documentation-over-terraform-for-now).

<!-- where-everything-lives:start -->
## Where everything lives

PaceStreak is several repositories that deploy separately. The
[docs site](https://docs.pacestreak.com) describes all of them, their
topology and the runbook.

| What | Live | Repository |
| --- | --- | --- |
| Marketing site | [www.pacestreak.com](https://www.pacestreak.com) | [`web`](https://github.com/PaceStreak/web) |
| The app | [app.pacestreak.com](https://app.pacestreak.com) | [`app`](https://github.com/PaceStreak/app) |
| The API | [api.pacestreak.com](https://api.pacestreak.com/health) | [`api`](https://github.com/PaceStreak/api) |
| Blog | [blog.pacestreak.com](https://blog.pacestreak.com) | [`blog`](https://github.com/PaceStreak/blog) |
| Status | [status.pacestreak.com](https://status.pacestreak.com) | [`status`](https://github.com/PaceStreak/status) |
| Docs and infrastructure | [docs.pacestreak.com](https://docs.pacestreak.com) | [`infra`](https://github.com/PaceStreak/infra) |
| Org profile and health files | [github.com/PaceStreak](https://github.com/PaceStreak) | [`.github`](https://github.com/PaceStreak/.github) |
<!-- where-everything-lives:end -->
