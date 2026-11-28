# Pawsible Picks

Static affiliate content site (plain HTML + one CSS file, no build step) with buying guides for dog and cat supplies. Designed for GitHub Pages; all internal links are relative so it works from a project subpath.

## Contents

- `index.html` - home page with links to every guide
- `guides/` - eight buying guides (dog beds, cat litter boxes, automatic feeders, heavy-chewer toys, cat trees and scratching posts, dog harness vs collar, pet water fountains, dog crates)
- `about.html`, `disclosure.html`, `privacy.html`, `contact.html`, `404.html`
- `assets/style.css` - shared stylesheet
- `robots.txt`, `sitemap.xml`

## Before publishing

1. **Replace `taylorzw-20`** in every Amazon link with your real Amazon Associates tracking ID, e.g.
   `grep -rl 'taylorzw-20' . | xargs sed -i 's/taylorzw-20/yourrealtag-20/g'`
2. Replace `USERNAME` in `robots.txt` and `sitemap.xml` with your GitHub username (or your custom domain base URL).
3. Contact address in `contact.html` is set to the site owner's email; change it there if needed.
