# BookmarkMaster

> A bookmark manager - save website names and URLs, visit them and delete them, all stored locally in your browser - built with HTML, CSS, JavaScript and Bootstrap.

![HTML](https://img.shields.io/badge/HTML-Static-E34F26)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E)
![Bootstrap](https://img.shields.io/badge/Bootstrap-Vendored-7952B3)
![Platform](https://img.shields.io/badge/Platform-Web-0175C2)

## What is it?

A small client-side bookmark manager: type a site name and a URL, hit Submit, and the bookmark is saved in your browser and listed in a table with Visit and Delete buttons.

## Features

- Add a bookmark (name + URL) and list it in a numbered table
- Visit a saved bookmark in a new tab, or delete it
- Saved in `localStorage` (key `site`) as JSON, so bookmarks survive a reload
- No account, no server, no database

## Tech stack

| Layer | Technology |
|---|---|
| Markup | HTML (`index.html`, 55 lines) |
| Styling | CSS (`css/style.css`, 52 lines) + vendored Bootstrap (`css/bootstrap.min.css`) |
| JavaScript | Vanilla JS (`js/Script.js`, 67 lines) |
| Storage | `localStorage` only |

## Getting started

No build step - open `index.html` in a browser, or serve the folder with any static server:

```bash
git clone https://github.com/MuhammadGamalHamam/BookmarkMaster.git
cd BookmarkMaster
```

## Project structure

```
index.html        # Form (site name + URL) + bookmarks table
css/bootstrap.min.css   # Vendored Bootstrap
css/style.css     # Custom styles (52 lines)
js/Script.js      # Add / list / visit / delete + localStorage (67 lines)
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
