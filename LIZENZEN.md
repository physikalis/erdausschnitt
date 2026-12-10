# Lizenzen und Quellen – Erdausschnitt

## Dieses Werkzeug

© 2026 Physikalis (physikalis.de). Lizenz: GNU General Public License, Version 3 oder später (GPL-3.0-or-later), https://www.gnu.org/licenses/gpl-3.0.html

Deutsch, Englisch und Spanisch (castellano peruano) stehen in `erdausschnitt.js`. Die übrigen 26 Sprachen liegen in `sprachen/<Sprachcode>.js` (ebenfalls GPL-3.0-or-later). Eine Durchsicht durch Muttersprachler steht noch aus.

## Mitgelieferte Fremdsoftware

| Bibliothek | Version | Autor | Lizenz | Ordner | Projekt |
|---|---|---|---|---|---|
| d3-array | 3.2.5 | Mike Bostock | ISC | vendor/d3-array/ | https://github.com/d3/d3-array |
| d3-geo | 3.1.2 | Mike Bostock u. a. (enthält Teile von Charles Karney) | ISC | vendor/d3-geo/ | https://github.com/d3/d3-geo |
| d3-geo-projection | 4.0.1 | Mike Bostock u. a. | ISC | vendor/d3-geo-projection/ | https://github.com/d3/d3-geo-projection |
| topojson-client | 3.1.0 | Mike Bostock | ISC | vendor/topojson-client/ | https://github.com/topojson/topojson-client |
| world-atlas (Geodaten als TopoJSON) | 2.0.2 | Mike Bostock | ISC | vendor/world-atlas/ | https://github.com/topojson/world-atlas |

Die ISC-Lizenz ist mit der GPL-3.0 vereinbar. Alle Bibliotheken liegen unverändert bei; Lizenztext, Quelle und Prüfsumme stehen jeweils in ihrem Ordner (LICENSE, HERKUNFT.md).

## Geodaten

Natural Earth, https://www.naturalearthdata.com/, Maßstab 1:110 Mio. und 1:50 Mio., gemeinfrei (Public Domain). Natural Earth zeigt De-facto-Grenzen. Ländernamen erzeugt der Browser aus Unicode CLDR (`Intl.DisplayNames`); Sonderfälle stehen in `laender.js`.
