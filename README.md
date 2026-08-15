# Community falls prevention in regional NSW

A small static website making the case for a community-driven, volunteer-delivered falls
prevention program in regional, rural and remote New South Wales, and recruiting the three
groups whose participation makes it viable.

It accompanies a grant application. It is not the grant application, and it is not the full
evidence paper rendered as HTML — the paper is linked as a PDF download.

Live site: <https://stu2454.github.io/fall-prevention-program-site/>

## Files

| File | What it is |
|---|---|
| `index.html` | Landing page |
| `problem.html` | The challenge — scale of falls, and the workforce constraint |
| `how-it-works.html` | The model — two tiers, four points of clinical input, governance |
| `evidence.html` | Does it work? — four programs, the economics, and the limitations |
| `involved.html` | Get involved — host, lead, or support clinically |
| `paper.html` | Evidence base — download, figure sources, reference list |
| `styles.css` | The one and only stylesheet |
| `figure1-shift-left-continuum.svg` | Figure 1, standalone, for reuse |
| `og-image.png` | Social media preview image (generated from Figure 1) |
| `Shifting-Left-Falls-Prevention-Paper.pdf` | The full paper, linked from `paper.html` |
| `Shifting-Left-Falls-Prevention-Paper.docx` | Source document the PDF was generated from |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |
| `robots.txt`, `sitemap.xml` | Search engine basics |

There is no build step, no npm, no framework and no dependencies. Open any `.html` file in a
browser and it works.

## Editing the site

**To change wording**, open the relevant `.html` file in any text editor and edit the text
between the tags. Leave the tags themselves alone.

**To change colours**, open `styles.css` and edit the `:root` block at the very top. Those
colours are used everywhere else in the file, so changing them once changes them everywhere.

**To change the contact address**, search all six `.html` files for `stu2038@gmail.com` and
replace it. It appears in the footer of every page and in the three buttons on
`involved.html`.

### Things to preserve when editing

These are not stylistic preferences. The audience includes people in their seventies,
eighties and nineties, and a falls prevention site that is hard to use defeats itself.

- Body text is 19–20px. Do not reduce it.
- Do not remove the `:focus-visible` or `:focus` rules in `styles.css`. They are what makes
  the site usable without a mouse.
- Do not use `--amber` for text on a white background. It does not have enough contrast. It
  is for borders and for backgrounds behind dark text only.
- Keep every statistic traceable to the table on `paper.html`. If new content needs a figure
  that is not in that table, source it and add it to the table rather than writing it inline.
- No carousels, popups, chatbots, cookie banners, auto-playing media, or analytics that
  would require a cookie banner.

## Regenerating the PDF

The PDF is generated from the `.docx` with LibreOffice:

```sh
soffice --headless --convert-to pdf --outdir . Shifting-Left-Falls-Prevention-Paper.docx
```

## Regenerating the social preview image

`og-image.png` is a 1200×630 render of Figure 1, used as the preview when a link to the site
is shared. If Figure 1 changes, regenerate it by loading the SVG in a browser at that size
and taking a screenshot, or with headless Chrome.

## Deployment

GitHub Pages, from the `main` branch, repository root.

To use a custom domain: add a file named `CNAME` at the repository root containing the bare
domain (no `https://`, no trailing slash), point the DNS at GitHub's servers at your
registrar, then enable **Enforce HTTPS** in the repository settings. The absolute URLs in the
`<link rel="canonical">` and Open Graph tags on each page, and in `sitemap.xml` and
`robots.txt`, will need updating to the new domain at the same time.

## Accessibility

Built to WCAG 2.2 AA. Verified with axe-core 4.10: **zero violations on all six pages**. No
horizontal scrolling from 320px to 1600px, including at 200% browser zoom. Fully keyboard
navigable with visible focus indicators. Usable with CSS disabled.

The contrast checks axe reports as "incomplete" are text inside the inline SVG diagrams,
which axe cannot evaluate. Those were checked by hand and range from 5.6:1 to 8.6:1, all
passing AA.
