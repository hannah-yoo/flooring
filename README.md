# texture
An archive of fancy named but visually bland interior materials

## Airtable data

GitHub Actions fetches Airtable records at build time and deploys them with the site. The Airtable token stays in GitHub Actions secrets and is not sent to visitors.

1. Revoke the previously exposed Airtable token. Create a replacement with `data.records:read` access to this base only.
2. In the GitHub repository, open **Settings → Secrets and variables → Actions → New repository secret**. Set the name to `AIRTABLE_TOKEN` and paste the replacement token as the value.
3. Open **Settings → Pages**. Set the build and deployment source to **GitHub Actions**.
4. Push this repository's changes to `main`, or run **Deploy GitHub Pages** from the **Actions** tab.

The workflow fetches fresh records on each push and once per hour. It publishes the records as public site data, but never publishes the Airtable token.

### Images

Airtable attachment URLs expire after a short time, so the published site never links to them. On every build `scripts/fetch-airtable.mjs` works together with `scripts/bundle-media.mjs`:

1. `fetch-airtable.mjs` writes the latest records to `_site/data/records.json`, then runs the bundler.
2. `bundle-media.mjs` downloads every Airtable attachment image into `_site/media/`, converts JPEGs to WebP (quality 88, EXIF rotation applied), and rewrites the URLs in `records.json` to relative `media/<hash>.webp` paths. It fails the build if any `airtableusercontent.com` URL is left behind.
3. `_site/` is uploaded to GitHub Pages. Neither `_site/` nor the downloaded images are committed (`_site/` is in `.gitignore`), so Airtable edits and new items appear on the next build.

The workflow does not run `npm ci` itself, so `bundle-media.mjs` installs the pinned `sharp` dependency with `npm ci` when it is missing. Run `npm ci` locally before previewing the bundler by hand.
