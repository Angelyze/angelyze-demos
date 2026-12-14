# angelyze-demos

Demo stranice (statični HTML) za potencijalne klijente Angelyzea: AI asistenti u korijenu, prijedlozi redizajna u `redizajn/`. Svaka stranica je jedna samostalna HTML datoteka.

- Hosting: Vercel (Framework preset: Other, bez build koraka).
- `cleanUrls`: `/santiny` služi `santiny.html`.
- Stranice nisu indeksirane (meta noindex + X-Robots-Tag + robots.txt), a početna stranica ne navodi klijente. robots.txt pušta samo botove za preglede linkova (WhatsApp, Facebook, LinkedIn...).
- Svaka stranica u `<head>` ima ikone (`favicon.svg`, `apple-touch-icon.png`), opis i Open Graph oznake sa slikom `og.jpg`. Kopiraj ih u svaki novi demo i promijeni `og:title`, `og:description` i `og:url`.
- Novi demo: kopiraj postojeću datoteku, promijeni objekt `D` (ime, boje, pitanja i odgovori) i naslov.
