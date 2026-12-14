# Pawsible Picks

Static affiliate content site (plain HTML + one CSS file, no build step) with buying guides for dog and cat supplies. Designed for GitHub Pages; all internal links are relative so it works from a project subpath.

## Contents

- `index.html` - home page with links to every guide
- `guides/` - eight buying guides (dog beds, cat litter boxes, automatic feeders, heavy-chewer toys, cat trees and scratching posts, dog harness vs collar, pet water fountains, dog crates)
- `about.html`, `disclosure.html`, `privacy.html`, `contact.html`, `404.html`
- `assets/style.css` - shared stylesheet
- `robots.txt`, `sitemap.xml`

## Current setup

- Live at https://pawsible-picks.com (custom domain via the `CNAME` file; HTTPS enforced in GitHub Pages settings).
- Amazon Associates tracking ID for this site: `taylorzwpets-20`. To change it later:
  `grep -rl 'taylorzwpets-20' . | xargs sed -i 's/taylorzwpets-20/new-tag-20/g'`
- Every page has a `<link rel="canonical">` to https://pawsible-picks.com/... and the Cloudflare Web Analytics beacon for this domain.
- Keep these files/tags: `CNAME`, `googlea61a34234d56ee67.html` (Google Search Console), and the `p:domain_verify` meta tag in `index.html` (Pinterest).
- Contact address in `contact.html` is the site owner's email.
