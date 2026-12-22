# trevorpierce11-code.github.io

The root of the GitHub Pages domain. It exists for one reason: Apple looks for
`/.well-known/apple-app-site-association` at the root of a domain, and the
DishDeck site lives in a subfolder (`/dishdeck-site/`, from the dishdeck-site
repo). This file tells iOS that invite links (`/dishdeck-site/invite*`) open the
DishDeck app when it's installed (build 20 and later). Every other page still
opens in the browser.

- `.nojekyll` makes GitHub Pages serve the `.well-known` folder.
- `index.html` sends the bare domain to the DishDeck site.
- `TEAM_ID` in the association file must be the Apple Developer Team ID.

Pages: Settings → Pages → Deploy from a branch → `main` / root. Pages needs the
repo to be public on a free GitHub plan.
