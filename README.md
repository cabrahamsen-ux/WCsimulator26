# 2026 FIFA World Cup Simulator

A self-contained HTML simulator for the 2026 FIFA World Cup.

## What it does

- Rank teams in all 12 groups.
- Automatically advances top two teams.
- Select the eight best third-place teams.
- Pick winners through the Round of 32, Round of 16, quarterfinals, semifinals and final.
- Saves picks locally in the browser.
- Supports export/import and print/PDF.

## Deploy on GitHub Pages

### Option A: Deploy from the `main` branch

1. Create a new GitHub repository.
2. Upload these files and folders to the repository root:
   - `index.html`
   - `.nojekyll`
   - `README.md`
   - `.github/workflows/deploy-pages.yml` *(optional, but included)*
3. In GitHub, go to **Settings > Pages**.
4. Under **Build and deployment**, choose either:
   - **GitHub Actions**, if using the included workflow, or
   - **Deploy from a branch**, then choose `main` and `/root`.
5. Save. GitHub will publish the site at your GitHub Pages URL.

### Option B: Simple branch deployment

If you do not want to use GitHub Actions:

1. Delete the `.github` folder.
2. Upload `index.html`, `.nojekyll` and `README.md`.
3. Go to **Settings > Pages**.
4. Choose **Deploy from a branch**.
5. Select `main` and `/root`.

## Local testing

Open `index.html` directly in a browser.

## Notes

This is a static site. It does not require a server, database, Node.js or build process.
