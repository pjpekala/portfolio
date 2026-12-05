# Paul Pekala — Portfolio

Personal portfolio built with Python using [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and deployed via GitHub Pages.

## Local Development

```bash
# Activate the virtual environment
source .venv/bin/activate

# Start live-reloading local preview server
mkdocs serve
```

Then open http://127.0.0.1:8000 in your browser.

To run a strict production build locally:

```bash
mkdocs build --strict
```

## Deploying to GitHub Pages

1. Create a GitHub repository:
   - Use **`pjpekala.github.io`** to host at `https://pjpekala.github.io/` (matches `site_url` in `mkdocs.yml`), **or**
   - Use any repo name (e.g. `portfolio`) and update `site_url` in `mkdocs.yml` to `https://pjpekala.github.io/portfolio/`.
2. Initialize git and push to `main`:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio site"
   git branch -M main
   git remote add origin https://github.com/pjpekala/pjpekala.github.io.git
   git push -u origin main
   ```
3. Wait for the **Deploy portfolio to GitHub Pages** GitHub Action to create the `gh-pages` branch.
4. In GitHub repository **Settings → Pages → Build and deployment**, set:
   - **Source:** Deploy from a branch
   - **Branch:** `gh-pages` / `(root)`

## Privacy Note on `resume_pekala_2026.pdf`

`resume_pekala_2026.pdf` is in the repository root and **not** published inside `docs/`. If you want a public "Download Resume" link on the site, export a version with your phone number removed to `docs/assets/resume.pdf` and link to it from `docs/about.md`.
