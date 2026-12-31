# lachgasleeuwarden.nl

Statische website voor lachgasleeuwarden.nl: lachgas bestellen via WhatsApp, bezorgd in de regio.

## Opbouw

- `_build/`: de generator (Python 3, geen afhankelijkheden) met de inhoud in `_build/content/` en de site-instellingen in `_build/master/site.json`.
- De gebouwde pagina's staan in de hoofdmap (`index.html`, `bezorggebied/`, `lachgas-bezorgen/`, `informatie/`, enzovoort), samen met `sitemap.xml`, `robots.txt`, `manifest.webmanifest`, `sw.js` en de `assets/`.
- `CNAME` en `vercel.json` zijn ingesteld voor lachgasleeuwarden.nl.

## Opnieuw bouwen

```
python3 _build/build.py
```

De gebouwde bestanden worden in de hoofdmap overschreven. Teksten pas je aan in `_build/content/`, instellingen (naam, domein, WhatsApp-nummer, kleuren) in `_build/master/site.json`.

## Publiceren

Koppel deze repository aan Vercel (of een andere statische host) met de hoofdmap als root. Er is geen build-stap nodig: de HTML staat al in de repository.
