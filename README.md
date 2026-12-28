# ADMS website

The website for [ADMS](https://github.com/karthik-the-legend/agentic-disaster-mgmt), a free app that brings published disaster alerts together and estimates whether your town may be covered.

![The Response Centre in ADMS](img/response.webp)

**ADMS is not an official warning service.** Nothing on this website is live. For current warnings in India, use [SACHET](https://sachet.ndma.gov.in/). In an emergency in India, call 112.

## View it

It is plain HTML, CSS and JavaScript with nothing to build. Start any web server in this folder and open the address it prints:

```
python -m http.server 8080
```

Opening `index.html` directly will not work fully, because browsers block its scripts without a server.

## Files

| Path | What it is |
|---|---|
| `index.html` | The page |
| `css/`, `js/` | Styles and scripts |
| `snapshot.json` | 165 public alerts recorded on 28 December 2026, used by the globe, the diagram and the map |
| `img/` | A picture of the app from 28 December 2026, and the Earth from NASA Blue Marble |

Do not edit these files here. They are made from the app's repository, so that the website and the app agree:

```
python scripts/export_site.py ../adms-website
```

## Licences

MIT for the code. The fonts in `fonts/` (Inter, Manrope, IBM Plex Mono, Noto Sans Devanagari) are under the SIL Open Font License. Icons are from [Lucide](https://lucide.dev), ISC licence.

We acknowledge the use of imagery from NASA's Global Imagery Browse Services (GIBS), part of NASA's Earth Science Data and Information System (ESDIS). NASA does not endorse ADMS.
