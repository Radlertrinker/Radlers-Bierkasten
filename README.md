# Radlers Bierkasten – alle Spiele

Eine Startseite mit allen Radler-Spielen. Ein Klick auf eine Kachel öffnet das Spiel unter seiner eigenen Adresse. Die Spiele bleiben getrennte Dienste und werden nicht verändert.

- **Filter „Wie viele seid ihr?“**: Er zeigt nur Spiele, die zur Spielerzahl passen. Die Auswahl wird im Browser gemerkt.
- **Aufwecken**: Beim Öffnen der Seite wird jeder Render-Dienst über `/healthz` angepingt. So sind die kostenlosen Server meist wach, bis ihr euch entschieden habt. Die Kachel zeigt „wird geweckt …“ und dann „● wach“.
- **Design**: wie Dito (Farben, Schrift, Karten, Radler-Maskottchen).

## Spiele eintragen

Oben in `index.html` steht die Liste `SPIELE`:

```js
{ name: 'Werwolf', text: '…', icon: '🐺', farbe: '#12315a', min: 8, max: 20, url: 'https://radlers-werwolf.onrender.com', server: true, dunkel: true },
```

- `url: ''` bedeutet, das Spiel ist noch nicht online. Die Kachel wird dann ausgegraut.
- **Bitte prüfen:** Die Adressen von Spion und Werwolf sind die Render-Standardnamen. Sie stimmen nur, wenn du die Dienste genau so benennst. Boggle öffnet die Seite auf GitHub Pages und weckt über `wecken` den Server auf Render.

## Zurück zum Hub

Alle Spiele haben oben einen 🏠-Knopf, der fest auf `https://radlertrinker.github.io/Radlers-Bierkasten/` zeigt. Groß- und Kleinschreibung zählt.

## Veröffentlichen (kostenlos, ohne Server)

**GitHub Pages:** Repo → Settings → Pages → Branch `main`, Ordner `/ (root)` → Save. Die Adresse ist dann `https://radlertrinker.github.io/Radlers-Bierkasten/`.

Alternativ als **Render Static Site**: Publish Directory `.`, kein Build-Befehl. Eine Static Site schläft nicht ein.

## Später möglich

Alle Spiele auf einem Server zusammenlegen (`/dito`, `/spion`, `/werwolf`). Dann gibt es nur einen Kaltstart und ein gemeinsames Login per Spielleiter-PIN. Dafür müssen die bestehenden Spiele umgebaut werden, deshalb ist das ein eigener Schritt.

## Weitere Dateien

- [DESIGN.md](DESIGN.md): einheitlicher Design- und Technik-Leitfaden für alle Radler-Spiele
- [SPIELIDEEN.md](SPIELIDEEN.md): Ideenliste. Mit `✅ bauen` markierte Spiele baut die tägliche Aufgabe in der Spielehalle.
