# Active Vision Transformers — project page

The project page as built in the project's own website sources (`website/src` there, the page `index_sections_mid.html`), copied here as
`index.html` with the assets it uses. Plain HTML/CSS/JS, one CDN dependency (IBM Plex Sans from Google Fonts), no build step here: to
change the page, change it there, rebuild, and copy `index_sections_mid.html` and its assets over these.

## Local preview

```bash
# from repo root
python -m http.server -d avit 8000
# open http://localhost:8000
```
