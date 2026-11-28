# Owner Guide: maagaped-home

Day-to-day care of the MaagapEd marketing site. No terminal needed for
routine edits: everything can be done on github.com.

## What Lives Where

| Thing | Where |
|---|---|
| The site you are reading about | `https://www.maagaped.com` |
| This repo | `github.com/ydar996/maagaped-home` |
| The application | `github.com/ydar996/maagaped` (separate, private) |
| The live demo | `https://demo.maagaped.com` |
| Hosting | GitHub Pages, auto-publishes on push to `main` |

## Routine Tasks

### Edit a page

1. Open the file on github.com (for example `index.html`).
2. Click the pencil, edit, Commit changes to `main`.
3. The change is live in under a minute.

### Add a page

1. Add the `.html` file (copy the header/footer block from an existing
   page and give it a unique `<title>` and `<meta name="description">`).
2. Add its URL to `sitemap.xml`.
3. Link it from at least one public page.

### Give someone edit access

Repo Settings -> Collaborators -> add their GitHub username. They get
access to this repo only; they never see app code or the server.

## Things That Must Not Break

1. **`CNAME`**: deleting or editing it unlinks `www.maagaped.com`.
2. **App links**: every page must keep a working link to
   `https://demo.maagaped.com` (nav or footer).
3. **`sitemap.xml`**: must list every public page. Remove a page? Remove
   its sitemap entry too.
4. **The two `*-m7k2.html` pages**: they are `noindex` and unlinked on
   purpose. Never link them publicly.
5. **Unique SEO tags**: never copy a title or description from another
   page.

## If the Site Goes Down

1. Check `github.com/ydar996/maagaped-home` -> Settings -> Pages still
   shows "Your site is live".
2. Check Namecheap DNS: `www` must be a CNAME to `ydar996.github.io`.
3. Check the `CNAME` file still exists at the repo root with
   `www.maagaped.com` inside.
4. If the apex (`maagaped.com` without www) fails, that redirect lives
   on the Droplet's Caddy config, not here.
