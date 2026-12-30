# My-Page

Teaching hub, research explainers and portfolio for Harrison Stewart: TA for BYU CCE 114 (Geomatics) and undergraduate research assistant in the BYU Hydroinformatics Lab. Plain HTML, CSS and JavaScript with no build step, so it deploys straight to GitHub Pages.

## Structure

```
index.html                  main page shell
css/style.css               theme tokens (top of file), layout, components
js/data.js                  ALL main-page content: header, sections, cards, links
js/main.js                  renders data.js, popups, share buttons, scroll effects
js/background.js            U.S. contour map background (CONFIG at top)

teach/gis/                  CCE 114 & 414 study hub: guides, flashcards, tests
  data/chNN.js, qgis.js     one content file per chapter (see below)
  gis-core.js               seeded random tests + calculation-question generators
  gis-app.js                hub, study guide, flashcard and test views
  validate.mjs              checks every content file: node teach/gis/validate.mjs
teach/field/                Field Math: 20 surveying and civil calculators
  field-core.js             parsing/formatting (angles, bearings, stations)
  tools/*.js                one F.tool({...}) per calculator
teach/calc/                 Engineering Calculator: graphing, stats, matrices, solver, units
  calc-core.js              parser, evaluator and math (no eval); runs in Node for tests
  calc-app.js               the seven tabs
teach/traverse/             interactive traverse closure & compass rule module
teach/vscode-ai/            guide: VS Code for AI-assisted projects
teach/pdf/                  PDF tools: convert files to PDF, combine PDFs (all in the browser)
  pdf-engine.js             conversions and merging; loads pdf-lib, SheetJS etc. from CDNs on demand
  pdf-app.js                the file list, page picking and downloads

presentations/              talks and class slides (harrisonpstewart.com/presentations/)
  talks.js                  the list of talks; how to add one is at the top of the file
  <slug>/                   one folder per talk
  view.html, viewer.*       full-screen presenter for PDF talks
  deck.css, deck.js         shared look and keys for web decks (reveal.js)
  _web-template/            copy this to start a web deck with speaker notes
research/national-flood-map/ National Flood Map explainer (the map itself is its own repo)
research/fim/               FIM & HAND reading list (every citation checked against Crossref)
calendar/                   calendar page: my events, talks, BYU academic calendar, U.S. holidays
  events.js                 my events (office hours, review sessions); format at the top
  byu.js                    BYU dates, made by update-byu.py (rerun when BYU posts a new year)
  holidays.js               U.S. holidays worked out from their rules
  config.js                 optional: connect a public Google Calendar
research/template/          research explainer template (copy this per project)
research/explainer.css|js   shared styles and behavior for explainers

oneslicer/                  short address (harrisonpstewart.com/oneslicer/) that opens the OneSlicer web app
404.html                    not-found page; also catches /OneSlicer typed with capitals

assets/                     favicon, us-contours.svg (the background map), and the headshot
```

## Editing the main page

Everything on the main page comes from `js/data.js`:

- **Links**: `"#"` means "not ready yet". Clicking it shows a *pending completion* popup. Replace it with a real URL when the page exists.
- **Sections** are made of groups. Each group is `cards`, `list` or `badges`.
- **Research cards** use `actions` (Explainer, Code, Demo, Share) instead of a single link.
- **Icons**: any [Phosphor icon](https://phosphoricons.com) name.
- **Card width**: `span` is out of 6 columns on desktop. Cards stack on phones.

## GIS study content

Each chapter is one file in `teach/gis/data/` that calls `GIS.chapter({...})` with a study guide, flashcards and questions. The material is original and follows the chapter order of Bolstad & Manson, *GIS Fundamentals* (7th ed.), the book for both CCE 114 and CCE 414. It does not reproduce the book.

- Edit a question or card directly in its chapter file, then run `node teach/gis/validate.mjs`.
- **Screenshots**: a guide section can carry `figures: [{ src, alt, caption, w, h }]`. Images live in `teach/gis/img/qgis/` as WebP. They are real captures from **QGIS 3.44 LTR**, the release on the Clyde 234 lab machines, so they match what students see. The validator checks that each file exists and that `w`/`h` match it. Click a figure on the site to see it full size.
- Calculation questions with random numbers live in `teach/gis/gis-core.js` (`gen(...)`).
- Every test URL carries a `seed`, so a shared link rebuilds the same test. Tests print with or without an answer key.

## Field Math calculators

Each calculator in `teach/field/tools/` defines its inputs, a `compute()` that returns results plus the worked steps, an explanation, and a `practice()` that makes random problems. Add a new tool by copying an existing `F.tool({...})` block.

## Engineering Calculator

`teach/calc/` is a graphing calculator for engineering classes, written from scratch (no `eval`, no libraries):

- **Calculate**: implied multiplication, `ans`, variables (`Q = 2.5`), functions (`f(x) = x^2 + 1`), DMS input (`12°30'15"`), lists, matrices, `nDeriv`, `fnInt`, `solve`, and equations typed directly (`2x + 3 = 7`). Each result can be shown as a fraction, in scientific or engineering notation, or in DMS.
- **Graph**: eight functions, pan and zoom, trace, zeros/extrema/intersections found automatically, shaded integrals, and a table.
- **Stats**: lists L1–L6 (paste from a spreadsheet), one-variable statistics, and seven regression models that can be graphed with the data.
- **Matrix**, **Solve** (equation solver with Manning, Hazen–Williams, Darcy–Weisbach, orifice, weir, rational method and beam presets; polynomial roots; linear systems), **Units** and **Constants**.

Everything a student enters is saved in their own browser only. Add a solver preset in the `PRESETS` list in `calc-app.js`, a unit in `UNITS` in `calc-core.js`, or a constant in `CONSTANTS`.

## Writing a research explainer

1. Copy `research/template/` to `research/<project>/`.
2. Edit the JSON block at the top of its `index.html` (title, question, authors, year). The header and the citation are built from it.
3. Replace each dashed guidance box with your own text, and put a figure or embedded demo in the figure slot.
4. In `js/data.js`, set that project's **Explainer** action to `"research/<project>/"`.

Each explainer has **Share**, **Cite** (APA / BibTeX), **Present** (full-screen slides, arrow keys to move) and **Print handout** (clean black-on-white pages).

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy to GitHub Pages

1. Push to `main`.
2. Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`.
3. The site appears at `https://<username>.github.io/My-Page/`.

## License

Copyright © 2026 Harrison Stewart.

The code and my written teaching materials are free software under the
[GNU Affero General Public License v3.0 or later](LICENSE): you can use, study, share and modify
them, and if you distribute a modified version or run one as a public website, you must release
your source under the same license.

Not covered by that license, and not licensed for reuse: my headshot and other personal photos,
the talk slides in `presentations/` (they include work by collaborators and organizations), and
logos, figures or other material owned by others, which belong to their owners.
