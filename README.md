# eladsimantov.github.io

Personal website of Elad Siman Tov: PhD student in Mechanical Engineering at the Technion (eNaBLe Lab).
Live at **https://eladsimantov.github.io**.

Plain static HTML + CSS. No build step: `.nojekyll` tells GitHub Pages to serve the files as they are.

## Layout
| Path | What |
|---|---|
| `index.html` | Home page: hero, news, research, publications, robots & teaching, projects, experience, contact |
| `news/*.html` | News posts (copy an existing one as a template) |
| `assets/css/site.css` | All styling (light + dark mode) |
| `assets/img/` | Portrait, favicon, figures (`news/`, `research/`, `projects/`) |
| `assets/files/` | PDFs (posters, abstracts) |
| `404.html` | Not-found page |

## Common updates
- **News item:** add an `<li>` at the top of the `#news` list in `index.html`. For a longer post, copy `news/2026-canada-wcb-biorob.html`.
- **Publication:** add an `<li class="pub">` in `#publications`.
- **Project:** add a `<div class="course">` in `#projects`, or an `<article class="card">` in `#robots`.

## Preview locally
```bash
python -m http.server 8000
# open http://localhost:8000
```
