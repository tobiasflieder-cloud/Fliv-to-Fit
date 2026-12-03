# FlivFit – Merkliste

Geplante Änderungen, die noch nicht umgesetzt sind. Erledigte Punkte werden hier gelöscht.

## Freies Training
- **Eingetragene Werte nachträglich ändern:** Im freien Training sollen bereits eingetragene Durchgänge (Wdh. bzw. Sekunden, die Bubbles wie „8 · 7 · 6“)
  durch Antippen wieder geändert oder gelöscht werden können (z. B. bei Vertippen). Die Änderung soll auch in den gespeicherten Leistungen
  (`flivfit.leistung.<Profil>`) und im späteren Verlauf-Eintrag ankommen.

## Statistiken
- **Mehr Statistiken, auch zu einzelnen Übungen.** Details noch im Chat zu klären. Ideen: pro Übung Verlauf der Wdh./Sekunden über die Zeit (Diagramm),
  Bestwert, wie oft und wann zuletzt trainiert; allgemein z. B. Monatsübersicht, Verteilung nach Kategorien, meistgemachte Übungen.
  Datenbasis: `flivfit.leistung.<Profil>` und `flivfit.verlauf.<Profil>`.

## Abenteuer-Modus: nächste Teile
Teil 1 (Kampf-Kern, v1.6.0), Teil 2 (Karte, Level & EP, Animationen, v1.7.0) und Teil 3 (Glühbeeren, Laden, Ausrüstung, Items, kräftigere Farben, v1.8.0)
sind umgesetzt, siehe Abschnitt „Abenteuer“ in `CLAUDE.md`.
Grundsätze bleiben: für jeden allein, eigene Ghibli-*inspirierte* Welt (eigene Figuren), sanft, kein Zwang, man kann nicht verlieren.
Für später festgehalten:
- **Freunde als Begleiter:** ein befreundetes Wesen läuft mit und gibt einen kleinen Bonus.
- **Gebiet 2 „Blumenwiese“** mit 4 Wesen und einem Boss (öffnet sich ab Level 5, wenn der Moosriese befreundet ist).
- **Sanfte Tagesaufgaben** mit Bonus-Glühbeeren.
- **Abzeichen** für schöne Momente.
- **Bedingungen für Bosse**, z. B. „nur ohne Gerät“, „in 10 Minuten“.
- **Eigene Grafiken** statt der SVG-Platzhalter (`wesenSvg()`, `karteSvg()`, `figurBild()`/`teilSvg()`, `ladenBild()` ersetzen).
- Offen: Laune eines abgebrochenen Kampfs speichern?
