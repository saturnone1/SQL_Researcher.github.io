# SQL_Researcher

[한국어](README.ko.md) · **English**

> A small static study site for learning SQL in Korean ("learn SQL comfortably in Korean"), published through GitHub Pages.

![Pages](https://img.shields.io/badge/GitHub-Pages-222)
![Stack](https://img.shields.io/badge/stack-HTML%20%7C%20CSS%20%7C%20JS-E34F26)
![Status](https://img.shields.io/badge/status-legacy-lightgrey)

> **Legacy.** An early hand-written HTML/CSS/JS site, kept for the archive and not maintained.

## Structure

```mermaid
flowchart LR
  idx[html/index.html] --> css[styles/style.css]
  idx --> js1[scripts/main.js]
  idx --> js2[scripts/main2.js]
  idx --> img[images/]
```

No build step and no framework.

## Quick start

Open `html/index.html` directly, or serve the repository with any static file server:

```bash
python -m http.server 8000
# then browse http://localhost:8000/html/index.html
```

## Requirements

A web browser; Python (optional) for the local server.

## License

No license file is present in this repository, so all rights are reserved by the owner by default.
