# Halftone.

A temporary site for Halftone Design Club in New Orleans. Static HTML, CSS and JavaScript, with local fonts and no build dependencies.

## Local preview

From this directory:

```sh
python3 -m http.server 8080
```

Open <http://localhost:8080>.

## Editing

- `index.html` — the site, styles and proposed event records.
- `halftone.html` — redirects old preview links to the homepage, preserving their section anchors.
- `assets/fonts/fonts.css` — local UnifrakturCook and Space Grotesk fonts.
- `assets/fonts/licenses/` — the fonts' SIL Open Font Licenses.
- `share.jpg` — the social preview image.

Edit the `eventsData` array in `index.html` to update the proposed gatherings. Dates use `America/Chicago`; expired events stop appearing six hours after their start. Proposed dates and venues remain explicitly unconfirmed. Contact links open the visitor's email application; the site does not collect submissions.

## Hosting

The repository can be served directly by a static host. The document root is the repository root, the entry point is `index.html`, and no build command is required.

For GitHub Pages, select **Settings → Pages → Deploy from a branch → main → / (root)**. `.nojekyll` tells Pages to serve the files without Jekyll processing. Publish updates by committing and pushing to `main`.

Keep the relative asset paths so the site also works below a project URL such as `/halftone/`.

## Fonts

UnifrakturCook and Space Grotesk are distributed under their included SIL Open Font Licenses. Other project content does not have an additional open-source license.
