# EGGS Lab Website

Static website published at https://eggs-lab.github.io/.

## Pages

| URL | File to edit |
| --- | --- |
| `/` | `index.html` |
| `/lab/` | `lab/index.html` |
| `/publications/` | `publications/index.html` |
| `/teaching/` | `teaching/index.html` |
| `/mathbio/` | `mathbio/index.html` |
| `/research/` (not linked in navigation) | `research/index.html` |

The HTML files in `partials/` only redirect historical URLs to the current pages.
Keep them so existing bookmarks and search results continue to work; edit the files
listed above when updating page content.

## Local preview

Run `python3 -m http.server 8080` in the repository directory and open
http://localhost:8080/. Shared styles, scripts, photos, and other assets remain in
`styles.css`, `navigation-guard.js`, `people/`, and `assets/`.
