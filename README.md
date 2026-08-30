# FORM — Fitness OS

Static site for GitHub Pages. Everything runs in the browser. Workouts, meals, and settings are saved in localStorage on that device.

## Publish on GitHub Pages

1. Create a new GitHub repository (public).
2. Upload **all files in this folder** to the repo root — including `.nojekyll`, `index.html`, `assets/`, `favicon.svg`, `icon-180.png`, and `manifest.webmanifest`.
   Do not nest them in another folder.
3. In the repo: **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: `main` (or `master`)
   - Folder: `/ (root)`
4. Save. After a minute, open:
   `https://YOUR_USERNAME.github.io/YOUR_REPO/`

This build uses relative paths, so it also works if Pages is served from a project URL like `/YOUR_REPO/`.

## After it is live

- Open the site on your phone → Share / Chrome menu → **Add to Home Screen**
- Use **Settings → Export backup** if you want the same data on another device

## What is included

The full FORM app: onboarding, live workouts, rest timer, nutrition, water, sleep, steps, PRs, charts, dark mode, kg/lb and cm/in.
