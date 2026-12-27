# Horizon Atlas Web Edition

A static browser companion for Horizon Atlas, published with GitHub Pages.

## What works in the browser

- Responsive navigation and overview.
- Live public release list from the upstream GitHub Releases API.
- Release notes and asset links.
- Browser-only player-name list stored in localStorage.
- Links to the actual launcher, mod, modpack, server and project documentation.

## Important boundary

This is not a browser build of the Horizon game or the native GPUI launcher. GitHub Pages serves static files and cannot start native processes, access local Minecraft folders, install game files or mods, manage desktop servers, or sync the native launcher's private data. Browser profiles are local to one browser and are not imported into Atlas.

## Deploy

The workflow at `.github/workflows/pages.yml` publishes this directory on pushes to `main`. In the repository's **Settings → Pages**, choose **GitHub Actions** as the build and deployment source if Pages has not been enabled yet.

The expected project URL is:

`https://beluuwuleo1.github.io/horizon-atlas-webclient/`

