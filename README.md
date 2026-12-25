# ML Visualizations

Self-contained interactive visualizations for **Supervised Machine Learning: Regression and Classification**.

The site is pure static HTML/CSS/JavaScript. Every visualization is a single HTML file with no external dependencies, so it can be opened locally or served directly from GitHub Pages.

## Structure

```text
visualizations/
├── index.html                              # Gallery / landing page
├── week1/
│   ├── 01-cost-function-gradient-descent.html
│   ├── 02-implementing-gradient-descent.html
│   └── 03-learning-rate-and-convergence.html
├── week2/
│   ├── 01-feature-scaling.html
│   └── 02-polynomial-regression.html
├── weekN/                                  # Future lessons grouped by week
│   └── NN-topic-slug.html
├── .nojekyll                               # Tell GitHub Pages to serve files as-is
└── README.md
```

## Add a new lesson visualization

1. Create a new self-contained page under the correct week folder, for example:
   `week2/01-logistic-regression.html`
2. Add a card for it in `index.html` linking to the relative path.
3. Test locally by opening `index.html` in a browser.
4. Commit and push — GitHub Pages redeploys automatically.

Recommended file naming:

```text
week<week-number>/<two-digit-lesson-number>-<topic-slug>.html
```

Example: `week1/02-gradient-descent-learning-rate.html`.

## Local preview

Open `visualizations/index.html` directly in a browser, or serve the folder:

```bash
cd visualizations
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy to GitHub Pages

This folder is the GitHub Pages source root. With the repository already connected to `origin` on branch `main`:

```bash
cd visualizations
git add .
git commit -m "Add new visualization"
git push
```

GitHub Pages publishes the repository root at:

```text
https://<username>.github.io/<repository-name>/
```

No build step, bundler, or external CDN is required.
