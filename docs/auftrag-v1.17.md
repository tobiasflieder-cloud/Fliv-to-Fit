# Auftrag: FlivFit Version 1.17 – „Nicht dabei“, ähnliche Übungen und Übungen in der Zufalls-Vorschau ändern

Bitte vorher `CLAUDE.md` lesen. Baut auf v1.16 auf. Alle Texte auf Deutsch. Beide Designs (🌸 Cozy und Frost Mono) – Farben nur über CSS-Variablen.

## 1. „🚫 Nicht dabei“ im Zufallstraining
- Reiter Zufall, direkt unter „📌 Fest dabei“: Bereich **„🚫 Nicht dabei“** mit Chips (✕) und „+ Übung“ → `renderAuswahl` mit neuem Zweck z. B. `'nicht'`
  (Mehrfachauswahl, Suche/Filter, Pool des Profils). Gespeichert in `AUSWAHL.nicht` (IDs), **nicht** dauerhaft: wird wie `AUSWAHL.fest` beim Start und
  Profilwechsel geleert; „Neu mischen“ behält sie.
- Eine Übung steht nur in einer Liste: Auswahl bei „Nicht dabei“ entfernt sie aus „Fest dabei“ und umgekehrt.
- `erstellePlan()` lässt diese Übungen überall weg (Hauptteil, Auf-/Abwärmen, Runden, Gerätegruppen, Ersetzen in der Vorschau).
- Bleibt dadurch nichts übrig: Toast „Keine Übungen für diese Auswahl“ wie bisher.

## 2. Ähnliche Übungen (dauerhaft)
- Neues Feld an Übungen: `aehnlich: string[]` (IDs). In `norm()` fehlend → `[]`. Export schreibt es mit.
- **Übungs-Editor:** neues Feld **„Ähnlich zu …“** mit Chips (✕) und „+ Übung“ (Auswahl aus dem gesamten Pool). Die Verknüpfung ist **symmetrisch**:
  Beim Speichern wird die Gegenrichtung bei den anderen Übungen automatisch ergänzt bzw. beim Entfernen gelöscht (die betroffenen Übungen werden dafür lokal gespeichert,
  `geaendert` wie üblich). Eine Übung mit gelöschter Partnerübung: Verweis stillschweigend ignorieren/entfernen.
- **Ähnlich-Gruppe** = alle Übungen, die über `aehnlich` (auch über mehrere Ecken) verbunden sind (`aehnlichGruppe(id)`).
- **Zufallstraining:** pro Training höchstens **eine** Übung je Ähnlich-Gruppe (auch über Runden/Gerätegruppen/Auf-/Abwärmen hinweg). Welche, entscheidet der Zufall
  bzw. die bestehende Verteilung; die anderen der Gruppe werden für dieses Training ausgeschlossen.
  **Ausnahme:** Übungen auf „📌 Fest dabei“ kommen immer, auch wenn zwei davon ähnlich sind; eine feste Übung sperrt aber die übrigen (nicht festen) ihrer Gruppe.
- Pläne und Frei-Training sind davon nicht betroffen.

## 3. Übungen in der Zufalls-Vorschau ändern
Gilt für die Plan-Vorschau eines Zufallstrainings (auch „Nochmal machen“ einer Zufalls-Wiederholung). Tippen auf eine Übung öffnet ein Menü (Bottom-Sheet/Dialog):
- **🔀 Zufällig ersetzen:** andere Übung, die zur gleichen Kategorie passt (mind. eine gemeinsame Kategorie) und zu den gewählten Geräten, nicht auf „Nicht dabei“,
  nicht aus einer Ähnlich-Gruppe, die schon im Training ist, möglichst noch nicht im Training. Gibt es keine: Toast „Keine passende Übung gefunden“.
  Mehrfaches Tippen liefert jeweils eine neue.
- **🔍 Selbst auswählen:** Übungsauswahl (Einfachauswahl) aus dem Pool des Profils, ersetzt die Übung (Warnhinweis, wenn sie zu einer bereits enthaltenen Ähnlich-Gruppe gehört, aber erlauben).
- **✏️ Wert ändern:** Zeit bzw. Wdh. **nur für dieses Training** (gleicher Dialog wie die Plan-Werte `wertWaehlen()`).
- **↑ / ↓ Verschieben** innerhalb des Blocks.
- **🗑️ Entfernen** (mindestens eine Übung muss bleiben).
- Aufwärmen/Abwärmen-Übungen genauso änderbar (Ersetzen dann aus Aufwärmen bzw. Abwärmen).
- **Mit Runden:** Änderungen gelten für den Zirkel, also in **allen Runden** (gleiche Position); mit „Geräte nacheinander“ innerhalb der jeweiligen Gerätegruppe.
- Dauer-Anzeige der Vorschau aktualisiert sich sofort. Geänderte Übungen dezent markieren (z. B. kleines ✎).
- „Neu mischen“ verwirft die Änderungen (Fest/Nicht dabei bleiben), 💾 „Als Plan speichern“ übernimmt den geänderten Stand, „Los geht’s“ startet ihn.
  Der `ablauf` im Verlauf speichert den tatsächlich trainierten (geänderten) Stand.

## 4. Abschluss
- Version **1.17.0** (`APP_VERSION` in `index.html`, `VERSION` in `sw.js`).
- `CLAUDE.md` aktualisieren („Nicht dabei“, `aehnlich` + Gruppen-Logik, Vorschau-Bearbeitung).
- In Handy-Größe testen, beide Designs: „Nicht dabei“ (auch Wechsel mit „Fest dabei“), Ähnlich-Verknüpfung im Editor (symmetrisch, Entfernen), Zufall mit Squats/Pistol Squat
  als ähnlich (nur eine kommt, auch bei Runden), Ausnahme bei beiden fest; Vorschau: Ersetzen zufällig/selbst, Wert ändern, Verschieben, Entfernen, mit Runden und
  „Geräte nacheinander“, Neu mischen, Als Plan speichern, Start → Verlauf zeigt den geänderten Ablauf.
- Danach wie üblich in `main` mergen und kurz zusammenfassen, was geändert wurde.
