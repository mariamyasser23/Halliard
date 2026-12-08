# Hailliard

Static corporate website for https://hailliard.com/.

## Website

`index.html` is self-contained, including embedded imagery, CSS and JavaScript. Open it in a browser for local preview. No backend, package installation or build command is required.

## Hosting

Connect this repository's `main` branch to a static hosting provider that permits commercial websites. Publish the repository root (`.`), without a build command. Add `hailliard.com` and optionally `www.hailliard.com` in the hosting dashboard, then configure the exact DNS records supplied by that provider. Enable HTTPS and verify redirects and mobile layout.

Preserve existing Google Workspace MX, SPF, DKIM and DMARC records. Do not replace DNS nameservers without migrating and validating all existing records. Never commit registrar credentials or email secrets.

Before launch, confirm permission to publish client logos, case details, projected financial figures and team photos. The source deck is not included.
