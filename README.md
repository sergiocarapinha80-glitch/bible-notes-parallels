# Bible – Notes & Parallels: website

Privacy policy (`/`, also `/index.html`) and support page (`/support.html`) for the iPhone app. Plain HTML in `public/`, no build,
no cookies, no trackers, system fonts only (nothing loaded from outside).

## Hosting: Cloudflare Workers static assets

- Config: `wrangler.jsonc` (Worker `bible-notes-site`), headers: `public/_headers`.
- Address until a domain exists: https://bible-notes-site.sergio-carapinha80.workers.dev
- Pull request = preview link, merge to `main` = production, rollback: Workers & Pages > bible-notes-site > Deployments.
- Check locally: `npx wrangler dev` (http://localhost:8787) or `npx wrangler deploy --dry-run --outdir /tmp/bn`.

### One-time setup (Cloudflare account signed in with Google, the same as Curve Out), in this order

1. Workers & Pages > Create > Import a repository > `bible-notes-parallels`. Project name `bible-notes-site`,
   root directory `/`, build command empty, deploy command `npx wrangler deploy`, production branch `main`,
   turn on "Builds for non-production branches". Run the first build and open the address above.
2. Only then merge this branch: from that moment the old GitHub Pages addresses forward to Cloudflare.
3. App Store Connect: change the Privacy Policy URL (App Privacy, editable any time) and the Support URL
   (version page, goes out with the next app version).
4. After the version with the new Support URL is live: Settings > Pages > turn GitHub Pages off and delete the
   two forwarding pages (`index.html`, `support.html` at the repo root).

## Old address (GitHub Pages)

GitHub Pages cannot send real redirects. The root `index.html` and `support.html` are forwarding pages
(meta refresh + canonical + noindex) so https://sergiocarapinha80-glitch.github.io/bible-notes-parallels/
and `.../support.html` keep working until App Store Connect points to the new address.
