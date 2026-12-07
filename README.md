# Musikkapelle Simmerberg e.V. – Website

Website der Musikkapelle Simmerberg (MUKASI), gehostet über GitHub Pages (Branch `main`).

## Aufbau

```
index.html                  Komplette Website als ein Bundle (alle Seiten über #termine, #jugend, #impressum …)
admint.html                 Admin-Tool zum Bearbeiten der Termine (passwortgeschützt)
404.html                    Fehlerseite für nicht vorhandene/alte Links
mukasi/img/                 Bilder, die index.html zur Laufzeit lädt
mukasi/data/content-global.js   Inhalte (Chronik, Vorstand, Ehrenmitglieder, Feste, Termine) – Quelldatei
```

## Wichtig beim Ändern

- `index.html` ist ein exportiertes Bundle: Inhalte (inkl. `content-global.js` und Termine) sind **eingebettet**.
  Eine Änderung an `mukasi/data/content-global.js` allein ändert die Live-Seite nicht – danach muss
  `index.html` neu exportiert und hochgeladen werden.
- Bilder liegen in `mukasi/img/` und werden über ihren Dateinamen referenziert – nicht umbenennen.
- Seiten werden über Anker verlinkt, z. B. `…/#termine`, `…/#jugend`, `…/#kontakt`.
