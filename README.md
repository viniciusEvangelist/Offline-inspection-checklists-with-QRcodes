# Offline Inspection Checklists – `docs` branch

This branch holds only the project documentation, built with [MkDocs](https://www.mkdocs.org/) and the [Material theme](https://squidfunk.github.io/mkdocs-material/). The code lives in `main` and `develop`.

Published site: <https://viniciusevangelist.github.io/Offline-inspection-checklists-with-QRcodes/>

## Running locally

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Open <http://127.0.0.1:8000>. The page reloads on every save.

## Writing documentation

The [contributing guide](https://github.com/viniciusEvangelist/Offline-inspection-checklists-with-QRcodes/blob/main/CONTRIBUTING.md) has the commit format, the review rules and the Definition of Done. The steps below are specific to this branch.

1. Open or pick an issue.
2. Branch off `docs`:

   ```bash
   git fetch
   git switch --no-track -c doc/issue-7-product-vision origin/docs
   ```

   Use the `doc/` prefix. Git cannot have a branch named `docs` and branches under `docs/` at the same time.

3. Edit the Markdown files in `docs/`. A new page also needs a line in the `nav` section of `mkdocs.yml`.

   The site is in English and Portuguese. Each page has a Portuguese twin next to it, such as `vision.md` and `vision.pt-BR.md`, so update both in the same pull request. A new page also needs its Portuguese title in `nav_translations`, in `mkdocs.yml`. A page with no Portuguese twin shows the English text.

4. Run `mkdocs build --strict` before opening the pull request. CI runs the same check.
5. Open a pull request into `docs` with `Refs #7` in the description. The other team member reviews it.
6. After merging, close the issue by hand. `Closes #7` only works in pull requests into `main`.

## Publishing

Every push to `docs`, merged pull requests included, runs `.github/workflows/docs.yml`. It builds the site in strict mode and publishes it to the `gh-pages` branch. Pull requests only run the build.

One-time setup, after the first push to `docs` has created `gh-pages`:

1. Open **Settings → Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Under **Branch**, choose `gh-pages` and `/ (root)`, then click **Save**.

Never edit `gh-pages` by hand, because every deploy overwrites it.
