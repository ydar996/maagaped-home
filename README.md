# maagaped-home

The public marketing and SEO site for MaagapEd, served at
`https://www.maagaped.com` from GitHub Pages. It is intentionally a
separate repo from the application (`ydar996/maagaped`), so copy changes
ship in seconds and collaborators never touch app code or servers.

## Structure

| File | Purpose |
|---|---|
| `index.html` | Home page |
| `features.html` | Feature detail |
| `about.html` | About MaagapEd / Work Chop Inc |
| `contact.html` | Contact routes |
| `styles.css` | Shared styles for every page |
| `sitemap.xml` | Every public page; update on any add/rename/remove |
| `robots.txt` | Allow all + sitemap pointer |
| `CNAME` | `www.maagaped.com`; NEVER delete, it unlinks the domain |
| `dev-handoff-m7k2.html` | Noindexed developer rules page (unlisted slug, never link it) |
| `readme-m7k2.html` | Noindexed rendered readme (unlisted slug, never link it) |

## App Links Contract

These URLs are contracts, not decoration. Every page must keep a visible
path (nav or footer) to:

- **Live demo / sign in**: `https://demo.maagaped.com`
- **Contact for access codes**: `contact.html` / `support@eworkchop.com`

The demo opens with a workspace access code issued by Work Chop Inc;
there is no public self-register link.

## SEO Requirements

Every public page needs:

- A unique `<title>` and unique `<meta name="description">`
- `<link rel="canonical">` pointing at its own `www.maagaped.com` URL
- Open Graph tags (`og:title`, `og:description`, `og:url`, `og:site_name`)
- Exactly one `<h1>`; semantic headings after it
- Alt text on any images

The home page carries a JSON-LD `SoftwareApplication` block; keep it and
update it when facts change. `sitemap.xml` must list every public page.

## DNS and Hosting

- GitHub Pages serves `main` root on this repo. The `CNAME` file binds
  `www.maagaped.com`; GitHub provisions HTTPS once DNS resolves.
- Namecheap: `www` is a CNAME record to `ydar996.github.io`; the apex
  `maagaped.com` keeps its A record to the Droplet, where Caddy returns
  a 301 to `https://www.maagaped.com` (see
  `maagaped/infra/caddy/Caddyfile` in the app repo).
- `demo.maagaped.com` is the application itself on the Droplet.

## Editing

- No build step. Edit HTML directly, commit, push to `main`; Pages
  republishes in under a minute.
- Local preview: open `index.html` in a browser, or
  `python -m http.server` in this folder.
- House style: no em dashes or en dashes in copy; Title Case headings
  with short words lowercase.
