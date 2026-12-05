# Paul Pekala — Portfolio

**Live Site:** [https://pjpekala.github.io/portfolio/](https://pjpekala.github.io/portfolio/)  
**Repository:** [https://github.com/pjpekala/portfolio](https://github.com/pjpekala/portfolio)

Personal portfolio built with Python using [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and deployed automatically to GitHub Pages.

## Local Development

```bash
# Activate the virtual environment
source .venv/bin/activate

# Start live-reloading local preview server (http://127.0.0.1:8000)
mkdocs serve
```

To verify links, anchors, and build output locally before pushing:

```bash
mkdocs build --strict
```

## Project Structure

- `mkdocs.yml` — Site metadata, `site_url`, theme configuration, navigation, and strict link validation.
- `docs/` — Markdown pages (`index.md`, `experience.md`, `projects.md`, `about.md`) and custom CSS (`stylesheets/extra.css`).
- `.github/workflows/ci.yml` — GitHub Actions workflow that builds and deploys the site.
- `requirements.txt` / `pyproject.toml` — Python dependencies (`mkdocs-material`).

## Deployment Process

Deployment is automated via GitHub Actions and uses two branches with distinct roles:

| Branch | Purpose |
| --- | --- |
| `main` (or `master`) | **Source branch.** Edit Markdown/config here; pushing triggers a new deploy. |
| `gh-pages` | **Publish branch.** Auto-generated static HTML served by GitHub Pages. Do not edit manually. |

### What Happens on Push

1. Pushing to `main` (or `master`) triggers **Deploy portfolio to GitHub Pages** (`.github/workflows/ci.yml`).
2. The workflow checks out the repository using `actions/checkout@v6` (required because this repository uses Git's `sha256` object format), installs Python `3.12` and `requirements.txt`, and caches `~/.cache` weekly.
3. `mkdocs gh-deploy --force` builds the static site and force-pushes the compiled output to the `gh-pages` branch.
4. **GitHub Pages** (**Settings → Pages → Build and deployment → Deploy from a branch: `gh-pages` / `(root)`**) publishes `gh-pages` to [https://pjpekala.github.io/portfolio/](https://pjpekala.github.io/portfolio/).

> **Notes:**
> - The repository must remain **public** for GitHub Pages to serve on a free GitHub plan.
> - `site_url` in `mkdocs.yml` must match `https://pjpekala.github.io/portfolio/` so canonical links and navigation resolve under `/portfolio/`.

## Privacy Note on `resume_pekala_2026.pdf`

`resume_pekala_2026.pdf` is listed in `.gitignore` and kept local only (not tracked in Git or published in `docs/`). If you want a public "Download Resume" link on the site, export a version with your phone number removed to `docs/assets/resume.pdf` and link to it from `docs/about.md`.
