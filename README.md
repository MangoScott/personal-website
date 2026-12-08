# Scott Glasgow - Personal Website

Personal site for Scott Glasgow, served by GitHub Pages at [sglasgow.com](https://sglasgow.com). Plain HTML/CSS/JS. No build step, no dependencies.

## Pages

- **index.html** - Homepage with an interactive physics hero (draggable balls linking to projects), three featured project cards, a short about teaser, and contact
- **about.html** - Personal story, from Akron to 39 countries, told as a timeline with stats, a travel strip, and scroll reveals
- **cv.html** - Source for the CV PDF, not linked from the site and marked `noindex`. Carries its own `@media print` rules, regenerate `Scott_Glasgow_CV.pdf` with `python3 tools/cv/render.py`. Keep it in sync with `publications.html`
- **projects.html** - Project cards, newest first (CourtTally in progress, Fresho, FinMango, Raging Robot Radio, and archived work), a "Reach" section, and a closing invite
- **publications.html** - Titled "Writing & Talks". Three highlight cards (paper, op-ed, book), a Talks section (TEDx video, both talk links, venues), then media mentions, podcasts, and earlier research
- **travel.html** - Masonry photo gallery with lightbox, fed by WebP thumbnails
- **speaking.html** - Redirect stub to `publications.html#talks`, kept so old links work. Marked `noindex`
- **404.html** - Not-found page (picked up automatically by GitHub Pages)

## Structure

- **styles.css** - Shared design system (CSS variables, header/nav, cards, gallery, lightbox). `index.html` links it too and carries inline styles only for the physics hero.
- **js/main.js** - Shared mobile menu toggle, scroll reveals (`.reveal`, `.stagger`) and count-up numbers (`data-count`) used by every page
- **images/** - Page images. `images/travel/` holds full-size gallery photos (used by the lightbox); `images/travel/thumbs/` holds 800px WebP thumbnails (used by the grid).
- **Scott_Glasgow_CV.pdf** - The CV as linked from the hero button, the footers, and the About bio. Generated from `cv.html` by `tools/cv/render.py` (headless Chromium, Inter embedded, page count checked); never edit the PDF directly.
- **tools/og/** - Renders the social sharing cards; **tools/cv/** - renders the CV PDF. Both need `pip install playwright` and a Chromium.
- **sitemap.xml / robots.txt** - Search engine plumbing; URLs point at https://sglasgow.com

## Conventions

- The canonical domain is **sglasgow.com** (see CNAME). Keep `og:url`, `twitter:url`, and `link rel="canonical"` tags on that domain.
- Strip EXIF metadata (especially GPS) from any photo before committing it. Any Pillow/ImageMagick re-save without metadata works.
- New travel photos need both a full-size JPEG in `images/travel/` and an 800px-wide WebP in `images/travel/thumbs/`, plus `width`/`height` attributes on the `<img>` tag.
- Mark the current page in the nav with `class="active"`.

## Deployment

Push to `main`. GitHub Pages serves the repository root; the custom domain is configured via the `CNAME` file.

---

Built with intention. © 2026 Scott Glasgow
