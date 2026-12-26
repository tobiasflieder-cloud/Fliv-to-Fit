# Auftrag: FlivFit Version 1.13 – Wählbares Design „Frost Mono“

Bitte vorher `CLAUDE.md` lesen. Baut auf v1.12 auf. Alle Texte auf Deutsch.

## Ziel
Zusätzlich zum bisherigen Design („🌸 Cozy“, bleibt Standard) ein zweites, modernes Design **„Frost Mono“**, wählbar in den Einstellungen.
Hell, reduziert, starker Schwarz-Weiß-Kontrast mit **einem** kräftigen Blau als Akzent, große Typo, feine Technik-Details. Es soll „fancy“ wirken, nicht nüchtern.

## 1. Umschaltung
- Einstellungen: neuer Bereich **„Design“** ganz oben mit zwei Karten inkl. Mini-Vorschau: **🌸 Cozy** · **Frost Mono**. Sofortiger Wechsel ohne Neuladen.
- **Pro Profil** gespeichert (`S.design = 'cozy' | 'frost'`, Standard `'cozy'`), Profilwechsel wechselt das Design mit.
- Umsetzung über ein Attribut am Wurzelelement (z. B. `<html data-design="frost">`) und eigene Werte für die CSS-Variablen plus gezielte Overrides.
  `theme-color`-Meta passend setzen.
- **Wichtig:** Im Code stehen viele fest eingetragene Farbwerte (Hex in CSS und in JS-Templates/SVGs). Alles, was zur normalen App-Oberfläche gehört, bitte auf
  CSS-Variablen umstellen, damit Frost Mono überall greift. Kategorie- und Gerätefarben, Abzeichen-, Avatar-, Wesen- und Karten-Grafiken bleiben unverändert.
- **Abenteuer** (Reiter-Inhalt, Kampf, Laden, Freundebuch, Garderobe im Abenteuer) bleibt in dieser Version im bisherigen Cozy-Stil mit seinen kräftigeren Farben,
  auch wenn Frost Mono aktiv ist. (Eine Frost-Variante fürs Abenteuer kommt später → Merkliste.)

## 2. Frost Mono – Gestaltung
**Farben**
- Hintergrund `#F1F2EE`, Karten `#FFFFFF`, Linien `#CFD0CA` (fein) bzw. `#0D0D0D` (betont)
- Text `#0D0D0D`, gedämpft `#5E615A`, sehr gedämpft `#8A8C85`
- Akzent **Blau `#2E5BFF`** (Text auf Blau: weiß); Schwarz `#0D0D0D` für gewählte Zustände und Haupt-Buttons
- Kleiner Zweitakzent nur für Hinweise wie „neu“: Orange `#FF6B3D`

**Formen & Typo**
- Ecken klein: **4 px** (Karten, Kacheln, Buttons), Chips eckig; nur Avatar rund, Abzeichen-Knopf als Sechseck.
- Keine weichen Schatten; Flächen und 1-px-Linien.
- Schrift weiter Nunito für Text, aber **Überschriften sehr groß und eng** (z. B. Begrüßung ca. 40 px, `letter-spacing: -0.04em`, Zeilenhöhe 0.95).
- **Technik-Labels in Monospace** (System-Monospace, keine neue Schriftdatei): Großbuchstaben, `letter-spacing` ~0.1em, 11 px – z. B. „FLIVFIT / FLIV“, „KW 52 — SA 26.12.“, „DIESE WOCHE“.
- Große Zahlen (Statistik, Countdown) mit engem Laufweiten-Wert.

**Startseite**
- Kopf: links Monospace-Label mit blauem Punkt „● FLIVFIT / <PROFIL>“ (Profilwechsel per Tippen darauf oder als schlichter Umschalter), rechts Abzeichen-Knopf
  als schwarzes Sechseck mit Anzahl, Avatar im Kreis, Einstellungen.
- Begrüßung zweizeilig groß „Hallo / Fliv**.**“ (Punkt in Blau), darunter Monospace „KW 52 — SA 26.12.“.
- **Wochenblock in Blau** (volle Breite): Label „DIESE WOCHE“, große Zahl Minuten + „min · 3 Trainings“, darunter Mini-Balken Mo–So (weiß transparent, heute weiß deckend),
  dekorativ zwei feine weiße Kreislinien angeschnitten oben rechts.
- Reiter Zufall/Pläne/Frei/Abenteuer als Textleiste mit schwarzer Oberlinie; aktiver Reiter fett, Rest gedämpft.
- Zeit-Chips eckig in Monospace („15'“), gewählt = schwarz mit weißer Schrift.
- Kategorie-Kacheln mit kleiner Nummer in Monospace („01“, „02“ …); gewählt = schwarze Kachel, weiße Schrift, Nummer blau.
- Start-Button schwarz, rechts runder blauer Kreis mit Pfeil.

**Training (Timer)**
- Heller Hintergrund, riesiger Countdown in Schwarz, dünner blauer Fortschrittsring.
- **Pause** als blauer Vollflächen-Hintergrund mit weißer Schrift (aus der Entfernung erkennbar); Wechsel/Bereit dezent (Schwarz bzw. Grau).
- Steuer-Buttons eckig/flach im Stil.

**Weitere Screens** (Übungen, Editor, Pläne, Frei, Verlauf inkl. Statistik-Graphen, Abzeichen-Wand, Garderobe außerhalb des Abenteuers, Einstellungen, Dialoge, Toast):
gleiche Sprache – weiße Karten mit feiner Linie, Monospace-Labels für Abschnittsüberschriften, Schwarz für Auswahl, Blau als Akzent (Graphen: Balken/Linie in Blau,
zweite Linie schwarz gestrichelt). Bottom-Navigation: weiß mit oberer Linie, aktiver Punkt blau.

## 3. Abschluss
- Version **1.13.0** (`APP_VERSION` in `index.html`, `VERSION` in `sw.js`).
- `CLAUDE.md`: Abschnitt „Design“ ergänzen (zwei Designs, `S.design`, `data-design`, Regeln: Oberflächenfarben nur über Variablen; Abenteuer vorerst ausgenommen).
- `docs/merkliste.md`: neuer Punkt **„Abenteuer im Frost-Mono-Design“** (Abenteuer-Screens an das gewählte Design anpassen; nicht dringend).
- In Handy-Größe testen: beide Designs auf allen Screens (Startseite, Training inkl. Pause, Übungen, Editor, Verlauf/Statistik, Abzeichen-Wand, Garderobe,
  Einstellungen, Dialoge), Profilwechsel mit unterschiedlichen Designs, Abenteuer bleibt Cozy. Keine Stelle mit unlesbarem Kontrast.
- Danach wie üblich in `main` mergen und kurz zusammenfassen, was geändert wurde.
