# Quarto for Grad School & Teaching

An interactive, six-spread digital zine adapted from the supplied Quarto handout. It is a standalone static site: there are no dependencies, build tools, accounts, or tracking scripts.

## Open locally

Open `index.html` in a browser. All activities work without internet (external Quarto documentation links require internet).

## Publish with GitHub Pages

1. Create a new GitHub repository named `quarto-zine` (public if using GitHub Free).
2. Upload `index.html`, this README, and `.nojekyll` to the root of the repository's `main` branch. Commit the files.
3. Go to the repository's **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, then `main` and `/ (root)`. Save.
5. When deployment completes, open the site URL displayed in the Pages settings. It typically follows `https://YOUR-USERNAME.github.io/quarto-zine/`.

## Features

- Six navigable spreads, keyboard navigation, and deep links.
- Flip-open glossary, presentation tool chooser, and setup checklist.
- Copyable terminal commands and starter QMD download.
- Live, simplified Markdown-to-slide playground with downloadable source. It is not a full Quarto or Reveal.js renderer.
- Mobile-friendly layout and printable spreads.

To update the zine, edit `index.html` and commit the changes to the publishing branch.


