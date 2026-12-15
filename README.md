# CanXSoft public files

Everything here is public at https://canxsoft.github.io/ (GitHub Pages, served from `main`).
The company website is https://canxsoft.com; link to it for the company itself, and use this
site for files an app or store listing must point at.
Use it for anything CanXSoft's apps and websites need people to reach: privacy policies,
support pages, licence files, and small sites.

- One folder per app or site, named after it: `cocktail-country/`, and so on.
- An app's privacy policy address is built into the app, so don't move or rename
  `<app>/privacy.html` once an app has shipped. Add pages; don't break links.
- Nothing private: no keys, passwords, customer data or drafts. Anyone can read every file
  and its history.
- `.nojekyll` makes GitHub serve the files exactly as they are.

## Cocktail Country

- `privacy.html` and `support.html`: the App Store's privacy and support pages. The masters
  live in the app's repo under `cocktails/docs/store/`; change both together.
- `savoy-recipes.json`: the 37 recipes from The Savoy Cocktail Book as the app changed them,
  shared under the GNU LGPL, version 3, as their source's licence asks.

## Moving to a canxsoft.com address later

If a subdomain such as apps.canxsoft.com is pointed here (a CNAME record, then the domain set in
this repo's Pages settings), GitHub redirects every canxsoft.github.io link to it, so addresses
already built into shipped apps keep working.
