# Radlers Spielideen

Ziel: **über 10 gute Gruppenspiele** im Bierkasten, für 3–10 Spieler, online über das Handy spielbar, ohne externe Anbindungen. Design und Technik richten sich nach [DESIGN.md](DESIGN.md).

## So funktioniert die Liste

Eine geplante Aufgabe läuft **jeden Tag** und:
1. ergänzt neue Ideen, recherchiert oder selbst erfunden, ohne Doppelte;
2. baut **nur Spiele, die du mit `✅ bauen` markiert hast** (pro Tag höchstens eines, das oberste zuerst), in der [Spielehalle](https://github.com/Radlertrinker/Radlers-Spielehalle), und trägt es danach im Bierkasten ein.

**Status ändern:** In der Zeile `Status:` einfach das Symbol austauschen.

| Symbol | Bedeutung |
|---|---|
| 💡 Idee | neu, wartet auf deine Entscheidung |
| ✅ bauen | freigegeben – wird beim nächsten Lauf gebaut |
| 🔨 in Arbeit | wird gerade gebaut oder ist unfertig |
| 🎉 fertig | online, mit Link |
| ⛔ nein | nicht bauen, nicht wieder vorschlagen |

Bewertung: **Spaß** und **Einfachheit** (wie leicht programmierbar), je 1–5 ★.

## Schon vorhanden

Dito · Spion & Imposter · Werwolf · Boggle · Galgenmännchen

---

## Ideen

### Stadt, Land, Fluss
- **Status:** 💡 Idee
- **Spieler:** 3–10 · **Alter:** ab 8 · **Dauer:** 15–30 min · **Spaß** ★★★★☆ · **Einfachheit** ★★★★★
- **Ablauf:** Ein zufälliger Buchstabe, 5–8 Kategorien (wählbar). Wer fertig ist, drückt „Stopp“, dann haben alle 10 Sekunden Rest. In der Auswertung sieht jeder alle Antworten und kann unpassende per Daumen runter streichen. Einmalige Antwort: 10 Punkte, doppelt vorhanden: 5 Punkte, einziger mit Antwort in der Kategorie: 20 Punkte.
- **Technik:** Ähnlich wie Dito (Eingabe, Abgleich, Abstimmung). Kategorienliste als JSON.

### Zeitstrahl
- **Status:** 💡 Idee
- **Spieler:** 3–10 · **Alter:** ab 10 (Kinderset ab 7) · **Dauer:** 20 min · **Spaß** ★★★★★ · **Einfachheit** ★★★★☆
- **Ablauf:** Jeder hat einen eigenen Zeitstrahl. Reihum kommt eine Karte (Erfindung, Ereignis, Film, Tier-Rekord …) ohne Jahreszahl. Man legt sie per Antippen an die richtige Stelle. Richtig gelegt: Die Karte bleibt und zeigt ihr Jahr. Falsch: Sie fällt weg. Wer zuerst 10 Karten hat, gewinnt. Variante: Alle legen gleichzeitig dieselbe Karte.
- **Technik:** Kartenset als JSON (Text + Jahr), keine Musik und keine Bilder nötig.

### Schätzmeister
- **Status:** 💡 Idee
- **Spieler:** 3–10 · **Alter:** ab 10 · **Dauer:** 15–20 min · **Spaß** ★★★★☆ · **Einfachheit** ★★★★★
- **Ablauf:** Schätzfrage („Wie viele Zähne hat eine Schnecke?“). Alle tippen eine Zahl ein, dann werden alle Schätzungen animiert auf einem Zahlenstrahl aufgedeckt. Am nächsten dran: 3 Punkte, Zweiter: 2, Dritter: 1. Optional darf man auf eine fremde Schätzung setzen.
- **Technik:** Sehr einfach, Fragen mit Antwort und Quelle als JSON.

### Wer bin ich?
- **Status:** 💡 Idee
- **Spieler:** 3–10 · **Alter:** ab 6 · **Dauer:** 15–30 min · **Spaß** ★★★★☆ · **Einfachheit** ★★★★★
- **Ablauf:** Jeder bekommt geheim eine Figur, ein Tier oder einen Beruf. Auf dem eigenen Handy sieht man alle **anderen** Begriffe, nur den eigenen nicht. Fragen werden mündlich gestellt, die anderen antworten per Daumen hoch/runter. Wer seinen Begriff errät, tippt „Hab's!“ und gibt ihn ein. Punkte nach Reihenfolge.
- **Technik:** Einfach, Begriffslisten (Kinder/Erwachsene) als JSON.

### Wer würde am ehesten …?
- **Status:** 💡 Idee
- **Spieler:** 4–10 · **Alter:** ab 12 · **Dauer:** 15 min · **Spaß** ★★★★★ · **Einfachheit** ★★★★★
- **Ablauf:** Frage („… im Urlaub den Pass vergessen?“). Alle stimmen geheim für einen Mitspieler ab, dann wird mit Trommelwirbel aufgedeckt. Punkte bekommt, wer mit der Mehrheit gestimmt hat. Fragenpakete: Familie, Freunde, Party (keine anzüglichen Fragen).
- **Technik:** Sehr einfach, Abstimmung + Auswertung.

### Bluff-Lexikon
- **Status:** 💡 Idee
- **Spieler:** 3–10 · **Alter:** ab 12 · **Dauer:** 20–30 min · **Spaß** ★★★★★ · **Einfachheit** ★★★★☆
- **Ablauf:** Ein seltenes, echtes Wort wird gezeigt. Jeder erfindet eine glaubwürdige Erklärung. Alle Erklärungen und die echte werden gemischt, dann stimmt jeder ab, welche stimmt. Punkte für die richtige Wahl und für jeden, der auf die eigene Erfindung hereinfällt.
- **Technik:** Wortliste mit kurzer, selbst formulierter Bedeutung als JSON.

### Zwei Wahrheiten, eine Lüge
- **Status:** 💡 Idee
- **Spieler:** 3–10 · **Alter:** ab 10 · **Dauer:** 15–25 min · **Spaß** ★★★★☆ · **Einfachheit** ★★★★★
- **Ablauf:** Jeder gibt drei Aussagen über sich ein und markiert die Lüge. Reihum wird eine Person gezeigt, alle tippen die vermutete Lüge an. Punkte für richtiges Raten und für die Person, wenn viele danebenliegen. Toll zum Kennenlernen.
- **Technik:** Sehr einfach, keine Inhaltsdatei nötig.

### Krakel-Post
- **Status:** 💡 Idee
- **Spieler:** 4–10 · **Alter:** ab 6 · **Dauer:** 15–20 min · **Spaß** ★★★★★ · **Einfachheit** ★★★☆☆
- **Ablauf:** Jeder schreibt einen lustigen Satz. Der nächste zeichnet ihn, der übernächste beschreibt nur die Zeichnung, der nächste zeichnet die Beschreibung … Am Ende werden alle Ketten Schritt für Schritt vorgeführt, das sorgt für viel Gelächter. Ohne Punkte, optional mit Lieblingsbild-Abstimmung.
- **Technik:** Zeichenfläche (Canvas, Finger), Bilder als komprimiertes PNG über Socket.IO. Etwas aufwendiger.

### Erklär's!
- **Status:** 💡 Idee
- **Spieler:** 4–10 (2 Teams) · **Alter:** ab 8 · **Dauer:** 20–30 min · **Spaß** ★★★★★ · **Einfachheit** ★★★★☆
- **Ablauf:** Zwei Teams. Eine erklärende Person sieht auf ihrem Handy Begriffe mit 3 verbotenen Wörtern und erklärt so viele wie möglich in 60 Sekunden. Das andere Team sieht dieselbe Karte und drückt „Verboten!“, wenn ein verbotenes Wort fällt. Der Spielleiter wählt den Modus: erklären, zeichnen oder pantomimisch darstellen.
- **Technik:** Timer + Begriffskarten (Kinder/Erwachsene) als JSON.
