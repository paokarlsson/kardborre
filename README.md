# Kardborre

En hyllning till kardborren (*Arctium*), växten som gav idén till
kardborrebandet. En sida om botanik, kardborrebandets historia, roten gobo,
folktro och hur man odlar själv.

## Innehåll

Sidan är en enda lång vy med navigering till fem delar: Växten (de svenska
arterna), Kardborrebandet, Gobo, Folktro och Frön (odling och frökällor).
Överst finns ett mikroskop i SVG: linsen följer pekaren eller fingret och visar
krokarna förstorade. Delarna tonas in när man scrollar, utom när
operativsystemet är inställt på minskad rörelse.

## Köra lokalt

Allt ligger i `index.html`: HTML, CSS och JavaScript utan ramverk eller
beroenden. Typsnitten (Fraunces, Instrument Sans och Space Mono) är inbäddade
som base64 i `<style>`, så sidan gör inga externa anrop. Servera mappen:

```sh
python3 -m http.server 8000   # http://localhost:8000
```

`index.html` går också att öppna direkt i webbläsaren, men då registreras ingen
service worker.

## Publicering

`.github/workflows/deploy.yml` publicerar hela repot på GitHub Pages vid push
till `main`, eller när den körs för hand (*workflow_dispatch*). Sidan hamnar
under `https://<användare>.github.io/kardborre/` om ingen egen domän är inställd
under *Settings → Pages*. Sidans kanoniska adress i `index.html` är
`https://kardborre.se/`. Aktivera en gång under *Settings → Pages → Source:
GitHub Actions*.

## Filer

- `index.html`: hela sidan
- `favicon.ico`, `icons/`: ikonerna
- `manifest.webmanifest`, `sw.js`: det som gör sidan installerbar

## Installerbar webbapp

Sidan går att installera på hemskärmen. Ikonen ligger i `icons/` (SVG,
maskerbar variant och PNG), och `manifest.webmanifest` beskriver appen. Service
workern `sw.js` hämtar alltid från nätet först och faller tillbaka på cachen
utan nät, så sidan går att läsa offline efter första besöket. Den förcachar
sidan, manifestet och ikonerna. Höj cachenamnet (`CACHE` i `sw.js`) när
förcachelistan ändras.
