# Auftrag: FlivFit Version 1.11 – Bessere Zufallsverteilung, Abzeichen, Avatar mit Garderobe, Frei-Einträge ändern

Bitte vorher `CLAUDE.md` lesen. Baut auf v1.10 auf. Alle Texte auf Deutsch, Stil wie bisher (Pastell; im Abenteuer die kräftigeren Farben).

**Zuerst:** Den Branch `merkliste-frei-aendern` nach `main` übernehmen (enthält nur Ergänzungen in `docs/merkliste.md`).

## 1. Zufallstraining: bessere Verteilung + Option „Geräte nacheinander“
### 1a. Gleichmäßige Verteilung (immer)
Aktuelles Problem: Manche Übungen kamen 3×, andere nur 1×, und Wiederholungen derselben Übung lagen ungünstig (zu nah beieinander).
- `erstellePlan()`/`fuelle()` so umbauen, dass in **Runden** geplant wird: Erst kommt jede passende Übung einmal dran (gemischt, Kategorien weiterhin
  ausgewogen verteilt), erst dann beginnt die nächste Runde. → Unterschied in der Häufigkeit zwischen zwei Übungen höchstens 1.
- Wiederholungen derselben Übung so weit wie möglich auseinander (z. B. jede neue Runde in anderer Reihenfolge, aber nie dieselbe Übung am Rundenübergang
  direkt hintereinander).
- Reicht die Zeit nicht für eine ganze Runde, eine sinnvolle Auswahl über alle gewählten Kategorien (nicht nur die ersten).
- Gilt auch für Aufwärmen/Abwärmen.

### 1b. Option „Geräte nacheinander“
- In der Karte „Womit?“ ein Schalter **„Geräte nacheinander“** (ja/nein), sichtbar sobald **2 oder mehr Geräte** gewählt sind (`'ohne'` zählt nicht als Gerät).
  Pro Profil merken (`S.geraeteNacheinander`), Standard: aus.
- **An:** Der Hauptteil wird nach Gerät gruppiert: erst alle Übungen mit Gerät A, dann alle mit Gerät B usw. (Reihenfolge der Gruppen zufällig).
  Übungen **ohne Gerät** (falls „Ohne Gerät“ gewählt) werden gleichmäßig in die Gerätegruppen eingestreut. Übungen mit mehreren Geräten kommen in die Gruppe
  des ersten gewählten passenden Geräts. Innerhalb jeder Gruppe gilt die Rundenlogik aus 1a; die Zeit wird anteilig nach Anzahl der Übungen je Gruppe verteilt.
- **Aus:** wie 1a, Geräte gemischt.
- In der Plan-Vorschau die Gerätegruppen als Zwischenüberschriften zeigen (z. B. „🏋️ Hantel“, „🔔 Kettlebell“), wenn die Option an ist.

## 2. Abzeichen (pro Profil, für das normale Training – zählt auch das Abenteuer mit)
### 2a. Prinzip: offene Stufen statt Bronze/Silber/Gold
- Sechseckige Abzeichen (SVG). Jede **Reihe** hat ein eigenes Symbol in der Mitte und eine eigene Grundfarbe.
- Das Abzeichen wird mit jeder Stufe **prunkvoller**:
  1. schlicht (blass) → 2. schlicht farbig → 3. mit Rahmen → 4. mit Band (zwei Bandenden unten) → 5. mit Lorbeerkranz → 6. mit Krone und Edelsteinen.
  Danach je weitere Stufe ein **★** über der Krone; ab ★★★ leichtes Glitzern (Animation, bei `prefers-reduced-motion` aus). Farbe wird mit den Stufen edler (bis Gold/Rosé).
- Funktion z. B. `abzeichenSvg(reihe, stufe)`, später durch Bilder ersetzbar.
- Reihen mit weniger Stufen in der Tabelle unten nutzen die Optik ab „schlicht farbig“ (also: 1. Grenze = Optik 2, 2. Grenze = Optik 3 …).
  **Dranbleiber** nutzt alle Optiken: Training 1 = nur Umriss/Skizze, 5 = schlicht blass, 10 = schlicht farbig, 25 = Rahmen, 50 = Band, 100 = Lorbeer, 250 = Krone.

### 2b. Reihen und Grenzen
| Reihe | Symbol (Vorschlag) | Grenzen | danach je ★ |
|---|---|---|---|
| Dranbleiber (Anzahl Trainings) | Flamme | 1 · 5 · 10 · 25 · 50 · 100 · 250 | +250 |
| Serie (Wochen in Folge mit ≥ 1 Training) | Kalender | 2 · 4 · 8 · 16 · 26 | +13 |
| Ausdauer (Stunden gesamt) | Uhr | 1 · 5 · 12 · 24 · 50 | +50 |
| Wiederholungs-Sammler (eingetragene Wdh. gesamt, aus `leistung`) | Zahlen/Zähler | 500 · 1 000 · 2 500 · 5 000 · 10 000 | +10 000 |
| Entdecker (verschiedene Übungen gemacht) | Kompass | 10 · 20 · 30 · 45 · 60 | +15 |
| Kategorie-Meister – **je Hauptkategorie eine Reihe** (z. B. „Bauch-Meister“; Trainings, in denen die Kategorie vorkam) | Kategorie-Emoji | 10 · 25 · 50 · 100 · 200 | +200 |
| Geräte-Fan – **je Gerät eine Reihe** (z. B. „Kettlebell-Fan“; Trainings mit dem Gerät) | Geräte-Emoji | 10 · 25 · 50 · 100 · 200 | +200 |
| Frühaufsteher (Trainings mit Start vor 8 Uhr) | Sonne | 5 · 15 · 30 · 60 · 100 | +50 |
| Nachteule (Start nach 21 Uhr) | Mond | 5 · 15 · 30 · 60 · 100 | +50 |
| Wochenend-Held (Training an Sa/So) | Hängematte/Stern | 5 · 15 · 30 · 60 · 100 | +50 |

**Einzel-Abzeichen** (ohne Stufen, schlichte Optik):
- Allrounder: jede Hauptkategorie mindestens einmal trainiert
- Glückspilz: 1× Zufallstraining
- Planer: 1× einen Plan (Timer) trainiert
- Freigeist: 1× freies Training

Was „Training“ ist: jeder Verlauf-Eintrag (alle Arten inkl. Abenteuer). Kategorien/Übungen/Geräte eines Trainings bitte aus den vorhandenen Daten ableiten;
wo der Verlauf das bisher nicht speichert, ab jetzt im Verlauf-Eintrag mitspeichern (z. B. `uebungIds`, `kats`, `geraete`) und für alte Einträge das nutzen,
was vorhanden ist (keine Fehler bei fehlenden Feldern).

### 2c. Anzeige
- **Abzeichen-Wand** (eigener Screen, erreichbar über den Verlauf und über den Avatar): Raster aller Abzeichen; erreichte in ihrer aktuellen Stufe,
  noch nicht erreichte blass mit Fortschritt („17 / 25 Trainings“). Tippen zeigt Details (Name, Stufe, nächste Grenze, Datum erreicht).
- **Freischalten** am Ende eines Trainings (Fertig-Screen bzw. Sitzungsende im Abenteuer): kleine Animation pro neuer Stufe
  („Neues Abzeichen: Dranbleiber – Stufe 3!“), bei Outfit-Belohnung zusätzlich „Neu in deiner Garderobe: Sportstirnband“.
- **Übernahme:** Beim ersten Start von v1.11 aus dem vorhandenen Verlauf berechnen und **ohne** Einzel-Animationen freischalten;
  stattdessen einmalig ein Hinweis „Du hast schon X Abzeichen gesammelt!“.
- Speicher pro Profil, z. B. `flivfit.abzeichen.<Profil>` = `{<reihe-id>:{stufe, datum}}` (in `CLAUDE.md` dokumentieren).
- Abzeichen geben **keine** Glühbeeren oder EP.

## 3. Avatar mit Garderobe (für die ganze App)
- Die **Abenteuer-Figur wird der Avatar** des Profils – dieselbe Figur, eine gemeinsame Garderobe.
- **Neue Plätze:** zusätzlich zu Kopf, Hals, Rücken, Hand jetzt **Oberteil, Hose, Schuhe** (`PLAETZE` erweitern, `figurSvg()`/`teilSvg()` entsprechend).
- **Startseite:** kleiner Avatar oben neben der Begrüßung (Tippen öffnet die Garderobe).
- **Garderobe** = der bisherige Ausrüstungs-Screen, erweitert: alle Plätze, Abenteuer-Teile (mit ihren Boni, nur im Abenteuer wirksam) und Abzeichen-Outfits
  (nur zum Schick-Sein, kein Bonus). Gesperrte Outfits blass mit „Freischalten: Dranbleiber Stufe 4“. Link zur Abzeichen-Wand.
- **Outfits über Abzeichen** (alle als SVG-Platzhalter im Stil der Figur):

| Outfit | Platz | Freischalten durch |
|---|---|---|
| Basis-Shirt (3 Farben wählbar) | Oberteil | Dranbleiber 1 |
| Sportstirnband | Kopf | Dranbleiber 10 |
| Hoodie | Oberteil | Dranbleiber 25 |
| Glitzer-Sneaker | Schuhe | Dranbleiber 50 |
| Goldenes Krönchen | Kopf | Dranbleiber 100 |
| Kuschelsocken | Schuhe | Serie 2 |
| Jogginghose | Hose | Serie 4 |
| Superhelden-Umhang | Rücken | Serie 8 |
| Armband | Hand | Ausdauer 1 h |
| Leggings mit Muster | Hose | Ausdauer 5 h |
| Schweißband-Set | Hand | Ausdauer 12 h |
| Sonnenhut | Kopf | Ausdauer 24 h |
| Regenbogen-Shirt | Oberteil | Allrounder |
| Turnbeutel | Rücken | Entdecker 10 |
| Muskel-Shirt | Oberteil | Wiederholungs-Sammler 500 |
| Hantel-Kette | Hals | Wiederholungs-Sammler 1 000 |
| Würfel-Cap | Kopf | Glückspilz |
| Brille | Hand | Planer |
| Bandana | Hals | Freigeist |
| Schlafmütze | Kopf | Frühaufsteher 5 |
| Mond-Pyjama-Hose | Hose | Nachteule 5 |

- Speicher: Besitz/Angelegt in der bestehenden Ausrüstung (`flivfit.abenteuer.<Profil>` → `ausruestung`) mitführen oder in eigenem Schlüssel – bitte so,
  dass Abenteuer-Boni unverändert funktionieren (`ausruestungsBonus` nur für Abenteuer-Teile).

## 4. Freies Training: Einträge nachträglich ändern (aus der Merkliste)
- Im laufenden freien Training lassen sich bereits eingetragene Durchgänge (die Bubbles „8 · 7 · 6“) durch **Antippen** ändern (Zähler-Dialog mit dem Wert)
  oder **löschen** (Button im Dialog).
- Die Änderung wirkt auch in den gespeicherten Leistungen (`flivfit.leistung.<Profil>`) und im späteren Verlauf-Eintrag. Bei Frei-Plänen stimmen danach
  Satz-Zählung und ✓ wieder.
- Den Punkt danach aus `docs/merkliste.md` entfernen. Der Punkt **„Statistiken“** bleibt in der Merkliste (wird erst noch besprochen).

## 5. Abschluss
- Version **1.11.0** (`APP_VERSION` in `index.html`, `VERSION` in `sw.js`).
- `CLAUDE.md` aktualisieren (Zufall-Verteilung + Option, Abzeichen inkl. Speicher und Übernahme, Avatar/Garderobe/Plätze, Frei-Einträge ändern).
- In Handy-Größe testen: Zufall mit 2 Geräten an/aus (Gruppen, gleichmäßige Häufigkeit, Abstand); Abzeichen-Wand mit verschiedenen Stufen inkl. Krone und ★;
  Freischalten nach einem Training; Übernahme aus vorhandenem Verlauf; Avatar auf Startseite, Garderobe mit neuen Plätzen, Outfit anlegen (auch im Abenteuer sichtbar);
  Abenteuer-Boni unverändert; Frei-Eintrag ändern/löschen.
- Danach wie üblich in `main` mergen und kurz zusammenfassen, was geändert wurde.
