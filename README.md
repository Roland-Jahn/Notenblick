# Noten

Eine kleine Web-App fürs iPhone, mit der Eltern die Schulnoten ihres Kindes in der Sekundarstufe 1 festhalten und Durchschnitte berechnen können.

Die App besteht aus einer einzigen Datei (`index.html`). Sie läuft im Browser und lässt sich über Safari auf den Home-Bildschirm legen.

## Datenschutz

- Alle Noten werden **nur auf dem eigenen Gerät** gespeichert (localStorage, dazu IndexedDB als Zweitspeicher).
- Die App sendet keine Daten an Server und lädt keine Inhalte von fremden Seiten nach.
- Dieses Repository enthält nur den Programmcode, keine Noten und keine Namen.

## Installation auf dem iPhone

1. `https://roland-jahn.github.io/noten/` in **Safari** öffnen
2. Teilen-Symbol antippen, dann **Zum Home-Bildschirm**
3. Die App ab jetzt nur über das Symbol auf dem Home-Bildschirm öffnen. Der normale Safari-Tab hat einen eigenen, getrennten Speicher.

## Funktionen

- Klassen 5 bis 13 mit Zusatz (z. B. 7b), frühere Klassen zum Nachtragen
- Halbjahr 1, Halbjahr 2 oder ganzes Schuljahr als Ansicht
- Notenarten: Klassenarbeit, Test / Lernkontrolle, Mündlich / Mitarbeit, Referat / Projekt / HÜ
- Noten von 1+ bis 6, Wert der Tendenz einstellbar (0,25 / 0,3 / 0,33 / 0,5)
- Gewichtung der Notenarten pro Fach
- Zielnoten-Rechner: Welche Note ist in der nächsten Leistung nötig?
- Backup als Datei oder als Text, Wiederherstellen aus beidem

## So wird gerechnet

1. **Pro Fach** wird für jede Notenart ein Mittelwert gebildet.
2. Diese Mittelwerte werden mit der Gewichtung des Fachs verrechnet. Notenarten ohne Note fallen heraus, die übrigen Gewichte werden anteilig hochgerechnet.
3. Der **Gesamtdurchschnitt** ist der Mittelwert aller Fächer, in denen es mindestens eine Note gibt.

Das Ergebnis ist eine rechnerische Orientierung. Die Zeugnisnote legen die Lehrkräfte fest.

## Backup

Die Daten liegen nur auf dem iPhone. Geht das Gerät verloren oder wird der Browser-Speicher gelöscht, sind sie weg. Deshalb regelmäßig in den Einstellungen ein Backup sichern, z. B. in der Dateien-App. Die App erinnert nach 14 Tagen ohne Backup daran.

## Updates

Eine neue Version wird eingespielt, indem die `index.html` im Repository ersetzt wird. Die gespeicherten Noten bleiben dabei erhalten. Die aktuelle Version steht in der App unter Einstellungen → Info.

Das Repository bitte **nicht umbenennen**: Die Adresse ändert sich sonst, und das Symbol auf dem Home-Bildschirm findet die App nicht mehr.

## Versionen

| Version | Datum | Änderungen |
|---|---|---|
| 1.3 | 26.11.2026 | Klassenauswahl statt Schuljahr, Auswahllisten für Klasse, Ersteinrichtung |
| 1.2 | 26.11.2026 | Schuljahre, frühere Jahre nachtragen, Ansicht ganzes Jahr, gewählte Note deutlich markiert |
| 1.1 | 26.11.2026 | Zielnoten-Rechner |
| 1.0 | 26.11.2026 | Erste Version |
