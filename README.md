# angelyze-demos

Demo stranice Angelyzea na **demo.angelyze.org** (Vercel, statični HTML, bez build koraka).

## Javni dio (indeksira se)
- `/` naslovnica na hrvatskom, `/en/` na engleskom. Obje se generiraju skriptom `build_hub.py` (čuva se u projektnim datotekama, `outreach/hub-src/`); ručne izmjene u HTML-u pregazit će sljedeći build.
- `assets/hub.css` zajednički stil, `sitemap.xml`, `robots.txt`, `llms.txt`.
- SEO/AEO: canonical, hreflang (hr, en, x-default=en), Open Graph i Twitter, JSON-LD (LocalBusiness, WebSite, WebPage, BreadcrumbList, Service s cijenama, FAQPage).

## Privatni demoi (ne indeksiraju se)
- AI asistenti u korijenu (`/santiny` ...), prijedlozi redizajna u `redizajn/`.
- `vercel.json` šalje `X-Robots-Tag: noindex, nofollow` za sve osim naslovnica i javnih datoteka, a svaka demo stranica ima i `<meta name="robots" content="noindex,nofollow">`. Imena demoa se ne navode u robots.txt, sitemapu ni na naslovnici.
- `angelyze-demos.vercel.app` je uvijek noindex; indeksira se samo domena demo.angelyze.org.
- Novi demo: kopiraj postojeću datoteku, zadrži meta noindex i ikone u `<head>`, promijeni objekt `D`, naslov i `og:*`.
