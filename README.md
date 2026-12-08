# bharatghimire005.github.io

Root of the GitHub Pages domain `bharatghimire005.github.io`. It holds only the files
that must sit at the domain root:

- `app-ads.txt` — AdMob seller line for My Goals Tracker. AdMob reads it from
  `https://bharatghimire005.github.io/app-ads.txt` because the Play developer website
  is on this domain. Keep it identical to the Android repo's `docs/store/app-ads.txt`.
- `robots.txt` — allows everything and points to the site's sitemap.
- `index.html` — sends visitors from the bare domain to `/mygoalstracker/`.

The website itself is the separate repo `bharatghimire005/mygoalstracker`
(served at `/mygoalstracker/`). The privacy policy repo `mygoalstracker-privacy`
keeps working at `/mygoalstracker-privacy/`; project sites are not affected by
this repo.

## Publish

Push to `main` of `bharatghimire005/bharatghimire005.github.io`, then in the repo on
GitHub: Settings > Pages > Deploy from a branch, `main`, `/ (root)`.
