# ADMS website

The website for [ADMS](https://github.com/karthik-the-legend/agentic-disaster-mgmt), a free app that brings published disaster alerts together and estimates whether your town may be covered.

![The ADMS Overview](img/overview.webp)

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
| `snapshot.json` | Alert counts recorded on 25 December 2026, used by the demo |
| `img/` | Screenshots recorded on 27 December 2026 |

`css/tokens.css`, `js/ui.js`, `js/icons.js` and `js/guidance.js` are copies from the app. When the hazards, advice or colours change there, copy them here again so the two agree.

## Licences

MIT for the code. [Inter](fonts/inter-OFL.txt) is under the SIL Open Font License. Icons are from [Lucide](https://lucide.dev), ISC licence.
