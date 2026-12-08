# CoffeeConnects

Coming-soon page using static HTML and compiled Tailwind CSS. Contact and location are taken from the supplied CoffeeConnects BRD. No launch date is asserted.

## Local development

Run `npm ci`, then `npm run build`. Serve `site/` using any static HTTP server. Edit `site/index.html` and `src/styles.css`.

## Publishing

Push to `main` to run `.github/workflows/pages.yml`. The workflow builds Tailwind and uploads only `site/`. GitHub repository Settings → Pages should use **GitHub Actions** if automatic enablement is unavailable.

Pull requests run the build, validate the output, and upload an artifact without deploying. Pushes to `main` and manual runs on `main` deploy only after the build succeeds. The deployment job verifies that the uploaded artifact is unexpired and belongs to the same workflow run before publishing it.

Each artifact is named `github-pages-<run-id>-<attempt>` and retained for seven days, so rebuilding a run cannot make deployment select an older attempt's upload. If an upload is missing, expired, or deleted, start a fresh run with **Run workflow**, or choose **Re-run all jobs** to recreate it. If upload succeeded and the artifact still exists but deployment cannot discover it, inspect both job logs and retry only the deployment job while the artifact is retained; longer retention alone does not fix immediate artifact-discovery failures.

Fonts: Bricolage Grotesque and Manrope, self-hosted under their SIL Open Font Licenses. The cup symbol is an original geometric icon; the wordmark is typeset, not a supplied brand logo.
