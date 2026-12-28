# Krishna's Portfolio

Static, single-page portfolio for Krishnaraj Ramachandran.

[Live site](https://krishfemto.github.io/portfolio/)

## Local preview

From the repository root, run:

```sh
python -m http.server 8080
```

Open http://localhost:8080. No npm build or server-side dependencies are required. Keep index.html and assets/ together so relative asset paths resolve.

## Pre-release browser checklist

- [ ] Confirm Home, Skills, Personal Projects, Experience, Certificates, Languages and Contact navigation reaches the correct sections.
- [ ] Test at 390px, 768px and 1440px widths; check for horizontal scrolling and clipped cards.
- [ ] Verify project links lead to their intended public repositories.
- [ ] Navigate links and controls with Tab/Shift+Tab; check that focus is visible.
- [ ] Verify the loading overlay disappears and the main content remains readable if animations are unavailable.
- [ ] Check the hero with reduced-motion enabled and with a slow network; note any motion or loading issues.
- [ ] Inspect the browser console and network panel for failed image requests or JavaScript errors.

Record browser, viewport, and observed results in the pull request. This checklist is a test plan, not a claim that every check has passed.

## Publishing

Keep visual changes on a feature branch until the preview has been checked. The public portfolio is served by GitHub Pages; verify its latest deployment after an approved merge.
