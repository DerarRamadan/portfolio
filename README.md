# derar.ly — Portfolio (Atelier Zero)

Source for **[derar.ly](https://derar.ly)** — a single-file editorial portfolio (HTML + assets) served via GitHub Pages.

## Structure

```
index.html              # the whole page (inlined CSS/JS — Atelier Zero system)
favicon.svg             # ض serif mark on cream
assets/                 # section artwork + og-cover.png (1200x630)
assets/covers/          # project card covers
cbl-data/               # full-page project screenshots (loaded on demand)
Drar-Ramadan-CV.pdf     # CV (linked from nav + footer)
CNAME                   # derar.ly
```

## Local preview

Any static server works:

```
npx serve .
# or
python -m http.server 8000
```

Open http://localhost:8000 (or http://localhost:3000 for `npx serve`) and confirm all `assets/`, `cbl-data/`, and the CV resolve.

## Deployment

1. Push to the default branch of this repository.
2. Settings → Pages → **Deploy from a branch** → branch `main` / `/ (root)`.
3. DNS at the domain registrar (one-time):
   - `CNAME derar.ly → DerarRamadan.github.io.` **or** A records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - wait for DNS propagation, then verify the Pages custom-domain checkmark.
4. Enforce HTTPS once the certificate is issued.

## Notes

- Open Graph / Twitter Card meta point to `assets/og-cover.png` (1200×630).
- `cbl-data/` images are large; they load lazily when a project card is opened.
- Font stack loads from Google Fonts (Inter Tight / Inter / Playfair Display / JetBrains Mono).
