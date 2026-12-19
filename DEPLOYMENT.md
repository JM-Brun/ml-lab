# ML Lab — publication

ML Lab is a Quarto website published at https://jm-brun.github.io/ml-lab/.

## Build and deployment

The canonical publication workflow is [the GitHub Actions publication workflow](https://github.com/JM-Brun/ml-lab/blob/main/.github/workflows/publish.yml).

- Pull requests to `main`: render the Quarto project and verify that the generated site can be built; do not deploy.
- Pushes to `main`: render the complete site to `_site/`, upload the Pages artifact and deploy it.
- Manual run: available through GitHub Actions workflow dispatch.

The workflow uses standard GitHub-hosted Linux runners. GitHub documents standard runners in public repositories as free, independently of private-repository included compute usage: https://docs.github.com/en/actions/concepts/billing-and-usage.

## Required repository setting

In GitHub repository Settings → Pages, select **GitHub Actions** as the build and deployment source. The workflow cannot publish until this setting is active.

## Publishing contract

- Quarto sources (`.qmd`) are canonical.
- `_site/` is generated output and is not committed.
- A successful pull-request build validates rendering, not the mathematical content.
- A page is pedagogically validated only after mathematical, pedagogical and documentary review.
- Draft callouts remain visible until the topic is approved for release.

## Verification after deployment

Check the latest successful `Publish Quarto site` run and confirm:
- the homepage loads;
- the topic catalogue and learning map link to the four initial sheets;
- the foundations sidebar contains vectors/matrices, eigenvalues and SVD;
- the representation sidebar contains PCA;
- each page renders equations and tables correctly.
