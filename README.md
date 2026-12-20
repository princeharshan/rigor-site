# Rigor's site

The landing page, the privacy page, and the two files Rigor checks for updates. GitHub Pages serves this folder as it is. No app code lives here.

- `index.html`: the landing page. Its button says "Coming soon to Mac" while `latest` in `updates.json` is null, and turns into the download once it isn't.
- `film.mp4`, `film.json`, `film-still.jpg`: the film, where each part starts, and what shows before it plays.
- `privacy.html`: what leaves a person's Mac. Read it again before every release.
- `updates.json`, `appcast.xml`: a new version is announced in the first and installed from the second. Both change in the same push, after the release is up.
- `site.css`, `fonts/`: the shared colours, and Inter with its licence.

Get Rigor downloads `Rigor.dmg` from this repo's latest release, so every release carries a file with that exact name. With a custom domain, add a `CNAME` file and change the address in `appcast.xml`.
