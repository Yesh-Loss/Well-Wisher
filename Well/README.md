# New Year site: lock page (Phase B1)

Files: `index.html` (the lock page, self-contained), `robots.txt`.
Not built yet, on purpose: `content/site.js`, the real site. Until it exists, an unlocked visitor sees "the last pieces are still being wrapped" with a Try again button.

## Put it online (GitHub Pages)
1. github.com > New repository. Name it something unguessable, e.g. `ny-7k3q9x`. Public.
2. Add file > Upload files > drag in everything from this folder > Commit.
3. Settings > Pages > Source: Deploy from a branch, branch `main`, folder `/ (root)` > Save.
4. After about a minute the site is at `https://<your-username>.github.io/ny-7k3q9x/`. That exact address goes into the Builder's "New Year site URL" slot.

## Contract with the real site (for the next phase)
`content/site.js` must define `window.NYSite.mount({ root, name, date, lantern })`. The lock page only fetches it once the unlock time has passed.

## Known limit
The lock is soft. Anyone who knows the address can read the files in a public repo. The lock stops her and anyone casually forwarded the link, not a determined person.
