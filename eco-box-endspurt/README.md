# Eco-Box Endspurt

Ein interaktiver Bauzeitenplan zur Selbstkontrolle der letzten Arbeitstage im Forschungsprojekt **Eco-Box** an der HFT Stuttgart: *Mehrgeschossiges Bauen mit Raummodulen, Teilvorhaben 2.*

Das Werkzeug überträgt die Logik der Bauablaufplanung auf die eigene Wissensarbeit. Es vergleicht laufend das Soll aus dem Tagesplan mit dem tatsächlichen Fortschritt.

## Funktionen

- Arbeitspakete und Aufgaben als Balken auf einem Raster aus Viertel-Tagen
- Fortschritt je Aufgabe in Prozent oder als Haken
- Soll/Ist-Bilanz zum jetzigen Zeitpunkt: Vorsprung oder Rückstand in Tagen, Status je Aufgabe
- Kapazitätsprüfung mit Überhang, wenn der Plan mehr Tage braucht als verfügbar sind
- Liste der vorab erledigten Punkte und Protokoll jeder Änderung mit Zeitstempel
- Export als Soll/Ist-Bericht (Markdown) und als `plan.json`

## Nutzung

Die Seite hat keinen Build-Schritt und keine Abhängigkeiten. `index.html` öffnen oder über GitHub Pages ausliefern. Logo (`hft-logo.png`) und Fassadenbild (`fassade-band.jpg`) liegen im selben Ordner.

- Der Startplan steht in `plan.json`.
- Änderungen werden im Browser gespeichert (localStorage).
- Mit „Plan als JSON sichern“ lässt sich der Stand exportieren und als neue `plan.json` ins Repository legen.

## Datenmodell

`plan.json` enthält:

- `days`: Plantage mit Datum, Kapazität in Tagen und Notiz
- `packages`: Arbeitspakete mit Budget in Tagen
- `tasks`: Aufgaben mit Beginn (`start`) und Dauer (`dur`), beide in Viertel-Tagen, sowie Fortschritt (`pct`)
- `log`: das Änderungsprotokoll

---

Marco Iannelli · HFT Stuttgart · 2026
