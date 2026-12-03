# Preprint Title Remix

A small classroom/group exercise: draw a random handful of nouns, verbs and adjectives from astro-ph and ML preprint vocabulary, then arrange them (plus connector words) into new arXiv-style paper titles.

## Use it
Open the GitHub Pages link for this repository, or open `index.html` in any browser.

- **Draw new words** pulls 2, 3 or 2–3 random words from each list.
- Tap words to add them to the title; tap a placed word to select it, then move it, toggle `-ing` on verbs, or remove it. Drag also works on desktop, and arrow keys move the selected word.
- **Submit to listing** adds the title to the session's mock listing.
- Edit the word lists under "Edit the word lists" at the bottom of the page, or change the `DEF` object in `index.html` to change the defaults.

## Host on GitHub Pages
1. Create a new public repository and upload `index.html`, `README.md` and `.nojekyll`.
2. In the repository go to **Settings → Pages**, set **Source** to "Deploy from a branch", choose `main` and `/ (root)`, and save.
3. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.

Everything is in one HTML file with no build step; only the fonts load from Google Fonts.
