# Project page

A single-file, Nerfies-style academic project page for your paper.

## Structure
```
index.html              <- the whole page (HTML/CSS/JS in one file)
static/videos/          <- put your .mp4 files here (teaser.mp4, result_1.mp4, ...)
static/images/          <- put poster/thumbnail images here
```

## Customize
Open `index.html` and search for anything in `[BRACKETS]` — that's title,
authors, affiliations, abstract, links, and captions. Also update the
`<source src="static/videos/...">` paths once you've added your own clips.

## Deploy on GitHub Pages
1. Create a new GitHub repo (e.g. `yourname.github.io` or `my-paper-page`).
2. Push this folder's contents to the repo's default branch.
3. In the repo: Settings -> Pages -> Source -> deploy from branch (main, root).
4. Your page will be live at `https://yourname.github.io/my-paper-page/`.

## Local preview
Just open `index.html` in a browser, or run:
```
python3 -m http.server
```
and visit `http://localhost:8000`.
