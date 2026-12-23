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

Requests go to a HubSpot form (portal `52496343`, form `087bbf3c-8fa6-4cc2-ba0c-81dbbf68e6f6`). The code is near the bottom of `index.html`.

- If you change fields in HubSpot, change `HS_FIELDS` to match. A newly required HubSpot field that the site doesn't send makes every request fail.
- Business type values must match HubSpot's Company Type options.
- Leave CAPTCHA off in HubSpot. It rejects requests sent this way.
- State shows only when the country is United States.
- HubSpot has no field for Number of locations, so it goes at the top of the message.
