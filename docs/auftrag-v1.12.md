# Auftrag: FlivFit Version 1.12 – Statistiken (pro Übung + Überblick) und Runden im Zufallstraining

Bitte vorher `CLAUDE.md` und `docs/merkliste.md` lesen. Baut auf v1.11.1 auf. Alle Texte auf Deutsch, Stil wie die normale App (Pastell).
Graphen bitte **ohne externe Bibliothek** als eigenes SVG (App ist offline-fähig, keine Abhängigkeiten), touch-freundlich, Handy-Hochformat.

## 1. Datenbasis verbessern
- **Session-Kennung:** Jeder neue Eintrag in `flivfit.leistung.<Profil>` bekommt eine Session-Kennung (z. B. Feld `t` = Startzeit bzw. id des Trainings),
  gleich für alle Einträge eines Trainings (Timer, Plan, Frei, Abenteuer). Alte Einträge ohne Kennung werden in der Auswertung **pro Kalendertag** zu einer Session zusammengefasst.
- **Zeit-Übungen im Timer-Training:** Läuft eine Zeit-Übung (Phase `uebung` ohne Wdh.) im Timer-Training/Plan/Abenteuer durch, automatisch die gehaltenen Sekunden
  als Leistung speichern (`modus:'zeit'`). Übersprungen = tatsächlich absolvierte Sekunden, wenn ≥ 3 s, sonst nichts. Pausieren zählt nicht mit.
- **Einseitige Übungen:** links und rechts sind **zwei Sätze** (Feld `s` = Seite wie bisher), in der Anzeige mit „L“/„R“ markiert.
- Änderungen an Frei-Einträgen (v1.11) wirken wie bisher auch hier.

## 2. Verlauf mit drei Reitern
Der Verlauf-Screen bekommt oben einen Umschalter: **Trainings** (bisheriger Inhalt) · **📈 Übungen** · **📊 Überblick**. Pro Profil wie alles andere.

### 2a. 📈 Übungen – Statistik pro Übung
- **Auswahl:** Liste aller Übungen des Profils, die schon Einträge haben, sortiert nach Häufigkeit (Sessions), mit Suche. Zusätzlich im Übungs-Editor ein Knopf
  **„📈 Statistik“**, der direkt die Statistik dieser Übung öffnet (nur sichtbar, wenn es Einträge gibt).
- **Ansicht einer Übung** (eigener Screen, z. B. `uebungstat`):
  - Kopf mit Vorschaubild, Name, Kategorie-Emojis.
  - **Kennzahlen** (Kacheln): Wdh. bzw. Sekunden **insgesamt** · Anzahl **Sessions** · Anzahl **Sätze** · **zuletzt** gemacht (Datum).
  - **Rekorde:** 🏆 **Bester Satz** (höchster Einzelwert, mit Datum) und 🏆 **Beste Session** (höchste Summe einer Session, mit Datum).
    Bei Zeit-Übungen: längste Haltezeit bzw. meiste Sekunden pro Session.
  - **Zeitraum-Umschalter:** 4 Wochen · 3 Monate · 1 Jahr · Alles (gilt für beide Graphen und die Kennzahlen „im Zeitraum“; Gesamtwerte zusätzlich klein „insgesamt“).
  - **Graph 1 „Pro Woche“:** Balken = Summe Wdh./Sekunden je Kalenderwoche (Mo–So), leere Wochen als 0 sichtbar; aktuelle Woche hervorgehoben.
    Tippen auf einen Balken zeigt Woche + Wert.
  - **Graph 2 „Pro Session“:** Linie = Summe je Session, zweite Linie (gestrichelt/andere Farbe) = bester Satz je Session; Punkte, an denen ein neuer Rekord
    aufgestellt wurde, als ⭐ markiert. Tippen auf einen Punkt zeigt Datum, Summe, Sätze.
  - **Letzte Sessions:** Liste (neueste zuerst), z. B. „Mo 7.12. · 12 · 10 · 9 = 31“ bzw. bei einseitig „L 8 · R 7 · L 7 · R 6 = 28“.
  - Gibt es Einträge in beiden Modi (Zeit und Wdh., z. B. nach Umstellung), getrennt anzeigen (Umschalter „Wdh. / Sekunden“), nie vermischt addieren.

### 2b. 📊 Überblick – allgemeine Statistiken
- **Zeitraum:** 3 Monate · 1 Jahr · Alles.
- **Pro Monat:** Balken mit Trainingsminuten, darunter/als zweite Reihe Anzahl Trainings.
- **Kategorien:** Verteilung als horizontale Balken mit Prozent (Basis: Kategorien der Trainings bzw. der Übungen aus `uebungIds`/`kategorien` im Verlauf,
  für alte Einträge was vorhanden ist).
- **Top 10 Übungen:** nach Anzahl Sessions, mit Wdh./Sekunden insgesamt; Tippen öffnet die Übungs-Statistik.
- **Trainingsarten:** Anteil Zufall / Plan / Frei / Abenteuer (Anzahl und Minuten).

## 3. Runden im Zufallstraining
- Auf der Startseite (Reiter Zufall) unter „Wie lange?“ eine Auswahl **„Runden: Aus · 2 · 3 · 4 · 5“**, pro Profil gemerkt (`S.letzteRunden`, Standard Aus).
- **Aus:** wie bisher (v1.11-Verteilung).
- **Mit Runden R:** Die App bestimmt, wie viele Übungen N in die Hauptzeit passen, wenn jede Übung R-mal läuft
  (Zeit je Übung inkl. Pause wie bisher geschätzt, Rundenpausen einrechnen). Diese N Übungen werden wie bisher ausgewogen über gewählte Kategorien/Geräte ausgesucht
  und laufen dann **R-mal als Zirkel in derselben Reihenfolge**. Beispiel: 10 Min, 3 Runden → ca. 5 Übungen × 3.
- **Rundenpause** zwischen den Runden: neue Einstellung „Rundenpause“ (Standard: normale Pause × 1,5, gerundet; einstellbar 10–120 s) in den Einstellungen unter Timer.
- **Aufwärmen/Abwärmen** je einmal vor bzw. nach allen Runden (nicht wiederholt).
- **Mit „Geräte nacheinander“:** Jede Gerätegruppe macht ihre R Runden komplett, bevor zum nächsten Gerät gewechselt wird (Gruppen nacheinander, jeweils als Zirkel).
- **Plan-Vorschau:** zeigt „🔁 3 Runden“ mit den N Übungen (bei Geräten je Gruppe), Gesamtdauer wie gewohnt.
- **Im Training:** oben „Runde 2 von 3“ (wie bei Plänen); in der Rundenpause Hinweis „Gleich Runde 3“.
- **„Als Plan speichern“** (💾) übernimmt Runden und Pause in den gespeicherten Plan (Rundenpause als normale Pause, da Pläne keine eigene Rundenpause haben –
  oder, falls einfach, Pläne optional um `rundenpause` erweitern).

## 4. Abschluss
- Version **1.12.0** (`APP_VERSION` in `index.html`, `VERSION` in `sw.js`).
- `CLAUDE.md` aktualisieren (Session-Kennung, automatische Sekunden, Statistik-Screens und Berechnung, Runden im Zufall inkl. Rundenpause).
- `docs/merkliste.md`: Punkt „Statistiken“ entfernen.
- In Handy-Größe testen: Statistik einer Wdh.-Übung und einer Zeit-Übung mit alten (ohne Kennung) und neuen Einträgen, einseitige Übung mit L/R,
  Zeitraum-Umschalter, Tippen auf Balken/Punkte, Rekorde, Überblick-Reiter, Zufall mit 3 Runden (Anzahl Übungen passt zur Zeit, gleiche Reihenfolge,
  Rundenpause, Anzeige „Runde x von y“), Runden + „Geräte nacheinander“, Als Plan speichern.
- Danach wie üblich in `main` mergen und kurz zusammenfassen, was geändert wurde.
