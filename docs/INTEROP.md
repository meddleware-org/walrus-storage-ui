# Open standards and interoperability: walrus-storage-ui

Store files on Walrus and manage how long each is kept.

Served at `sui-walrus-storage.meddleware.co.uk`.

This page lists what the project speaks today, what is planned, what was considered and does not apply, where someone else can extend it, and what proves each claim. The platform-wide list is [Standards we use](https://meddleware.dev/platform/standards). A row appears there in the same change that turns a standard on.

## Spoken today

- Content Security Policy (W3C), sent as a header
- HTTP Strict Transport Security (RFC 6797)
- Web App Manifest (W3C)
- Robots Exclusion Protocol (RFC 9309) at /robots.txt
- llms.txt (a community convention, not a formal standard)
- WCAG 2.2 level AA with AAA contrast (W3C), tested on every change
- No cookie and no browser storage before an action, tested on every change
- RFC 3339 timestamps
- /.well-known/security.txt (RFC 9116), answered by the ingress for every public host (D157)
- Wallet Standard (connects any compatible wallet, through @meddleware/wallet-adapter)

## Planned

- A sitemap (sitemaps.org protocol) and Open Graph link-preview tags (the roadmap site has its Open Graph tags; the landing page, docs and dashboard have none)
- One source for robots.txt and llms.txt (each repository carries its own copy today: 13 copies)
- RFC 9457 problem details for relay and tip errors

## Considered, not applicable

- Sign-in with a platform account: wallet tools have no accounts; if a tool ever needs one, the browser uses a session held by a backend, with a __Host- cookie, and never holds tokens in script
- Atom, JSON Feed, WebSub, ActivityPub: a tool, not a publishing surface; the content hub and Link in Bio publish feeds and profiles

## Extension points

- The upload flow is @meddleware/walrus-storage-kit; a relay is chosen at run time (the public one or any compatible relay)

## What proves it

- e2e/a11y.spec.ts
- e2e/smoke.spec.ts
- the first-visit storage check (src/e2e.ts)

_Maintained centrally with the platform's interoperability map; changes go through it so every repository says the same thing._
