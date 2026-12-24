# Marco Truong — Portfolio

Personal portfolio and CV website built with [al-folio](https://github.com/alshedivat/al-folio) (Jekyll) and configured for **GitHub Pages** at `https://marcot13.github.io`.

## Structure

- `_config.yml` — Site title, metadata, URL, and theme feature flags.
- `_data/socials.yml` — Email, GitHub, LinkedIn, and optional CV PDF link.
- `_data/cv.yml` — CV content in RenderCV YAML format (rendered on `/cv/`).
- `assets/json/resume.json` — Same CV content in JSONResume format (optional alternative).
- `_pages/about.md` — Home page biography.
- `_pages/projects.md` & `_projects/` — Projects showcase (currently contains placeholder entries to replace with your own).
- `_pages/cv.md` — CV page.
- `.github/workflows/deploy.yml` — Builds and deploys the site to the `gh-pages` branch on push.
- `.github/workflows/render-cv.yml` — Automatically renders `assets/rendercv/rendercv_output/Marco_Truong_CV.pdf` when `_data/cv.yml` changes.

## Deploy on GitHub Pages

1. Create a public repository named **`MarcoT13.github.io`** on GitHub.
2. Push this project to the `main` branch.
3. In GitHub repository settings:
   - Go to **Settings → Actions → General → Workflow permissions** and select **Read and write permissions**.
   - After the first `Deploy site` workflow run creates the `gh-pages` branch, go to **Settings → Pages** and select **Deploy from a branch → `gh-pages` / `/ (root)`**.
4. Your site will be live at `https://marcot13.github.io`.

## Next Customizations

- **Profile picture:** Add your photo at `assets/img/prof_pic.jpg` and uncomment `image: prof_pic.jpg` in `_pages/about.md`.
- **Projects:** Replace the placeholder files inside `_projects/` with your real projects, writeups, and repository links.
- **CV PDF download button:** After `render-cv.yml` generates `assets/rendercv/rendercv_output/Marco_Truong_CV.pdf` (or if you upload your own PDF to `assets/pdf/`), uncomment `cv_pdf` in `_pages/cv.md` and `_data/socials.yml`.
- **Local preview with Docker:** Run `docker compose up` and open `http://localhost:8080`.
