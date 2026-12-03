# Radlers Spiele – Design- und Technik-Leitfaden

Gilt für **alle** Radler-Spiele: Dito, Spion & Imposter, Werwolf, Boggle, Galgenmännchen, den Bierkasten-Hub und jedes neue Spiel in der Spielehalle. Ziel: Wer ein Spiel kennt, kennt alle.

## 1. Farben (nur heller Modus)

```css
:root{
  --navy:#12315a; --navy-2:#3b5578; --muted:#6b7f99;              /* Text */
  --blue:#1e6fd9; --blue-d:#1455b0; --turq:#14b8c4; --turq-d:#0b8f99; /* Hauptfarben */
  --bg:#eaf6ff; --card:#ffffff; --line:#d5e6f7; --soft:#f3f9ff;    /* Flächen */
  --gold:#ffcf3d; --gold-d:#d9a400; --green:#3cc46b; --green-d:#22994c;
  --red:#ff6b6b; --red-d:#d33b3b; --amber:#f59e0b; --amber-bg:#fff6e0;
  --radius:20px; --shadow:0 8px 24px rgba(18,49,90,.10);
  --spring:cubic-bezier(.34,1.56,.64,1);  /* federnd, mit Überschwingen */
  --ease:cubic-bezier(.65,0,.35,1);       /* weich an- und abbremsen */
  --fast:160ms; --mid:280ms;
}
```

- Hintergrund: Verlauf `#eaf6ff → #fff`, dazu ein paar große, blasse Kreise in Türkis/Blau.
- Kopfzeile: Verlauf Blau → Türkis, unten abgerundet. Links Logo und Spielname, rechts Raum-Code, 🔊 Ton an/aus und **?** für die Regeln. Ganz links ein 🏠-Knopf zurück zum Hub: `https://radlertrinker.github.io/Radlers-Bierkasten/`.
- Jedes Spiel bekommt eine eigene **Akzentfarbe** (für die Hub-Kachel). Die Grundfarben bleiben gleich.

## 2. Schrift und Formen

- Schrift **Nunito** (Google Fonts, Stärken 600–900), Fallback `system-ui`.
- Karten: weiß, `border:2px solid var(--line)`, Radius 20 px, weicher Schatten.
- **Bonbon-Knöpfe** mit 3D-Unterkante (`box-shadow:0 5px 0 <dunklere Farbe>`), die sich beim Antippen eindrücken (`translateY(3px)`).
- Eingabefelder: 3 px Rand, Radius 16 px, Mindesthöhe 54 px, Fokus in Türkis mit Leuchtring.
- Maskottchen: eine **eigene, originale Figur** je Spiel als Inline-SVG, mit den Stimmungen fröhlich, nachdenklich und jubelnd. Sie wippt leicht, blinzelt und springt bei Erfolgen. Keine bekannten Figuren, Marken oder Logos nachbauen.
- Spieler-Avatare: festes Tier-Emoji pro Name (aus dem Namen berechnet) auf einem zarten Farbkreis.

## 3. Bedienung – die 20 Prinzipien

| Prinzip | So setzen wir es um |
|---|---|
| Squash & stretch | Elemente ploppen federnd herein (`scale .6 → 1.12 → 1`) |
| Anticipation | Knöpfe drücken sich vor der Aktion ein |
| Staging | Pro Bildschirm EIN großer Fokus. Dialoge mit unscharfem Hintergrund |
| Pose to pose | Weiche Übergänge zwischen Phasen und Bildschirmen |
| Follow through | Federkurve `--spring` mit Überschwingen |
| Slow in & out | `--ease` für Farb- und Positionswechsel |
| Moving in arcs | Funken und Konfetti fliegen im Bogen bzw. pendeln |
| Secondary action | Sternchen, Maskottchen-Reaktion, kleine Töne |
| Snappy timing | Animationen 150–500 ms. Das Spiel wartet nie auf eine Animation |
| Exaggerated feedback | Erfolge feiern (Funkeln, fliegendes „+2“, Ton, Vibration). Fehler freundlich |
| Solid drawing | 3D-Kanten, Verläufe, Schatten |
| Appeal | Fröhlich, kindgerecht, aufgeräumt. Emojis gezielt |
| Fitts's law | Hauptaktion groß und unten in der Daumenzone (`position:sticky; bottom:0`) |
| Bigger hit areas | Jede Tippfläche mindestens 44 × 44 px |
| Hick's law | Wenige Wahlmöglichkeiten pro Bildschirm, Nebensachen einklappen |
| Miller's law | Infos in kleine Häppchen, kurze Texte |
| Doherty threshold | Eingaben sofort anzeigen (optimistisch), der Server bestätigt im Hintergrund |
| Postel's law | Eingaben großzügig annehmen (Groß/klein, Leerzeichen, eingefügte Links) |
| Jakob's law | Gewohnte Muster: ✕ schließt, ? = Hilfe, Enter sendet, Teilen-Menü |
| Frequency of use | Häufigste Aktion am größten. Name und Raum in `localStorage` merken |

Pflicht in jedem Spiel:
- Töne per WebAudio, abschaltbar. Audio erst nach der ersten Berührung starten (iOS).
- Vibration bei Bestätigung (`navigator.vibrate`, falls vorhanden).
- Konfetti bei Spielende.
- `prefers-reduced-motion` respektieren.
- Ausklappbare Kurzanleitung hinter **?**.

## 4. Technik

- Handy zuerst (Hochformat), am PC spielbar. Kein waagrechtes Scrollen, Safe-Area beachten.
- Muss zuverlässig auf iPhone (Safari), Google Pixel und Samsung laufen. Kein WebRTC.
- Mehrspieler über **Node.js + Express + Socket.IO**. Der Server ist die einzige Quelle der Wahrheit, Clients senden nur Aktionen.
- Spielstand im Arbeitsspeicher, keine Datenbank. Räume nach Inaktivität automatisch löschen.
- Räume mit 4-Buchstaben-Code und QR-Code. Spiel erstellen nur mit Spielleiter-PIN (`HOST_PIN`, Umgebungsvariable). Mitspieler treten ohne PIN bei, doppelte Namen sind nicht erlaubt.
- Reconnect über eine in `localStorage` gespeicherte Spieler-ID (Handy gesperrt, App-Wechsel, WLAN ↔ Mobilfunk). Fällt der Admin aus, wird ein zufälliger anderer Spieler Admin.
- Kaltstart-Anzeige „Server wird gestartet …“, bis die Verbindung steht.
- Missbrauchsschutz: Längen begrenzen, Eingaben escapen, Raumanzahl begrenzen, Rate-Limit.
- Keine externen APIs oder Konten nötig. Inhalte wie Fragen und Begriffe liegen als JSON-Datei im Repo und sind leicht erweiterbar.

## 5. Die Spielehalle (Sammel-Server für neue Spiele)

Ein Repo `Radlertrinker/Radlers-Spielehalle` und **ein** Render-Dienst (Free) für alle neuen Spiele. Das bedeutet einen Kaltstart, eine `HOST_PIN` und einen Verbrauch der Gratisstunden.

```
server.js                gemeinsamer Server (Express + Socket.IO), lädt alle Spiele
lib/raeume.js            Räume, Beitritt, PIN, Reconnect, Admin-Wechsel, Aufräumen
lib/qr.js                QR-Codes (/qr/<spiel>/<CODE>.svg)
public/gemeinsam/        gemeinsames CSS (Abschnitt 1–3), Maskottchen, Töne, Effekte
spiele/<spiel>/logik.js  Spiellogik (Socket.IO-Namespace /<spiel>)
spiele/<spiel>/public/   Frontend unter https://radlers-spielehalle.onrender.com/<spiel>/
spiele/<spiel>/inhalte.json   Fragen, Begriffe usw.
README.md                Einrichtung + Liste aller Spiele
```

- `GET /healthz` weckt den ganzen Server.
- Startseite `/` verlinkt auf den Bierkasten.
- Jedes neue Spiel wird als Kachel in `Radlers-Bierkasten/index.html` (Liste `SPIELE`) eingetragen:
  `{ name, text, icon, farbe, min, max, url: 'https://radlers-spielehalle.onrender.com/<spiel>/', wecken: 'https://radlers-spielehalle.onrender.com/healthz' }`
