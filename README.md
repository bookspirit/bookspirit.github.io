# bookspirit.github.io

The product pages for two open-source programs by bookspirit:

- `/knowledge-app/` — KnowledgeApp, the Qiita reader for Android (Apache 2.0)
- `/resource-monitor/` — ResourceMonitor, the resource monitor for Windows (MIT)
- `/` — the personal page; its top navigation links to the two product pages

The site is plain static HTML, CSS and a little JavaScript. There is no build step. The home page
deliberately shows no product screenshots: the two programs are reached from the top navigation.
The product visuals are live HTML illustrations built from the source; the ResourceMonitor values
are generic, with no real machine data.

## Publish with GitHub Pages

1. Create a public repository named `bookspirit.github.io`.
2. Push the contents of this folder to its `main` branch (the files are already at the root).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
5. The site appears at `https://bookspirit.github.io/`; the two product pages are
   `https://bookspirit.github.io/knowledge-app/` and
   `https://bookspirit.github.io/resource-monitor/`.

`.nojekyll` is included, so GitHub Pages serves the folders as they are.

## What to update when a release changes

- `knowledge-app/index.html`: the version in the hero pill, the close line and the FAQ,
  plus the `releases/latest` links (they always point at the newest release).
- `resource-monitor/index.html`: the facts in the copy (window size, refresh interval)
  if the app changes.
- The screenshots in `assets/share*.jpg` if the first screen changes.

## Local preview

Open `index.html` in a browser, or serve the folder with any static file server:

```powershell
python -m http.server 8000
```

Then open `http://localhost:8000/`.

## Credits

- Type: Urbanist and DM Mono, via Google Fonts (SIL Open Font License).
- Icons: Android, Kotlin, Windows and .NET from the SVG Logos set; GitHub from Simple Icons.
  All marks belong to their owners and are used only to name the platforms the two programs run on
  (see `assets/icons/icons-credits.json`).
- The site icon and the avatar are the bookspirit account icon (`assets/avatar.png`).
- The KnowledgeApp and ResourceMonitor icons come from the two projects.
