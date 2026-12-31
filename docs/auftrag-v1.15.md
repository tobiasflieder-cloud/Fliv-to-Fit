# Auftrag: FlivFit Version 1.15 – Übersichtlichere Trainings im Verlauf (Liste + Detailansicht)

Bitte vorher `CLAUDE.md` lesen. Baut auf v1.14 auf. Alle Texte auf Deutsch. Beide Designs (🌸 Cozy und Frost Mono) – Farben nur über CSS-Variablen.

## Problem
Im Verlauf (Reiter „Trainings“) ist jeder Eintrag eine lange Textzeile mit allen Übungen und Sätzen. Außerdem zählt „31 Übungen“ offenbar Sätze/Phasen statt verschiedener Übungen.

## 1. Liste: kompakte Einträge
Jeder Verlauf-Eintrag als kompakte Karte/Zeile:
- Links Datum-Kachel (Tag groß, Monat klein; Frost: Monospace „DEZ“).
- Titel: **Art bzw. Name · Dauer**, z. B. „Zufall · 34 min“, „Oberkörper · 22 min“ (Planname), „Frei · 18 min“, „🌳 Abenteuer · 25 min“, „🔁 Wiederholung · …“.
- Zweite Zeile (Frost in Monospace/Großbuchstaben): **Wochentag + Uhrzeit · Anzahl verschiedener Übungen · Anzahl Sätze**, z. B. „MI 16:05 · 12 ÜBUNGEN · 31 SÄTZE“.
  - **Zählung korrigieren:** Übungen = verschiedene Übungs-IDs; Sätze = Anzahl der Leistungs-Einträge dieses Trainings (Session-Kennung `t`, bei alten Einträgen ohne `t`
    so gut wie möglich aus den Verlauf-Daten). Wo keine Satzdaten existieren, nur die Übungszahl zeigen.
  - Abenteuer: Angriffe statt Sätze, z. B. „8 ANGRIFFE · 2 WESEN“.
- Dünner **Kategorien-Farbbalken** (Anteile der Kategorien des Trainings, Kategorie-Farben bzw. im Frost-Design Abstufungen Blau/Schwarz/Grau).
- Rechts: **★-Anzahl** neuer Rekorde in diesem Training (nur wenn > 0) und Pfeil „›“. „abgebrochen“ als kleiner, dezenter Hinweis.
- Kein Fließtext mit allen Sätzen mehr in der Liste. Das ✕ zum Löschen wandert in die Detailansicht.
- Tippen öffnet die Detailansicht (ersetzt den Detail-Dialog aus v1.14).

## 2. Detailansicht (eigener Screen, z. B. `trainingdetail`)
- **Kopfzeile:** Zurück-Pfeil, Datum + Uhrzeit (Frost: Monospace), Mülleimer zum Löschen (mit Bestätigung wie bisher).
- **Titel** groß: Art bzw. Planname (Frost mit blauem Punkt), darunter die Kategorien.
- **Kennzahlen-Kacheln** (2 Spalten): **Dauer**, **Wdh. gesamt**, **Übungen / Sätze**, **Haltezeit** (Summe der Sekunden bei Zeit-Übungen; Kachel weglassen, wenn 0).
  Frost: erste Kachel blau, zweite schwarz, Rest weiß mit Linie. Abenteuer: zusätzlich EP, Glühbeeren, aufgeheiterte Wesen.
- **Übungen** in der Reihenfolge, in der sie gemacht wurden (aus den Leistungs-Einträgen der Session bzw. `ablauf`/`uebungIds`):
  - Name; rechts **Summe** (Wdh. oder Sekunden) und **Vergleich zum letzten Mal** dieser Übung (vorige Session vor diesem Training, gleicher Modus):
    „↑3“ grün, „↓4“ rot, „±0“ grau; ohne vorige Session nichts.
  - Darunter die **Sätze als kleine Kästchen** (Monospace), bei einseitigen Übungen mit „L“/„R“; Zeit-Sätze mit „s“.
  - **Neuer Rekord** (bester Satz bzw. beste Session gegenüber allen früheren Sessions, Logik wie in der Übungs-Statistik): Kästchen blau hervorgehoben mit ★;
    Session-Rekord als kleines ★ neben der Summe.
  - Übungen ohne Leistungsdaten (z. B. alte Einträge): nur Name, ggf. Hinweis „keine Werte gespeichert“.
  - Tippen auf eine Übung öffnet ihre Übungs-Statistik (`uebungstat`).
  - **Nur die ersten 3 Übungen** sichtbar, darunter „+ X weitere Übungen“ zum **Aufklappen** (und „weniger anzeigen“).
- **Keine** Pausen/Zeitleiste.
- Unten **„🔁 Nochmal machen“** (Logik aus v1.14; bei Abenteuer ausblenden).

## 3. Abschluss
- Version **1.15.0** (`APP_VERSION` in `index.html`, `VERSION` in `sw.js`).
- `CLAUDE.md` aktualisieren (Verlauf-Liste, Detailansicht, Zählung Übungen/Sätze, Vergleich/Rekorde).
- In Handy-Größe testen, beide Designs: Liste mit Zufall, Plan, Frei, Abenteuer, abgebrochenem und altem Eintrag (ohne `t`); Detailansicht mit Vergleich ↑/↓/±,
  Rekord-★, einseitiger Übung (L/R), Zeit-Übung, Aufklappen, Tippen auf Übung → Statistik, Löschen, Nochmal machen.
- Danach wie üblich in `main` mergen und kurz zusammenfassen, was geändert wurde.
