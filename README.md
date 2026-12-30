# mist_resto

Static website for **Mist Cafe and Restaurant** in Danao, Panglao, Bohol. Built with plain HTML, CSS, and JavaScript with no build step.

**Live site (GitHub Pages):** https://dunkedoreo-cloud.github.io/mist_resto/

## Structure

- `index.html` — Single-page site (hero, the house, signature Pyro & platters showcase, food & drinks menu, full-color menu gallery lightbox, guest reviews marquee, FAQ, and visit info)
- `styles.css` — Layout, typography, responsive rules, and animations
- `script.js` — Menu category/group switcher, signature dish showcase, gallery lightbox, review marquee pause toggle, and live Manila open/closed status
- `404.html` — Styled fallback page for broken routes on GitHub Pages
- `.nojekyll` — Disables Jekyll processing so GitHub Pages serves static assets directly
- `images/` — WebP and JPEG photos and menu category previews

## Publish to GitHub Pages

1. Create a public GitHub repository named `mist_resto` under `dunkedoreo-cloud`, or run:
   ```bash
   gh repo create dunkedoreo-cloud/mist_resto --public --source=. --remote=origin --push
   ```
2. Push the `main` branch if you created the repo manually:
   ```bash
   git push -u origin main
   ```
3. In GitHub, go to **Settings > Pages > Build and deployment > Deploy from a branch**, select **`main`** and **`/ (root)`**, and save.
