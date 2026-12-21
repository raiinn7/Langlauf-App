# Langlauf App

Web-App mit den Langlaufgebieten der Schweiz und Vorarlbergs auf einer Karte.
Gemacht fürs Smartphone (läuft auch auf dem Laptop). Auf dem Handy über «Zum Home-Bildschirm» wie eine App nutzbar, mit eigenem App-Symbol.

## Funktionen

- Karte: OpenStreetMap
- Hell- und Dunkelmodus: passt sich automatisch der Einstellung des Handys an
- 219 Langlaufgebiete in der Schweiz, 24 in Vorarlberg und 1 in Liechtenstein, Farben nach geschätzter Schneelage; rote Punkte ein- und ausblendbar
- Detail pro Loipe: Schneehöhe, Neuschnee, Temperatur, Länge, Höhendifferenz, Anreise, Links zu Loipenbericht (bergfex, direkt die Seite des Gebiets; wo bergfex kein eigenes Gebiet führt, die Übersicht der Region), Schneebericht (MySwitzerland) und Website der Region
- Handy: Liste öffnet sich über den Listen-Knopf unten links auf 2/3 der Höhe (sonst minimiert); nach unten wischen klappt sie zu, nach oben wischen öffnet sie ganz
- Standort-Knopf unten rechts: schliesst die Liste und zeigt den eigenen Standort mit Umgebung
- Punkte lassen sich auch knapp daneben antippen (Trefferfläche rund 30 % grösser); ausgewählte Loipe auf der Karte mit Namen markiert
- Aktualisiert sich selbst alle 10 Minuten (Schnee, Wetter, ÖV-Verbindungen, Standort), solange die App offen ist
- Eigener Standort und Liste der 30 nächsten Loipen, sortiert nach Fahrzeit; Knopf zum Umschalten Auto / ÖV

## Wichtig

Die Farben sind eine Schätzung aus Wettermodell-Daten (Open-Meteo).
Ob eine Loipe gespurt und offen ist, steht nur im offiziellen Loipenbericht.

## Datenquellen

- Loipenliste Schweiz: Wikipedia-Liste der Langlaufloipen der Schweiz, Gebietsliste von Loipen Schweiz / Romandie Ski de Fond, Langlauf-Schneeberichte von MySwitzerland
- Liechtenstein: tourismus.li
- Vorarlberg: Websites der Tourismusregionen (bregenzerwald.at, montafon.at, kleinwalsertal.com, lechzuers.com, vorarlberg-alpenregion.at)
- Wetter und Schnee: Open-Meteo
- Fahrzeit Auto: OSRM; ÖV: transport.opendata.ch
- Karte: OpenStreetMap

## Version

V15 (Dezember 2026). Die App ist `index.html`; dazu `manifest.webmanifest` und die App-Symbole `icon-*.png` für den Home-Bildschirm.
