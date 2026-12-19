# ML Lab — publication

ML Lab is a Quarto website published at https://jm-brun.github.io/ml-lab/.

## Single publication path

The canonical publication workflow is [the GitHub Actions Quarto workflow](https://github.com/JM-Brun/ml-lab/blob/main/.github/workflows/publish.yml).

- Non-draft pull requests to `main`, when they touch paths watched by the workflow, render the Quarto project and verify that the generated site can be built; they do not deploy.
- Draft pull requests are intentionally not rendered. Marking a PR ready for review triggers the build for its latest head.
- Pushes to `main` that touch watched paths render the complete site to `_site/`, upload the Pages artifact and deploy it.
- Manual workflow runs can render a branch, but deploy only when dispatched on `main`.

The workflow currently watches Quarto, YAML, SCSS/CSS, assets, templates and registry paths. Documentation-only changes outside those paths do not trigger a render.

**GitHub Pages must use `GitHub Actions` as its deployment source.** Do not use `Deploy from a branch`.

When Pages is configured to deploy from a branch, GitHub also starts its automatic `pages build and deployment` workflow. That workflow builds the repository with Jekyll rather than publishing Quarto's generated `_site/`. It competes with the Quarto workflow and can overwrite the correct website with a Jekyll rendering of the repository sources. This is the deployment conflict diagnosed on 19 December 2026.

Required setting: repository **Settings → Pages → Build and deployment → Source → GitHub Actions**.

## Publishing contract

- Quarto sources (`.qmd`) are canonical.
- `_site/` is generated output and is not committed.
- The Quarto workflow is the only publisher.
- A successful pull-request build validates rendering, not the mathematical content.
- A page is pedagogically validated only after mathematical, pedagogical and documentary review.
- Draft callouts remain visible until the topic is approved for release.

## Verification after switching the Pages source

1. Trigger the Quarto workflow on `main` (or push the next approved change).
2. Confirm `Publish Quarto site` completes both build and deploy.
3. Confirm no competing branch-based `pages build and deployment` run is created for the same push.
4. Check the homepage, French and English catalogues, learning maps and the four initial topic sheets.
5. Check equations, tables, diagrams, navigation and responsive layout in a browser.

A successful Quarto render or PR build alone does not prove that the public Pages site is serving that artifact.
