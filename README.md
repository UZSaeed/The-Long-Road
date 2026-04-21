# The Long Walk — Drug Policy & Race in America

**The Long Walk** is a small, interactive advocacy website presented as a pixel-art “walk” through ~90 years of U.S. drug policy and its racialized enforcement. You move through a side-scrolling timeline, stop at plaques, and open short context cards that connect legislation to outcomes.

This repository is public **as a portfolio artifact** (design, writing, and front-end implementation). The website itself is built to support advocacy and public education.

## Aims

- **Make history legible**: show how “race-neutral” drug laws produced predictable racial disparities in policing, sentencing, and incarceration.
- **Connect policy to lived outcomes**: pair statutes with numbers, incentives, and downstream effects (mandatory minimums, prison expansion, research barriers, retroactivity limits).
- **Invite action**: end with real-world advocacy links and a prompt to “keep walking” beyond the experience.

## What’s in the site

- **Six timeline zones** spanning 1937 → 2026, each anchored to a major policy moment.
- **Plaques & overlays**: approach a plaque and open a card with narrative context, quotes, and key points.
- **Accessible, self-contained build**: a single `index.html` with inline styles and JavaScript (Canvas rendering + UI).

## Controls

- **Walk**: Left/Right arrows or A/D
- **Sprint**: Hold Shift while walking
- **Jump**: Space (also W / Up Arrow)
- **Read plaque**: E
- **Close overlay**: Esc

On touch devices, on-screen buttons appear automatically.

## Run locally

Because this is a static site, you can run it in a few ways:

- **Quickest**: open `index.html` in your browser.
- **Recommended (local server)**:

```bash
python3 -m http.server 5173
```

Then visit `http://localhost:5173`.

## Project status

- **Scope**: single-page experience, no build step.
- **Content**: narrative cards are embedded in `index.html` as HTML strings. If you want to revise tone, citations, or wording, that’s the place to start.

## Notes & disclaimer

- **Advocacy context**: this project is opinionated by design; it is not intended as legal advice or a comprehensive academic survey.
- **Quotes & attribution**: where the site uses quotations, they are presented for historical/critical context. If you spot an attribution you’d like tightened, please open an issue or PR.

## License

No license file is included yet. If you plan to accept outside contributions or want clarity on reuse, add a `LICENSE` (MIT/Apache-2.0 for code is common; content may warrant separate terms).

