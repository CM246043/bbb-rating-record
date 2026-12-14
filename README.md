# BBB Rating Record

This repository publishes a single-page consumer record documenting the Better
Business Bureau (BBB) rating history shown for **AZ Mobile Auto Repair**
(BBB file **1000076760**).

The live GitHub Pages site is at:

**https://cm246043.github.io/bbb-rating-record/**

## What the page documents

The page compares dated BBB screenshots and live checks showing the following
sequence:

| Stage | BBB grade | Complaints displayed |
| --- | --- | ---: |
| Anthem profile | F | 11 unanswered |
| Glendale profile | F | 10 unanswered |
| Glendale profile | D- | 3 unanswered |
| Current Glendale profile | B- | 1 unanswered |

The record also documents:

- that the Anthem profile redirected or disappeared from BBB during the
  captured period;
- BBB's published complaint and customer-review retention terms;
- the distinction between unanswered complaints and a business response;
- the source ledger for each material factual claim;
- a verbatim right of reply and a corrections process; and
- the publicly accessible court, sheriff, BBB, and historical sources linked
  from the page.

The page is not presented as evidence that the business paid for a rating.
It explicitly records that every captured profile identified the business as
**not BBB accredited**.

## Repository structure

```text
.
├── index.html  # Complete site: HTML, CSS, JavaScript, and embedded screenshots
└── README.md
```

The screenshots are embedded directly in `index.html` as data URLs, so the
published site does not depend on a separate image directory. The page is
self-contained except for externally loaded fonts and links to source pages.

## View the site locally

No build step or package installation is required.

From the repository root, start a local static server:

```bash
python3 -m http.server 4173
```

Then open:

**http://localhost:4173/**

Stop the server with `Ctrl+C`.

## GitHub Pages deployment

This repository is configured as a GitHub Pages project site:

- **Published URL:** https://cm246043.github.io/bbb-rating-record/
- **Source branch:** `main`
- **Source folder:** repository root
- **Entry point:** `index.html`

Any update committed to the `index.html` file on `main` is deployed by GitHub
Pages. GitHub Pages settings are managed in the repository under:

**Settings > Pages**

To add or change screenshots, update the corresponding embedded data in
`index.html` and verify the lightbox and page rendering locally before pushing.

## Editing the record

Before changing a factual claim:

1. Keep the claim tied to a dated source, screenshot, live check, court record,
   BBB term, or public source.
2. Preserve fact/opinion labels. The page distinguishes documented observations
   from conclusions and questions.
3. Update the claim-ledger section when a material source or assertion changes.
4. Keep gallery-save dates separate from the date the grade or complaint status
   was observed.
5. Add a dated correction rather than silently rewriting a published claim.

Corrections or substantive responses should include enough source information
for a reader to verify the change independently.

## Page behavior

The page includes:

- a responsive desktop and mobile layout;
- automatic light and dark color schemes;
- sticky grade-summary navigation;
- a screenshot lightbox;
- an interactive three-branch reputation-record mind map;
- source and method-of-record sections; and
- reduced-motion support.
