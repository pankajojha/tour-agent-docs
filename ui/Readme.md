# Frontend deploy notes (Cloudflare Pages)

Credentials are never stored in this repo. Export them in your shell before deploying:

```bash
export CLOUDFLARE_API_TOKEN=...   # scoped Pages:Edit token — get from the team secret store
export CLOUDFLARE_ACCOUNT_ID=...
```

Use `wrangler@3` — the deploy host runs Node 20, and wrangler 4 needs Node ≥ 22.

## Which project serves which domain

| Domain | Frontend source | Pages project | Default API upstream (`functions/api/[[path]].js`) |
|---|---|---|---|
| findmytour.ai | `find-my-tour-ui/` | `findmytour-ai` (branch `master`) | `lyjuidar2e` (Terraform-managed gateway) unless the `API_ORIGIN` Pages env var overrides it |
| exploreragents.com (legacy) | `tour-planner-ui/` | `exploreragents` | `5dny4g2ebl` (hand-built gateway) unless `API_ORIGIN` overrides it |
| tour-planner-ui.pages.dev | `tour-planner-ui/` | `tour-planner-ui` | preview only, never the live site |

Deploying to the wrong project is the most common mistake: a deploy to `tour-planner-ui` never reaches exploreragents.com.

## Deploy

```bash
# findmytour.ai
cd /opt/tour-planner/find-my-tour-ui
npm run build
npx wrangler@3 pages deploy dist --project-name findmytour-ai --branch master

# exploreragents.com
cd /opt/tour-planner/tour-planner-ui
npm run build
npx wrangler@3 pages deploy dist --project-name exploreragents
```

## Same-origin API rule

Browser traffic always goes same-origin through `https://<site>/api/*`. The Pages Function in `functions/api/[[path]].js` proxies it to API Gateway, and on exploreragents.com it also proxies `/api/cms/*` and `/api/contact-inquiries` to the Strapi CMS (`CMS_ORIGIN`, default `https://ea-cms.finddest.com`). Never point a UI at a raw `*.execute-api.amazonaws.com` URL.

See [findmytour-cloudflare-deployment.md](findmytour-cloudflare-deployment.md) for the full findmytour.ai setup, and [../architecture/architecture-review-2026-10.md](../architecture/architecture-review-2026-10.md) for the two-gateway consolidation item.
