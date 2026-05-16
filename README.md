# gridzen-legal

Public landing for Gridzen's legal pages. Served via GitHub Pages at
<https://gridzen.zentechsolution.com>.

The canonical source of these documents lives in the private Gridzen
repo at `docs/legal/`. When the content changes there, sync the
relevant `.md` files into this repo and push to `main`.

## Pages

- `index.md` → /
- `privacy.md` → /privacy/
- `terms.md` → /terms/

## Build

GitHub Pages builds with Jekyll automatically on push to `main`.
No local build is required.

## Custom domain

The `CNAME` file pins the published site to
`gridzen.zentechsolution.com`. DNS records live in GoDaddy alongside
the Resend email-sending records on the same subdomain.
