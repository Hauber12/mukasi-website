# Musikkapelle Simmerberg e.V. – Website

Website der Musikkapelle Simmerberg (MUKASI), gehostet über GitHub Pages (Branch `main`).

## Aufbau

```
index.html                      Komplette Website als ein Bundle (alle Seiten über #termine, #jugend, #impressum …)
admint.html                     Admin-Tool zum Bearbeiten der Termine (passwortgeschützt)
404.html                        Fehlerseite für nicht vorhandene/alte Links
mukasi/data/termine.js          Termine – wird live von index.html und admint.html geladen
mukasi/data/content-global.js   Inhalte (Chronik, Vorstand, Ehrenmitglieder, Feste) – Quelldatei
mukasi/img/                     Bilder, die index.html zur Laufzeit lädt
mukasi/img/seite/                Fotos/Logo der Seite (aus dem Bundle ausgelagert), Favicon, Link-Vorschaubild
mukasi/img/klein/                verkleinerte Register-Fotos für die Leiste „Unsere Register“ auf der Startseite
mukasi/fonts/                    Quicksand (Logo-Schrift, selbst gehostet, OFL-Lizenz)
mukasi/downloads/                Förderantrag (PDF + Word), Förderverein-Flyer mit Beitrittserklärung (PDF) + Beitrittserklärung (Word) – zum Aktualisieren Datei mit gleichem Namen ersetzen
```

## Termine ändern

1. `admint.html` öffnen und anmelden.
2. Termine anlegen/bearbeiten. Unter **Bild** kann pro Termin ein eigenes Bild aus `mukasi/img/` gewählt werden.
   „Automatisch" wählt ein passendes Bild anhand des Titels.
3. **termine.js herunterladen** und im Repo unter `mukasi/data/termine.js` ersetzen.
   Nach ein paar Minuten ist es online.

Neue Bilder einfach in `mukasi/img/` hochladen – sie erscheinen danach in der Bildauswahl im Admin-Tool.

Die drei Fotos in der Instagram-Karte auf der Startseite sind `mukasi/img/insta-vorschau-1.jpg` bis `-3.jpg`
(quadratisch, ca. 480 × 480 px). Zum Austauschen einfach eine Datei mit gleichem Namen hochladen.

## Wichtig beim Ändern

- `index.html` ist ein exportiertes Bundle. Inhalte aus `content-global.js` sind darin **eingebettet**:
  Eine Änderung an `mukasi/data/content-global.js` allein ändert die Live-Seite nicht.
- Änderungen direkt an `index.html` / `admint.html` (Hover-Fix, Bild pro Termin, Laden von `termine.js`,
  ausgelagerte Fotos, Titel/Vorschau, Datenschutz-Abschnitte Hosting & Kontaktformular,
  Instagram-Karte, mobile Termin-Ansichten, einklappbare vergangene Termine, Footer mobil) müssen auch im Design-Projekt nachgezogen werden,
  sonst sind sie beim nächsten Export wieder weg.
- Bilder werden über ihren Dateinamen referenziert – nicht umbenennen.
- Titel, Beschreibung und Link-Vorschau (WhatsApp, Google) stehen ganz oben in `index.html`.
  Bei einer eigenen Domain dort `og:url` und `og:image` anpassen.
- Seiten werden über Anker verlinkt, z. B. `…/#termine`, `…/#jugend`, `…/#kontakt`.
