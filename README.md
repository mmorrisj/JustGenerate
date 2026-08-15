# JustGenerate

Also hosts the Aion Innovations site (`aionbuilt.com`) — a single static page at
`index.html` with no build step and no dependencies. Open it in a browser to
preview; there is nothing to install.

> **Note:** the site currently lives in this repo because that is where the work
> was started. If `JustGenerate` is meant to be a product repo, move `index.html`,
> `CNAME`, and `.github/workflows/deploy-pages.yml` to a dedicated repo
> (`aionbuilt` or `mmorrisj.github.io`) — nothing in them is path-dependent.

## Editing the site

Everything is in `index.html`, marked with `TODO` comments in the order worth
filling in:

1. **Hero** — your name and one sentence on what you build. Specific beats broad.
2. **Selected work** — three sharp projects, each linked to a repo or live demo.
   Duplicate an `<article class="project">` block to add another.
3. **Contact** — LinkedIn URL.

Styling is a set of CSS custom properties at the top of the `<style>` block.
Change `--accent` to re-skin the page; light and dark both derive from those
tokens, so they stay in sync.

## Deploying

### GitHub Pages (configured)

`.github/workflows/deploy-pages.yml` publishes the repo root on every push to
`main`. To turn it on:

1. **Settings → Pages → Source: GitHub Actions**
2. **Settings → Pages → Custom domain:** `aionbuilt.com` (the `CNAME` file
   already sets this; the field should populate itself)
3. Add these records in the Cloudflare dashboard, both set to **DNS only** —
   the grey cloud, not the orange one:

   | Type  | Name             | Target                |
   |-------|------------------|-----------------------|
   | CNAME | `aionbuilt.com`  | `mmorrisj.github.io`  |
   | CNAME | `www`            | `mmorrisj.github.io`  |

4. Wait for the certificate, then tick **Enforce HTTPS**.

GitHub provisions HTTPS through Let's Encrypt, which requires seeing the request
reach its own servers. With Cloudflare's proxy enabled the challenge fails
silently and "Enforce HTTPS" stays greyed out. Leave the records on DNS only.

Note this repo must be **public** for Pages to serve it on a free account.

### Bluehost (alternative)

To deploy to existing Bluehost hosting instead, delete `CNAME` and replace the
Pages workflow with:

```yaml
name: Deploy site to Bluehost

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: SamKirkland/FTP-Deploy-Action@v4.3.5
        with:
          server: ${{ secrets.FTP_SERVER }}
          username: ${{ secrets.FTP_USERNAME }}
          password: ${{ secrets.FTP_PASSWORD }}
          protocol: ftps
          local-dir: ./
          server-dir: public_html/
          exclude: |
            **/.git*
            **/.git*/**
            **/README.md
```

Add `FTP_SERVER`, `FTP_USERNAME`, and `FTP_PASSWORD` under
**Settings → Secrets and variables → Actions**, using a dedicated FTP account
from cPanel rather than the main login. Then point Cloudflare at the Bluehost
IP with an `A` record on the apex, again **DNS only** — cPanel's AutoSSL fails
behind the proxy for the same reason GitHub's does.

The tradeoff: Bluehost includes mailboxes for `hello@aionbuilt.com`, which Pages
cannot do. On Pages, use Cloudflare Email Routing (free) to forward to Gmail.
