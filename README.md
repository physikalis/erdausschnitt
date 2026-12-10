# Erdausschnitt

Ein Werkzeug für den Unterricht: die Erde als Globus oder Ausschnitt gestalten und als Grafik speichern.

**Online ausprobieren:** [physikalis.de/werkzeuge/erdausschnitt](https://physikalis.de/werkzeuge/erdausschnitt/)

![Erdausschnitt: Globus mit Afrika und Europa, Äquator, Wende- und Polarkreisen und Gradnetz](vorschau.png)

## Was es kann

- Blickpunkt, Zoom und Drehung frei wählen, perspektivisch (Blick aus dem All) oder orthografisch
- Länder einfärben: per Klick, Suche oder ganzen Kontinent, auf Wunsch mit ihren Außengebieten (z. B. Frankreich mit Guadeloupe, Portugal mit den Azoren)
- Äquator, Wende- und Polarkreise, Nullmeridian, 180. Längengrad und Gradnetz, entlang der Linien beschriftet
- Werkzeug und Beschriftung in 29 Sprachen
- Export als SVG (modern, mit Ländercodes und echtem Text) oder als SVG für CorelDRAW (Pfade, einzeln gesetzte Buchstaben) und als PNG

Alles läuft im Browser. Es werden keine Daten übertragen.

## Selbst starten

Die Geodaten werden per `fetch` geladen, deshalb braucht `index.html` einen Webserver, zum Beispiel:

```
python -m http.server
```

und dann <http://localhost:8000/> im Browser öffnen.

Auf physikalis.de läuft das Werkzeug als Block im WordPress-Plugin „Physikalis – Werkzeuge“. Dieses Repository enthält nur das Werkzeug selbst.

## Dateien

| Datei | Inhalt |
|---|---|
| `erdausschnitt.js` | Oberfläche, Projektion, Beschriftung, Export; Texte für Deutsch, Englisch und Spanisch (Peru) |
| `laender.js` | Kontinente, Außengebiete und Sonderfälle der Ländernamen |
| `sprachen/` | die übrigen 26 Sprachen, werden erst geladen, wenn man sie wählt |
| `vendor/` | Fremdbibliotheken und Geodaten, unverändert, mit Lizenz und Herkunft |

Die übersetzten Oberflächen sind noch nicht von Muttersprachlern durchgesehen. Hinweise auf Fehler sind willkommen.

## Lizenz

© 2026 Physikalis ([physikalis.de](https://physikalis.de)), GNU General Public License, Version 3 oder später (GPL-3.0-or-later), siehe [LICENSE](LICENSE). Die erzeugten Grafiken gehören dir und sind frei verwendbar.

Mitgeliefert (alle mit der GPL vereinbar), Einzelheiten in [LIZENZEN.md](LIZENZEN.md):

- [d3-array](https://github.com/d3/d3-array) 3.2.5, [d3-geo](https://github.com/d3/d3-geo) 3.1.2, [d3-geo-projection](https://github.com/d3/d3-geo-projection) 4.0.1, [topojson-client](https://github.com/topojson/topojson-client) 3.1.0: ISC-Lizenz
- [world-atlas](https://github.com/topojson/world-atlas) 2.0.2 (ISC) mit Geodaten von [Natural Earth](https://www.naturalearthdata.com/) (gemeinfrei). Natural Earth zeigt De-facto-Grenzen.
- Ländernamen erzeugt der Browser aus Unicode CLDR (`Intl.DisplayNames`).
