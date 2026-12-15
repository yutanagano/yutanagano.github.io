# AGENTS.md

Personal website source (Hugo static site), hosted on GitHub Pages.

## Requirements

- Build with Hugo Extended (CI uses 0.162.1) and Dart Sass installed.
- `public/` and `resources/` are gitignored build artifacts — never commit them.

## Deployment

- Every push to `main` automatically builds and deploys to GitHub Pages via `.github/workflows/hugo.yaml`.
- The workflow overrides the `baseurl` from `hugo.toml` with the Pages base URL at build time, so don't change `baseurl` to fix deployment issues.
