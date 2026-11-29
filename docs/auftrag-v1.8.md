# Auftrag: FlivFit Version 1.8 – Abenteuer Teil 3: Glühbeeren, Laden, Ausrüstung, Items, kräftigere Farben

Bitte vorher `CLAUDE.md` (Abschnitt „Abenteuer“) und `docs/merkliste.md` lesen. Baut auf v1.7 auf.
Alle Texte auf Deutsch, Stil cozy. Sanft: nichts geht verloren, keine Strafen.

## 1. Währung „Glühbeeren“ 🫐 (pro Profil, nur im Abenteuer)
- **Verdienen:**
  - 2 🫐 pro Abenteuer-Minute (wie die EP laufend in `sitzungBuchen`)
  - pro aufgeheitertem Wesen `ziel / 10` 🫐 (gerundet), beim **ersten** Mal doppelt
  - +5 🫐 pro erreichtem Rastplatz
- **Anzeige:** im Status oben im Abenteuer-Reiter (neben Level/EP/Energie), auf dem Sieg-Screen und am Sitzungsende („+34 🫐“, gleiche Zähl-Animation wie EP),
  im Verlauf-Eintrag mit aufführen.
- **Übernahme aus v1.7:** einmalig aus vorhandenen Abenteuer-Einträgen im Verlauf und dem Freundebuch nach obiger Regel berechnen (Flag wie bei der EP-Übernahme).

## 2. Laden 🏕️
- Eigener Screen „Laden“, erreichbar
  - über einen Button im Abenteuer-Reiter (neben „📖 Freundebuch“) und
  - am **Rastplatz**: Nach der Dehnpause erscheint statt des automatischen Weiterlaufens ein kleiner Hinweis „Laden ansehen?“ mit 10 s Countdown;
    ohne Tippen geht es automatisch weiter wandern (damit der Ablauf automatisch bleibt).
- Zwei Bereiche: **Ausrüstung** und **Items**. Jedes Angebot mit Grafik (SVG-Platzhalter), Name, Bonus-Text, Preis.
  Bereits gekaufte Ausrüstung als „Gekauft“ markieren; Geschenke ohne Preis, mit Hinweis „Geschenk von …“ (gesperrt, bis man es hat).
- Kaufen mit kurzer Bestätigung; zu wenig Glühbeeren → Button ausgegraut mit „Noch X 🫐“.

## 3. Ausrüstung für die Figur
- 4 Plätze an der Figur: **Kopf, Hals, Rücken, Hand**. Pro Platz ist ein Teil angelegt (oder keins).
- Neuer Screen/Bereich **„Ausrüstung“** (erreichbar über Tippen auf die Figur im Abenteuer-Reiter): Figur groß mit angelegten Teilen,
  darunter pro Platz die besessenen Teile zum Anlegen/Ablegen.
- Die Figur zeigt die angelegten Teile **auf der Karte, im Kampf (Statusleiste) und im Ausrüstungs-Screen**. Platzhalter als SVG, Teile als Ebenen über der Figur
  (Funktion z. B. `figurSvg(ausruestung)`, später leicht durch Bilder ersetzbar).

| id | Teil | Platz | Bonus | Bekommen |
|---|---|---|---|---|
| `pilzhut` | Pilzhut 🍄 | Kopf | +10 % Laune bei Beine-Angriffen | Geschenk vom Grummelpilz (beim ersten Aufheitern; bereits befreundet → bei Übernahme direkt geben) |
| `blaetterkrone` | Blätterkrone 🍃 | Kopf | +5 % Laune bei allen Angriffen | 150 🫐 |
| `igelmuetze` | Igel-Mütze | Kopf | +10 % Bauch | Geschenk vom Mürrischen Igel |
| `nebelschal` | Nebelschal | Hals | +10 % Schulter | Geschenk von der Nebelschnecke |
| `federschal` | Federschal | Hals | +10 % Rücken | 80 🫐 (Hinweis: „aus Brummelkrähen-Federn“) |
| `moosumhang` | Moosumhang | Rücken | +10 max. Energie | Geschenk vom Moosriesen |
| `wanderrucksack` | Wanderrucksack 🎒 | Rücken | +20 🫐 pro Rastplatz | 100 🫐 |
| `pusteblumenstab` | Pusteblumen-Stab | Hand | +10 % Po und Hüfte | 90 🫐 |
| `sonnenbrille` | Sonnenbrille 😎 | Hand | nur cool | 40 🫐 |

- Geschenke: beim ersten Aufheitern auf dem Sieg-Screen anzeigen („Der Grummelpilz schenkt dir seinen Pilzhut!“) und ins Inventar legen.
  Die Brummelkrähe schenkt nichts (ihr Teil gibt es im Laden).
- **Bonus-Rechnung:** Kategorie-Boni der angelegten Teile addieren und in `launeProSek` einrechnen (Faktor `1 + Summe`, zusätzlich zu Level und Schwäche).
  Bei mehreren Kategorien einer Übung zählt der höchste passende Bonus pro Teil. Energie-Bonus in `maxEnergie`, Rucksack-Bonus beim Rastplatz.
- Im Kampf: kleiner Hinweis am Laune-Plus, wenn Ausrüstung mitwirkt (z. B. „🍄 +10 %“).

## 4. Items
| id | Item | Wirkung | Preis |
|---|---|---|---|
| `smoothie` | Heil-Smoothie 🥤 | +50 Energie (max. bis Maximum) | 25 🫐 |
| `kicherkraut` | Kicherkraut 🌿 | nächster Angriff ×1,5 Laune | 20 🫐 |
| `glueckskeks` | Glückskeks 🥠 | doppelte EP für diesen Kampf (Wesen-EP und Minuten-EP bis zum Sieg) | 40 🫐 |

- Items werden gestapelt (Anzahl im Inventar).
- **Einsetzen:** in jeder **Pause** im Kampf neben „Anderen Angriff wählen“ ein Button „🎒 Item“ → Liste der vorhandenen Items, Tippen setzt ein.
  Aktive Wirkung sichtbar anzeigen (z. B. kleines 🌿-Symbol am nächsten Angriff, 🥠 am Laune-Balken). Smoothie auch im Abenteuer-Reiter einsetzbar.
- Keine Items während eines Angriffs (damit man nicht ans Handy muss).

## 5. Kräftigere Farben – nur im Abenteuer
- Alle Abenteuer-Bereiche (Reiter-Inhalt, Karte, Kampf-Screen im Abenteuer, Sieg-Screen im Abenteuer, Laden, Ausrüstung, Freundebuch) bekommen eine
  **etwas kräftigere Variante** der Pastellpalette: gleiche Farbtöne, höhere Sättigung und mehr Kontrast (z. B. über eigene CSS-Variablen in einer Klasse `.abenteuer`).
- Wesen, Karte und Figur ebenfalls etwas satter. Der Rest der App (Zufall, Pläne, Frei, Übungen, Verlauf, Einstellungen) bleibt **unverändert**.
- Lesbarkeit beachten (Text auf farbigen Flächen ausreichend Kontrast).

## 6. Speicher
`flivfit.abenteuer.<Profil>` erweitern um z. B. `{beeren, inventar:{<item-id>:anzahl}, ausruestung:{besitz:[ids], angelegt:{kopf, hals, ruecken, hand}}, uebernahmeV18}`
(Namen frei, in `CLAUDE.md` dokumentieren). Laufende Item-Wirkungen gehören zum laufenden Kampf und müssen nicht gespeichert werden.

## 7. Abschluss
- Version **1.8.0** (`APP_VERSION` in `index.html`, `VERSION` in `sw.js`).
- `CLAUDE.md` Abschnitt „Abenteuer“ aktualisieren (Glühbeeren, Laden, Ausrüstung mit Bonus-Rechnung, Items, Abenteuer-Farben, Speicher).
- `docs/merkliste.md`: Items, Equipment und Farben als umgesetzt herausnehmen. Neu bzw. weiter für später festhalten:
  Freunde als Begleiter (ein befreundetes Wesen läuft mit und gibt einen kleinen Bonus), Gebiet 2 „Blumenwiese“ mit 4 Wesen und Boss (ab Level 5),
  sanfte Tagesaufgaben mit Bonus-Glühbeeren, Abzeichen, Bedingungen für Bosse, eigene Grafiken.
- In Handy-Größe testen: Glühbeeren verdienen, Laden über Reiter und Rastplatz (Countdown läuft automatisch weiter), Kaufen, Geschenk beim ersten Aufheitern,
  Ausrüstung anlegen und auf Karte/Kampf sehen, Bonus im Kampf, alle drei Items in der Pause, Übernahme aus v1.7, kräftige Farben nur im Abenteuer.
- Danach wie üblich in `main` mergen und kurz zusammenfassen, was geändert wurde.
