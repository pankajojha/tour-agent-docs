# FindMyTour Cloudflare deployment guide

This document captures the recommended deployment process for the FindMyTour frontend when hosted on Cloudflare Pages, with an optional R2 static-hosting path.

## Goal

Deploy the static app in `find-my-tour-ui` to a Cloudflare-managed domain such as `findmytour.ai` without conflicting with the live Cloudflare DNS configuration.

## Recommended architecture

Use Cloudflare Pages for the website itself:

- Frontend: static Vite app
- Hosting: Cloudflare Pages
- Domain: Cloudflare-managed custom domain
- Optional asset storage: Cloudflare R2

Do not use Terraform to create the custom-domain DNS records for a Pages deployment, because Cloudflare Pages owns the custom-domain DNS layer.

## Repository layout

The deployment scaffold lives here:

- `tour-agent-infra/findmytour-tf/`

This folder contains:

- `main.tf` — optional R2 configuration, no custom-domain DNS creation
- `variables.tf` — Cloudflare config inputs
- `outputs.tf` — output values
- `scripts/deploy-pages.sh` — build + deploy to Cloudflare Pages
- `scripts/sync-r2.sh` — optional R2 sync workflow

## Prerequisites

- Node.js 20+
- Terraform >= 1.6 if using the IaC scaffold
- A Cloudflare account with the zone created
- A valid Cloudflare API token with Pages and DNS access

## Cloudflare token permissions

Create a custom token with at least the following:

- Zone
  - Zone: Read
  - DNS: Edit
- Account
  - Cloudflare Pages: Read
  - Cloudflare Pages: Edit

This is the standard minimum for Pages deployment and optional DNS management.

## Deploy to Cloudflare Pages

From the project root:

```bash
cd /opt/tour-planner/tour-agent-infra/findmytour-tf
export CLOUDFLARE_API_TOKEN="your_valid_cloudflare_token"
export CLOUDFLARE_PAGES_PROJECT="findmytour-ai"
bash ./scripts/deploy-pages.sh
```

The script performs:

1. finds the frontend app under `../find-my-tour-ui`
2. runs `npm install`
3. runs `npm run build`
4. uploads the built `dist/` directory to Cloudflare Pages

## Manual deployment alternative

If you prefer to run the deploy directly:

```bash
cd /opt/tour-planner/find-my-tour-ui
npm install
npm run build
npx wrangler@3 pages deploy dist --project-name findmytour-ai
```

## Domain setup

After deployment:

1. Open the Cloudflare Pages project in the Cloudflare dashboard
2. Add the custom domain, such as `findmytour.ai`
3. Add `www.findmytour.ai` if needed
4. Let Cloudflare Pages manage the DNS records for the live domain

This is the recommended and conflict-free setup.

## Optional R2 path

If static hosting via R2 is desired instead of Pages, use the optional bucket flow in `tour-agent-infra/findmytour-tf`:

```bash
cd /opt/tour-planner/tour-agent-infra/findmytour-tf
export CLOUDFLARE_API_TOKEN="..."
export CLOUDFLARE_ACCOUNT_ID="..."
./scripts/sync-r2.sh
```

This path is useful for object storage and CDN-style static hosting, but the Pages path is the default recommendation for an app like this.

## Terraform note

The Terraform scaffold intentionally avoids creating custom-domain DNS records for Pages-managed sites because doing so triggers the Cloudflare duplicate-record conflict.

The safe pattern is:

- Terraform: optional R2 bucket provisioning and validation
- Pages: custom domain ownership and deployment

## Verification checklist

Before going live:

- Cloudflare token is valid and in the shell environment
- Pages project exists in Cloudflare
- Frontend app builds successfully
- Pages custom domain is bound
- The site responds at the expected URL

## Common pitfalls

- Using `sh` instead of `bash` for the deploy script
- Running the script from the wrong directory
- Trying to manage DNS records in Terraform for an existing Pages site
- Using an invalid or expired Cloudflare token

## Recommended final workflow

For future releases:

```bash
cd /opt/tour-planner/tour-agent-infra/findmytour-tf
export CLOUDFLARE_API_TOKEN="..."
export CLOUDFLARE_PAGES_PROJECT="findmytour-ai"
bash ./scripts/deploy-pages.sh
```

This is the project’s standard deployment path.
