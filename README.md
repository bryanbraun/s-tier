# S-Tier

A single-page web app for creating and sharing tier-lists in the browser.

Vibe-coded and built with HTML, CSS, and vanilla JavaScript modules.

## Run Locally

Serve the project directory with any static file server:

```sh
python3 -m http.server 4173
```

Then open:

```text
http://localhost:4173/
```

## Notes

- Tier list data is stored in the URL for easy sharing.
- Items can optionally have an image. Images stay in the browser (they are never uploaded or put in the URL), so shared links show item names only. Links from a list that had images carry an `img=1` flag so recipients see a note that images are missing.
- There is no backend, database, build step, or runtime dependency.
