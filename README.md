# Wärmeleitung – Mathematik interaktiv

Male Heiz- und Kühlpunkte und Isolierwände auf eine Kupferplatte und löse Aufgaben mit dem expliziten Finite-Differenzen-Verfahren – bis der Stabilitätsregler die Rechnung explodieren lässt.

*Heat conduction* – Paint heaters, coolers and insulating walls on a copper plate and solve tasks with the explicit finite-difference scheme – until the stability slider makes the computation explode.

Lernspiel der Abteilung **Angewandte Mathematik** für die Spiele-Seite des Mathematischen Instituts
(Universität Freiburg), eingebettet unter `https://gloredhel.mathematik.privat/spiele/#waermeleitung`.

## Screenshot
![Vorschau](screenshot.png)

## Funktionen
- 5 Aufgaben plus Labor-Modus
- Temperaturkurven der Messstellen
- Regler für r = α·Δt/h² mit Stabilitätsgrenze
- Deutsch und Englisch (`?lang=de|en`, sonst Browsersprache), Dark Mode, reduzierte Bewegung
- Abschnitt „Die Mathematik dahinter“ direkt im Spiel

## Mathematische Konzepte
- Wärmeleitungsgleichung u_t = α·Δu
- Explizites Finite-Differenzen-Verfahren (5-Punkte-Stern)
- Stabilität/CFL-Bedingung Δt ≤ h²/(4α)

## Projektstruktur

- `index.html`: komplette Anwendung (HTML, CSS, JavaScript in einer Datei, keine externen Ressourcen).
- `show.py`: Python-GTK3/WebKit2-Wrapper für die Vollbildanzeige (X, ESC oder Q schließt).
- `start-waermeleitung`: Startskript für den Galadriel-Kiosk.
- `screenshot.png`: Vorschaukachel für die Spiele-Übersicht (960×600, `index.html?demo=1`).

## Starten der Anwendung

### Standalone (lokaler Browser)
`index.html` in einem modernen Webbrowser öffnen. `?demo=1` zeigt einen festen Demo-Zustand.

### Standalone (Vollbild-Fenster)
```bash
python3 show.py
```
Benötigt `python3-gi` und `gir1.2-webkit2-4.1` (Ubuntu 24.04).

### Spiele-Seite
Das Bau-Skript `tools/spiele-bauen.sh` im Repo `math-it/mathematik-startseite` übernimmt
`index.html` und `screenshot.png` in das Spiele-Paket.

## Repository und Spiegel

- Hauptrepo: `git@elrond.mathematik.privat:math-it/waermeleitung.git` (gitlab.mathematik.privat) – hier entwickeln.
- Spiegel (automatisch, nur lesen): https://gitlab.uni-freiburg.de/math-it/waermeleitung und
  https://github.com/Huskynarr/waermeleitung

## Lizenz
MIT, siehe [LICENSE](LICENSE).
