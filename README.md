# Unicorn website

One-page site for **https://unicornstrips.com**. Plain HTML, CSS and JavaScript in `index.html`, with no build step. Images and videos are in `assets/`.

## Preview

The hero needs http, so don't open the file directly:

```powershell
python -m http.server 8123
```

Then visit http://localhost:8123.

## Hosting

GitHub Pages, from the `main` branch, root folder. `CNAME` holds the domain. Every push to `main` goes live.

## Fonts

Headings use Obviously from Adobe Fonts (kit `pqd0ndh`). Body text uses Inter.

## Distributor form

Set `FORM_ENDPOINT` near the bottom of `index.html` to a URL that accepts a form POST and answers with a 2xx status. While it is empty, the form tells visitors that it isn't available and sends nothing.
