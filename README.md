# SkywardRecomp Website

Official static landing page for [SkywardRecomp](https://github.com/Ramasanjaya22/SkywardRecomp), directing players to [RecompLauncher](https://recomplauncher.com/game/skywardrecomp) and [GitHub Releases](https://github.com/Ramasanjaya22/SkywardRecomp/releases).

## Deploy to GitHub Pages (New Repository)

1. Create a new public GitHub repository (e.g. `Ramasanjaya22/skywardrecomp-web` or `Ramasanjaya22/skywardrecomp.github.io`).
2. Push this folder:
   ```bash
   git init
   git add -A
   git commit -m "Initial SkywardRecomp landing page"
   git branch -M main
   git remote add origin https://github.com/<your-user>/<your-repo>.git
   git push -u origin main
   ```
3. In GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
   The included `.github/workflows/pages.yml` automatically deploys on every push to `main`.

## Legal

Code is MIT-licensed. No Nintendo game files, assets, or keys are included.
