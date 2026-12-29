# Ange Noubissie, portfolio

Plain HTML, CSS and JavaScript. There is no build step.

- `index.html`: the whole page, English and German
- `img/`: screens and sketches
- `og.jpg`: preview image for shared links
- `cv/`: CV pages and PDFs in both languages (no phone number or street address)

English is the default. Add `?lang=de` to the address to open the page in German.

## Run locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

Import the repository on Vercel, choose "Other" as the framework, and leave the build settings empty.
Every push to `main` updates the live site.
