# SpatialForge project page

A responsive, English-language static research page. No build step, external font requests, CDN dependencies, analytics, or server-side services are required.

## Preview

From this directory:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080` in a browser. A local server is recommended for clipboard support and consistent browser behavior.

## Links

Edit `site-config.js`:

- `huggingfaceUrl`: preconfigured to the supplied SpatialForge dataset path.
- `githubUrl`: set to the actual repository URL. Until supplied, GitHub is visibly marked as coming soon and never points at an invented repository.
- `paperUrl`: set to an actual paper URL. Until supplied, the Abstract button leads to the abstract section.

The supplied `CameraReady2027.pdf` and `AnonymousSubmission2027.pdf` are AAAI formatting templates, not the SpatialForge paper. They are intentionally excluded. The citation currently contains only verified title and author information; update its publication fields when available.

## Deploy to GitHub Pages

1. Place these files at the root of a dedicated project-page repository, or in the `docs/` directory of the code repository.
2. Commit and push them to GitHub.
3. In repository **Settings → Pages**, choose **Deploy from a branch**.
4. Select the branch and the root or `docs/` folder, matching step 1.
5. Save and open the generated Pages URL.

All asset paths are relative, so the page works beneath a repository subpath. `.nojekyll` disables Jekyll processing.

## Content and assets

Images are optimized WebP derivatives and crops of the figures supplied by the authors. No new experimental predictions or results are generated. Benchmark values come from the supplied `main_blue.tex`. Dataset size follows the manuscript's rounded 10M/2.8M presentation.

The page includes keyboard-accessible task tabs, answer reveal, a full main-results comparison table, enlarged figures, and citation copying. Users who prefer reduced motion receive static transitions.

The files are ready for local review; the GitHub and optional paper URLs should be configured before public deployment. No site has been published by this local build.

The page highlights the supplied task-taxonomy and data-source figure, interactive examples for all six tasks, a single pipeline diagram, and the complete main benchmark table. Table values and emphasis are reproduced from `main_blue.tex`.

## Page layout

The layout follows the supplied SpaceVista reference: a centered academic title, authors and dark resource buttons, followed by Abstract, Dataset and task examples, Data Pipeline, Experiments, and BibTeX. The footer credits the layout reference. All scientific content and figures are from SpatialForge.

The task-focused content is preserved: the full taxonomy/distribution figure, six interactive examples with verbatim questions and answers, one pipeline figure, and the complete main results table. Desktop and mobile layouts are supported, with horizontal scrolling confined to the results table.

## Typography

Uses the reference page's font families: locally bundled Source Serif 4 for the project title, Montserrat for section headings, the same system sans-serif stack for body text, Georgia for subsection headings, and Roboto Mono for BibTeX. Font files and their SIL Open Font Licenses are included in `assets/fonts/`. Titles, body text, task answers, and table values use larger type for readability.

The original SpatialForge blue-purple accents are retained in the dataset button, selected task tab, answers, and highlighted results, with soft blue and green task categories. The academic layout and enlarged typography are unchanged.
