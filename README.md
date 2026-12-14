# Qian Sun | Personal CV Website (INFS 634 Final Project)

Single-page scroll website built with semantic HTML5 and CSS only (no JavaScript, no frameworks).

## Files
- `index.html`  page structure, with comments marking each section
- `style.css`   all styles, organized into numbered sections
- `favicon.svg` initials favicon
- `images/illustrated-avatar.png` illustrated avatar for the About section
- `docs/Qian_Sun_CV.pdf`  two-page CV (pages 2-3 of the CV PDF, without the cover letter)
- `fonts/` locally bundled variable web fonts and their SIL Open Font License files

## Publish on GitHub Pages
1. Put these files in the root of the repository named `<your-username>.github.io`
   (move unrelated old files into a folder called `archived`).
2. Commit and push. In Settings > Pages, publish from the main branch (root).
3. Open https://<your-username>.github.io and test every link, the CV download, and a phone-width window.
4. Do not push anything after the 14 Dec 2026 deadline.

## Final design choices
- Colours: pale pink backgrounds, plum text and buttons, and dusty rose accents.
- Typography: Bricolage Grotesque for headings and DM Sans for body text, with a 16 px base. Both font files are served from `fonts/`.
- Layout: CSS Grid and Flexbox, with breakpoints at 900 px and 640 px.
- Motion: three decorative shapes move slowly in the hero. The checkbox pauses them, and the reduced-motion preference shows a static composition.
- Accessibility: skip link, one h1 with logical h2/h3 order, visible keyboard focus,
  descriptive alt text for the About avatar, and reduced-motion support.

## Different HTML/CSS elements used
Sticky anchor navigation, timeline, expandable <details> panels, rounded tag lists,
description list (languages), project cards, responsive grid, and a CSS background animation.

## AI assistance
AI tools helped draft and review the code and text.
