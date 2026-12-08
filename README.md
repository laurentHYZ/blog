# Journal Bleu — blog

A blog with a public reading experience and a built-in admin editor. Articles can be written in
**Markdown** or **org-mode** and are converted to HTML in the browser.

- Live (Coolify): https://blog.apps.blueocean.monster
- Live (GitHub Pages): https://laurenthyz.github.io/blog/

## What is here

| File | Purpose |
| --- | --- |
| `index.html` | The entire application — router, i18n, theme system, Markdown/org parser, admin |
| `content/posts.json` | The published articles that ship with the site |
| `nginx.conf` | Cache policy (no-cache + ETag), gzip, dotfile denial |
| `Dockerfile` | `nginx:1.27-alpine`, copies `nginx.conf`, `index.html` and `content/` |

## Reading

- Article list at `#/`, newest first, filterable by language
- Article view at `#/p/<slug>`
- Five colour themes in the header (Abyss, Lagoon, Drift, Shoal, Dusk) — the same palettes as
  `~/work/academy`, remembered in `localStorage`
- Seven interface languages — fr (default), en, ru, zh, ja, fi, th — the same set as
  `~/work/chalucet`, remembered in `localStorage`

## Writing (admin)

Open `#/admin` and sign in with **admin / fjgh**.

The editor gives you:

- title, language and format (Markdown or org-mode)
- a live preview beside the source
- publish / update, edit and delete
- **Export JSON** — downloads `posts.json`
- **Import JSON** — merges a previously exported file

Supported syntax — Markdown: headings, bold, italic, inline code, fenced code blocks, links,
images, bullet and numbered lists, blockquotes, horizontal rules. Org-mode: `*` headings,
`-`/`+` lists, `*bold*`, `/italic/`, `=code=`, `[[url][text]]` links, `#+BEGIN_SRC` blocks,
and `#+TITLE:`-style keywords are ignored.

## How publishing works — read this before blaming the editor

This is a **static site**, so there is no server to receive your post:

- Publishing writes the article to **this browser's `localStorage`**. You see it immediately;
  other visitors do not.
- To make an article public, click **Export JSON**, then commit the file over
  `content/posts.json` and push. The next deploy serves it to everyone.
- The login is **client-side only**. `admin / fjgh` is checked in JavaScript and both values are
  visible in the page source. It keeps honest visitors out of the editor; it is not security.
  Do not reuse that password anywhere.

If you want true multi-user publishing (write once, visible to everyone instantly), the next step
is a small backend — a JSON API plus object storage, or a headless CMS. The front end is already
shaped for it: replace `savePosts()` and the `fetch("content/posts.json")` call with API calls.

## Run locally

`file://` does not allow `fetch`, so serve over HTTP:

```bash
python3 -m http.server 8765
# open http://127.0.0.1:8765
```

## Deploy with Docker

```bash
docker build -t blog .
docker run --rm -p 8080:80 blog
```

## Deployment

- **Coolify** builds the `Dockerfile` from `main` and serves `blog.apps.blueocean.monster`
- **GitHub Pages** serves `index.html` from `main` / root

Note: the repository previously held a 2023 Hugo demo site. That history is preserved untouched
on the `master` branch; the blog lives on `main`.
