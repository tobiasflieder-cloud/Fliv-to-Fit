# FlivFit – Hinweise für Claude Code

Kleine Kraft-Workout-PWA fürs Handy, für zwei Personen (Profile **Fliv** 🌸 und **Flivi** 🌿).
Gehostet über **GitHub Pages** (Branch `main`, Ordner `/`). Kein Build-Schritt, keine Abhängigkeiten.

## Arbeitsweise
- Planung und Absprache passieren im claude.ai-Chat. Hierher kommen nur fertige Bauaufträge.
- Nur das umsetzen, was im Auftrag steht. Bei Unklarheiten nachfragen statt raten.
- Sprache der App und der Code-Kommentare: Deutsch.
- Nach jeder Änderung: Versionsnummer erhöhen (siehe unten) und kurz zusammenfassen, was sich geändert hat.
- Fertige und getestete Änderungen immer direkt in `main` mergen und pushen (dann sind sie über GitHub Pages live).

## Dateien
| Datei | Inhalt |
|---|---|
| `index.html` | Die komplette App: CSS, HTML und JavaScript in einer Datei |
| `sw.js` | Service Worker (Offline-Cache, Updates) |
| `manifest.webmanifest` | PWA-Manifest |
| `data/uebungen.json` | Gemeinsamer Übungspool und Pläne (Stand auf GitHub) |
| `data/bilder/` | Übungsbilder und -videos (`<übungs-id>-<n>.jpg` bzw. `.mp4`/`.webm`/`.mov`) |
| `fonts/`, `icons/` | Nunito-Schrift, App-Icons |

## Versionierung (wichtig)
Bei jeder Änderung beide Stellen anpassen, sonst laden die Handys das Update nicht:
- `index.html`: `const APP_VERSION = 'x.y.z'`
- `sw.js`: `const VERSION = 'flivfit-x.y.z'`

## Daten & Speicher
- **Übungen** (`data/uebungen.json` → `uebungen[]`):
  `{id, name, kategorien[], geraete[], staerke, profile[], werte:{Fliv:{modus:'zeit'|'wdh', wert}, Flivi:{…}}, beschreibung, einseitig, bilder[], geaendert}`
  - `wert: null` bei Zeit = Standarddauer aus den Einstellungen.
  - `bilder[]` enthält Fotos **und Videos** gemischt (Blob lokal, Pfad auf GitHub; erkannt über `istVideo()`).
    Fotos werden auf 1200 px verkleinert. Videos werden beim Hinzufügen komprimiert (`komprimiereVideo()`: Canvas + MediaRecorder,
    720p, ca. 1,5 Mbit/s, ohne Ton, WebM; dauert so lange wie das Video). Ist das Ergebnis nicht kleiner oder klappt es nicht, wird das Original genommen.
    Limit danach max. 20 MB (`VIDEO_MAX_MB`, Meldung „… bitte kürzer schneiden“).
    **Bearbeiten-Ansicht** (`videoBearbeiten()`, Vollbild-Overlay `#video-edit`, v1.9): öffnet sich automatisch für jedes neu hinzugefügte Video
    (nacheinander, vor der Komprimierung) und nachträglich über ✂️ auf dem Video im Übungs-Editor (Videos vom GitHub-Stand werden per `fetch` als Blob geladen;
    das Ergebnis ersetzt das Video an derselben Stelle, gespeichert wird wie immer über „Speichern“). Reiter: ✂️ Kürzen (Zeitleiste mit Filmstreifen,
    Griffe Start/Ende, ±0,5 s, „Ausschnitt abspielen“ in Schleife, Mindestlänge 1 s), 🔄 Drehen (↺/↻ 90°, 0/90/180/270°), ⬚ Zuschneiden
    (Rahmen mit Ecken und verschiebbarer Fläche, Frei / 3:4 / 1:1 / 4:3, Zurücksetzen; bezieht sich auf das gedrehte Bild, wird beim Drehen mitgedreht).
    Vorschau als Canvas (zeigt Drehung und Zuschnitt live). Buttons „Ganzes Video“ (nur komprimieren wie bisher) und „Übernehmen“, X bzw. Zurück = abbrechen.
    Ablauf in `videoVerarbeiten()`. `komprimiereVideo(file, fortschritt, opts)` mit `opts = {start, ende, drehung, zuschnitt:{x, y, b, h}}`
    (Zuschnitt relativ 0–1 zum gedrehten Bild): springt zu `start` (wartet auf `seeked`), nimmt bis `ende` auf, zeichnet per `zeichneGedreht()` gedreht
    und nur den Zuschnitt (max. 720p an der langen Seite). Mit Bearbeitung wird immer das Ergebnis genommen (klappt es nicht → Meldung, nichts geändert);
    „Ganzes Video“ nimmt wie bisher das Original, wenn das Ergebnis nicht kleiner ist. Recorder-Format WebM, sonst MP4 (Safari).
    WebM-Videos aus MediaRecorder kennen ihre Dauer oft nicht – `videoDauer()` ermittelt sie.
    Pfade vom GitHub-Stand bekommen in `norm()` ein `?v=<geaendert>` angehängt, damit ersetzte Dateien gleichen Namens neu geladen werden.
    Im Training: Fotos wechseln alle 2,5 s, Videos laufen stumm bis zum Ende (einziges Medium: in Schleife), siehe `zeigeMedium()`.
    Der Service Worker lädt Videos immer komplett und cacht sie, damit sie offline laufen.
  - Ältere Felder (`kategorie`, `dauer`) werden in `norm()` automatisch umgewandelt.
  - `aehnlich` (v1.17): IDs ähnlicher Übungen, fehlt → `[]` (`norm()`), Export schreibt es mit (nur existierende IDs). Im Übungs-Editor Feld „Ähnlich zu …“
    (Chips + „+ Übung“, Auswahl-Zweck `'aehnlich'` aus dem ganzen Pool). **Symmetrisch:** `speichereEdit()` ergänzt/entfernt die Gegenrichtung bei den anderen
    Übungen und speichert diese lokal (`geaendert` neu). `aehnlichGruppe(id)` = alle über `aehnlich` verbundenen Übungen (beide Richtungen, mehrere Ecken,
    gelöschte ignoriert). Wirkt nur im Zufallstraining, nicht bei Plänen/Frei.
  - `staerke`: 1–3 Sterne, „Wie anstrengend?“ (für das Abenteuer). Fehlt sie, setzt `norm()` 2.
  - `geraete`: Liste aus `GERAETE` (Hantel, Kettlebell, Theraband, Ringe, Klimmzugstange, Liegestützgriffe); leeres Array = „Ohne Gerät“.
    Fehlt das Feld (z. B. ältere lokale Kopien am Handy), setzt `norm()` den Standard aus `STD_GERAETE`, sonst `[]`.
- **Pläne** (`plaene[]`): `{id, name, profil, runden, pause, items:[{id, modus?, wert?}], geaendert}`.
  **Frei-Pläne** (v1.10) liegen im selben Speicher/Export mit `art:'frei'`: `{id, name, profil, art:'frei', items:[{id, saetze}], geaendert}`.
  `plaeneAktiv()` liefert nur Timer-Pläne (Reiter „Pläne“), `freiPlaeneAktiv()` nur Frei-Pläne (Reiter „Frei“).
- **Lokale Änderungen** am Handy: Übungen in IndexedDB (`flivfit` / `uebungen`, Bilder als Blob), Pläne in `localStorage` `flivfit.plaene.lokal`.
  Beim Start wird zusammengeführt (`bauePool()`): Wer das neuere `geaendert` hat, gewinnt. Ist der GitHub-Stand neuer oder gleich, wird die lokale Kopie gelöscht.
  → **Beim Ändern bestehender Übungen in `uebungen.json` das `geaendert` nur dann erhöhen, wenn die Änderung lokale Bearbeitungen am Handy überschreiben soll.** Neue Übungen bekommen den aktuellen Zeitstempel (ms).
- **Leistungen** (`flivfit.leistung.<Profil>` = `{<übungs-id>:[{d, m:'wdh'|'zeit', w, s?, t?}]}`, `leistungEintragen()`): `s` = Seite bei einseitigen Übungen
  (links/rechts = zwei Sätze), `t` = **Session-Kennung** (v1.12: Startzeit des Trainings `T.sid`, im Abenteuer `SITZUNG.start`, frei `FREI.start`).
  Alte Einträge ohne `t` gelten pro Kalendertag als eine Session. **Zeit-Übungen im Timer/Plan/Abenteuer** werden automatisch gespeichert
  (`zeitPhaseBuchen()`): durchgelaufen = volle Dauer, übersprungen/abgebrochen = absolvierte Sekunden (Pause zählt nicht, `restBeiSkip`), unter 3 s nichts.
  Platzhalter-Übungen (IDs mit `_`) werden nicht gespeichert.
- **Pro Profil in `localStorage`**: `flivfit.einstellungen.<Profil>` (u. a. `letzteZeit`, `letzteKats`, `letzteGeraete`, `letzteRunden`, `rundenpause`), `flivfit.verlauf.<Profil>`, `flivfit.leistung.<Profil>` (eingetragene Wdh./Sekunden), `flivfit.frei.<Profil>` (laufendes freies Training), `flivfit.abenteuer.<Profil>` (siehe Abenteuer). Aktives Profil: `flivfit.profil`.
- **Verlauf-Einträge** speichern seit v1.11 zusätzlich `uebungIds`, `kategorien`, `geraete` (`trainingsDaten()`), für Abzeichen. Ältere Einträge ohne diese
  Felder werden aus `kats` (nur echte Kategorien) ausgewertet; fehlende Felder führen nicht zu Fehlern.
  Seit v1.14 zusätzlich `sid` (Session-Kennung wie `t` in den Leistungen), bei Zufall/Plan `ablauf = {bloecke:[{titel, runde?, gruppe?, geraet?, items:[{id, modus, wert}]}],
  pause, rundenpause?, runden, planId?, name?, kats, geraete, zeit}` (`ablaufVon()`), bei Frei `freiPlanId`.
- **Training wiederholen** (v1.14, Abschnitt `/* ---------- Training wiederholen`): „🔁 Nochmal machen“ in der Trainings-Detailansicht (nicht beim Abenteuer);
  in der Übungs-Statistik „🔁“ pro Session öffnet die Detailansicht des Trainings (`trainingZuSession()`: `sid` ↔ `t`, sonst Zeitfenster bzw. gleicher Tag).
  `trainingWiederholen()`: Zufall/Plan → `planAusVerlauf()` → Plan-Vorschau (`PLAN.wiederholung`, Buttons nur 💾 und „Los geht’s“; gespeicherte Pläne
  übernehmen die Werte); fehlende Übungen werden weggelassen (Toast); ohne `ablauf` aus `uebungIds` mit Standardwerten (Toast „Ältere Trainings: …“).
  Titel bei Zufall „🔁 Wiederholung vom 28.12.“. Frei → existierender Frei-Plan (über `freiPlanId`, bei alten Einträgen über den Namen) oder freies Training mit `uebungIds`.
- **Abzeichen** (`flivfit.abzeichen.<Profil>` = `{<reihe-id>:{stufe, datum}, _start:true}`), siehe Abschnitt „Abzeichen & Avatar“.
- Export (`exportieren()`) erzeugt eine ZIP mit `data/uebungen.json` + `data/bilder/` (inkl. Videos), die Tobi ins Repo hochlädt.

## Kategorien
Arme, Beine, Bauch, Rücken, Po, Schulter, Hüfte, Beckenboden, Ganzkörper (9 Haupt, Startseite als 3 × 3-Grid) sowie Aufwärmen und Abwärmen (werden im Zufallstraining automatisch an Anfang/Ende gesetzt). Eine Übung kann mehrere Kategorien haben.

## Trainingsarten
- **Zufall**: Zeit + Kategorien + Geräte („Womit?“) wählen → `erstellePlan()`. Wdh.-Übungen werden mit 3 s pro Wiederholung geschätzt.
  **Verteilung in Runden** (`fuelle()` mit `rundenFolge()`/`rundeBauen()`, v1.11): Jede passende Übung kommt einmal dran (Kategorien abwechselnd,
  Übungen in mehreren Kategorien nur einmal pro Runde), erst dann die nächste Runde → Häufigkeit unterscheidet sich höchstens um 1. Jede neue Runde
  wird neu gemischt (beste von 16 Varianten nach Abstand zu den Wiederholungen), nie dieselbe Übung am Rundenübergang. Reicht die Zeit nicht für eine
  Runde, bleibt die Auswahl über alle Kategorien verteilt. Gilt auch für Auf-/Abwärmen.
  **„Geräte nacheinander“** (`S.geraeteNacheinander`, Schalter in „Womit?“ ab 2 gewählten Geräten, `'ohne'` zählt nicht): Hauptteil nach Gerät gruppiert
  (Blöcke mit `geraet`, Reihenfolge zufällig, Übung mit mehreren Geräten → erstes gewähltes passendes Gerät), Übungen ohne Gerät gleichmäßig eingestreut,
  Zeit anteilig nach Anzahl der Übungen je Gruppe; Plan-Vorschau zeigt die Gruppen als Überschriften („🏋️ Hantel“).
  **Runden** (v1.12, `AUSWAHL.runden`/`S.letzteRunden`: Aus · 2–5): `zirkel()` in `erstellePlan()` wählt N Übungen (eine ausgewogene Runde aus `rundenFolge()`),
  sodass jede R-mal in die Hauptzeit passt (Rundenpausen eingerechnet); Blöcke „Runde r von R“ mit `runde`/`gruppe`, gleiche Reihenfolge in jeder Runde.
  Mit „Geräte nacheinander“ macht jede Gerätegruppe ihre R Runden komplett.
  **„📌 Fest dabei“** (v1.14, `AUSWAHL.fest` = Übungs-IDs, nicht gespeichert; Auswahl über `renderAuswahl` Zweck `'fest'`): feste Übungen kommen immer in den
  Hauptteil (auch außerhalb der Kategorien/Geräte), als eigene Gruppe in `rundenFolge()`; `festSichern()` fügt fehlende gleichmäßig verteilt ein und
  streicht dafür andere Übungen (die häufigste zuerst). Mit Runden in jeder Runde, mit „Geräte nacheinander“ in der passenden Gerätegruppe (sonst wie ohne Gerät).
  Nur feste Übungen passend → Training nur daraus. Vorschau: 📌 vor dem Namen, Hinweis „Dauert ca. X statt Y Min“. Liste wird beim Start (`starteTraining`)
  und Profilwechsel geleert; „Neu mischen“ behält sie. `PLAN.fest` = IDs.
  **„🚫 Nicht dabei“** (v1.17, `AUSWAHL.nicht`, direkt unter „Fest dabei“, Auswahl-Zweck `'nicht'`): diese Übungen lässt `erstellePlan()` überall weg
  (Hauptteil, Auf-/Abwärmen, Runden, Gerätegruppen, Ersetzen in der Vorschau, `PLAN.nicht`). Eine Übung steht nur in einer der beiden Listen (Auswahl in einer
  entfernt sie aus der anderen). Geleert wie `fest`. **Ähnlich-Gruppen:** `erstellePlan()` sperrt vorab pro Gruppe alle bis auf eine zufällige Übung
  (über das ganze Training); feste Übungen kommen immer (auch zwei ähnliche) und sperren die übrigen ihrer Gruppe. Auf-/Abwärmen je einmal. **Rundenpause** (`rundenPause()`, Einstellung
  „Rundenpause“ 10–120 s, Standard Pause × 1,5): `bauePhasen()` nimmt sie zwischen Runden derselben Gruppe (Pause-Phase mit `hinweis` „Gleich Runde 3“),
  `planInfo()` rechnet sie mit. Vorschau „🔁 3 Runden“ mit den N Übungen; „Als Plan speichern“ übernimmt Runden, Pause und `rundenpause`
  (Pläne haben optional `rundenpause`, im Plan-Editor einstellbar ab 2 Runden).
- **Zufalls-Vorschau bearbeiten** (v1.17, nur `PLAN.art === 'zufall'`, auch „Nochmal machen“ einer Zufalls-Wiederholung): Tippen auf eine Übung
  (`.plan-item[data-pb][data-pi]` = Block-/Item-Index) → `vorschauMenu()`: 🔀 Zufällig ersetzen (`vorschauZufall()`: gemeinsame Kategorie bzw. Auf-/Abwärmen,
  erlaubte Geräte, nicht „Nicht dabei“, keine schon enthaltene Ähnlich-Gruppe, möglichst neu; `PLAN.versucht` merkt bereits gezeigte), 🔍 Selbst auswählen
  (Auswahl-Zweck `'ersetzen'`, Einfachauswahl, Warnung bei ähnlicher Übung), ✏️ Wert ändern (`wertWaehlen()`, `wertGeaendert`), ↑/↓, 🗑️ Entfernen
  (mind. eine bleibt). `vorschauListen(bi)` liefert die betroffenen `items`-Arrays: mit Runden dieselbe Position in allen Runden derselben `gruppe`.
  Geänderte Einträge haben `geaendert:true` (✎). „Neu mischen“ verwirft, 💾 speichert den Stand (geänderte Werte mit `modus`/`wert`), der Verlauf-`ablauf` auch.
- **Plan**: fester Zirkel mit Runden und eigener Pause, optional eigene Werte pro Übung.
- **Frei**: ohne Timer, Wiederholungen/Sekunden pro Durchgang eintragen, Pausen-Uhr.
  Frei-Pläne: im Reiter Frei anlegen (`renderFreiPlanEdit`: Name, Übungen in fester Reihenfolge, Sätze pro Übung 1–10), starten (`freiPlanStarten`).
  Das laufende Training merkt sich den Plan in `FREI.plan = {id, name, saetze:{<übungs-id>:n}}`; die Karten zeigen Satz-Plätze („Satz 1 … n“),
  der Eintrag-Dialog „Satz 2 von 3“, alle Sätze geschafft → ✓. Weitere Sätze darüber hinaus sind möglich. Verlauf-Titel = Planname.
  Einträge ändern/löschen (v1.11): Bubble antippen → `freiEintragAendern()` (Zähler-Dialog mit „Eintrag löschen“); ändert auch den passenden Eintrag in
  `flivfit.leistung.<Profil>` (gleiche Zeitmarke `d`, für ältere Einträge der zeitlich nächste mit gleichem Wert).
- **Abenteuer**: Spielmodus mit Wesen, die man aufheitert (siehe unten).
- Timer-Ablauf in `bauePhasen()` (Phasen: bereit, uebung, wechsel, pause; im Abenteuer zusätzlich wandern, rast, ladenfrage, grummel, abwehr, puste). Countdown-Töne in den letzten 5 s (`countdownTon`), Wdh.-Phasen ohne Countdown mit „Fertig – eintragen“.

## Gerätefilter
- **Zufall „Womit?“** (Mehrfachauswahl, `geraetErlaubt()`): keine Auswahl = alle Übungen. Sonst ist eine Übung erlaubt, wenn mindestens eines ihrer Geräte gewählt ist; Übungen ohne Gerät nur, wenn „Ohne Gerät“ (`'ohne'`) gewählt ist. Gilt auch für Auf-/Abwärmen (bleibt nichts übrig, fällt der Block weg). Kein Treffer → Toast „Keine Übungen für diese Auswahl“.
- **Übungsliste und Übungsauswahl** (Einfachauswahl, `geraetFilter()`): „Alle“, „Ohne Gerät“ oder ein Gerät.

## Abenteuer (v1.6 Kampf-Kern, v1.7 Karte/Level/Animationen, v1.8 Glühbeeren/Laden/Ausrüstung/Items)
Code im Abschnitt `/* ---------- Abenteuer ---------- */` in `index.html`. Vierter Reiter auf der Startseite (`S.modus = 'abenteuer'`).
Grundsätze: für jeden allein, cozy, sanft – man kann nicht verlieren, keine Strafen.
- **Idee:** Grummelige Wesen (`WESEN`) haben einen Laune-Balken (`ziel`). Übungen sind Angriffe; ist der Balken voll, kommt das Wesen ins Freundebuch.
- **Reiter:** Status (Figur mit Ausrüstung → Ausrüstung-Screen, Level, EP-Balken, Energie, Glühbeeren, ggf. „Smoothie trinken“) → Karte mit nächstem Ziel und „Weiter wandern“ → „Womit?“ (eigene Geräteauswahl `AB.geraete`, Logik `geraetErlaubt()`)
  → Angriffs-Slots (`AB.slots`, bearbeiten über `renderAuswahl` mit Zweck `'slots'`, Anzahl `slotAnzahl()`) → Freundebuch und Laden.
- **Karte** (`KARTE`, Gebiete mit Stationen in Wegreihenfolge; weitere Gebiete anhängen): Gebiet 1 „Pilzwald“:
  Start → pilz → Rastplatz → igel → schnecke → Rastplatz → kraehe → moosriese. `AB.position` = Index der Station, an der die Figur steht.
  Darstellung als SVG (`karteSvg()`, Weg aus Bézier-Stücken `wegStueck()`, Deko `karteDeko()`), im Reiter scrollbar, im Trainings-Screen als Mini-Ausschnitt.
  Steht man an einem noch nicht befreundeten Wesen (z. B. nach Abbruch), startet der Button direkt den Kampf dort.
- **Sitzung** (`SITZUNG`, `abenteuerStarten()`): vom Tippen auf „Weiter wandern“ bis „Für heute genug“ oder Abbruch. Timer-Engine mit `T.ab`,
  `abenteuerPhaseEnde()` hängt die Phasen fortlaufend an:
  bereit (10 s) → wandern (30 s, Aufwärmen-Übung, Figur läuft live, `figurBewegen()`) → an der Station:
  Wesen → Kampf (bereit mit Intro → Angriff → grummel 5 s → abwehr 15 s → pause → Angriff …),
  Rastplatz → rast (30 s, Abwärmen-Übung, Energie voll, +30 EP, +5 🫐) → ladenfrage (10 s „Laden ansehen?“; ohne Tippen automatisch weiter)
  → wandern. Tippen öffnet den Laden mit „Weiter wandern“; zurück in den Trainings-Screen geht es weiter (popstate-Sonderfall bei laufendem `T`).
  Sieg → `abenteuerSieg()` → Sieg-Screen mit „Weiter wandern“ (gleiche Sitzung) und „Für heute genug“ (`sitzungBeenden()` → Zusammenfassung).
  Freundebuch „Besuchen“ startet einen Kampf mit einem Freund direkt (ohne Wanderung, Position bleibt).
  Abbruch (X): Karte und Freunde bleiben, die Laune des halb aufgeheiterten Wesens nicht.
- **Kampf-Formeln:** Bonus (`abBonus`): ×2, wenn eine Kategorie zu `mag` gehört; sonst ×0,5, wenn alle Kategorien in `nein` sind; sonst ×1.
  Laune pro Sekunde Angriff = `staerke × bonus × (1 + 0,05 × (Level − 1)) × (1 + Ausrüstungs-Bonus) × (1,5 mit Kicherkraut)` (`launeProSek`). Bei Wdh.-Übungen höchstens bis zur geschätzten Dauer
  (Wdh. × 3 s); nach „Fertig“ bzw. Zeitablauf wird der Rest gutgeschrieben, beim Überspringen nicht.
  Automatische Angriffswahl (`waehleAngriff`): höchster Bonus, bei Gleichstand zufällig, nicht zweimal direkt hintereinander.
- **Energie** (`AB.energie`, bleibt zwischen Kämpfen erhalten): Maximum `100 + 5 × (Level − 1)` + Energie-Bonus der Ausrüstung (`maxEnergie`). Neuer Tag seit `AB.energieDatum` → voll
  (`energieAuffrischen`). Abwehr durchgehalten −10, übersprungen −25. Energie ≤ 0 → puste (30 s), danach 50 % des Maximums. Rastplatz → Maximum.
- **EP & Level** (nur im Abenteuer): 10 EP pro Minute Sitzungszeit (laufend gebucht in `sitzungBuchen`), +30 EP pro Rastplatz,
  Wesen: `ziel / 2`, beim ersten Mal `ziel`; Moosriese beim ersten Mal +150 Gebiets-Bonus.
  Level n → n+1 braucht `100 × n` EP (`levelInfo`). Pro Level: +5 % Laune-Wirkung, +5 max. Energie. 7. Slot ab Level 3, 8. ab Level 6.
  Gebiet 2 (gibt es noch nicht) öffnet sich ab Level 5, wenn der Moosriese befreundet ist (`KARTE[0].weiter`, nur als Hinweis).
  Level-ups werden in `AB_LEVELUPS` gesammelt und als Overlay gezeigt (`levelUpZeigen`).
- **Glühbeeren 🫐** (`AB.beeren`, nur im Abenteuer): 2 pro Minute (laufend in `sitzungBuchen`), pro Wesen `ziel / 10` (gerundet, erstes Mal doppelt),
  +5 pro Rastplatz (+20 mit Wanderrucksack, `rastBeeren`). Anzeige im Status, auf Sieg-Screen und Sitzungsende (Zähl-Animation), im Verlauf.
- **Laden** (`renderLaden`, Screen `laden`): Ausrüstung und Items mit SVG-Grafik (`ladenBild`), Kauf mit Bestätigung; zu wenig 🫐 → „Noch X 🫐“.
  Geschenke ohne Preis, gesperrt bis man sie hat („Geschenk vom …“).
- **Ausrüstung** (`AUSRUESTUNG`, Plätze siehe „Abzeichen & Avatar“; Screen `ausruestung` = Garderobe, über Tippen auf die Figur):
  Pilzhut (Geschenk Grummelpilz, +10 % Beine), Blätterkrone (150 🫐, +5 % alle), Igel-Mütze (Geschenk Igel, +10 % Bauch), Nebelschal (Geschenk Schnecke,
  +10 % Schulter), Federschal (80 🫐, +10 % Rücken), Moosumhang (Geschenk Moosriese, +10 max. Energie), Wanderrucksack (100 🫐, +20 🫐 pro Rastplatz),
  Pusteblumen-Stab (90 🫐, +10 % Po und Hüfte), Sonnenbrille (40 🫐, nur cool). Die Brummelkrähe schenkt nichts.
  Bonus (`ausruestungsBonus`): pro angelegtem Teil der höchste passende Kategorie-Bonus (bzw. `alle`), alle Teile addiert → Faktor `1 + Summe`.
  Geschenke kommen beim ersten Aufheitern (`geschenkGeben`, auf dem Sieg-Screen angezeigt, bei freiem Platz gleich angelegt).
  Im Kampf zeigt das Laune-Plus mitwirkende Teile („🪶 +10 %“). Figur mit Teilen als SVG-Ebenen: `figurInhalt()`/`figurBild()`/`teilSvg()` (Karte, Kampf, Ausrüstung).
- **Items** (`ITEMS`, gestapelt in `AB.inventar`): Heil-Smoothie 🥤 (25 🫐, +50 Energie), Kicherkraut 🌿 (20 🫐, nächster Angriff ×1,5),
  Glückskeks 🥠 (40 🫐, doppelte EP für diesen Kampf: Wesen-EP und Minuten-EP des Kampfs noch einmal). Einsetzen nur in der Pause („🎒 Item“, `itemWaehlen`),
  Smoothie auch im Reiter. Laufende Wirkungen (`T.ab.kicher`, `T.ab.keks`) gehören zum Kampf und werden nicht gespeichert.
- **Kräftigere Farben nur im Abenteuer:** Klasse `.abenteuer` überschreibt die CSS-Variablen (satter, mehr Kontrast) auf dem Reiter-Inhalt,
  `#s-training.abenteuer`, `#s-fertig.abenteuer`, Laden, Ausrüstung und Freundebuch; Wesen, Karte und Figur mit `saturate`. Der Rest der App bleibt unverändert.
- **Verlauf:** ein Eintrag pro Sitzung (`id` der Sitzung, wird bei jedem Sieg und am Ende aktualisiert), ab 1 Minute, auch bei Abbruch:
  `art:'abenteuer'`, Titel „🌳 Abenteuer: Grummelpilz, Igel“ (bzw. „Pilzwald“), `dauer`, `uebungen` = Angriffe, `wesen:[ids]`, `ep`, `beeren`, `puste`.
- **Speicher:** `flivfit.abenteuer.<Profil>` = `{slots:[id], geraete:[], freunde:{<wesen-id>:{erstesMal, anzahl}}, position, energie, energieDatum,
  ep, uebernahmeV17, beeren, inventar:{<item-id>:anzahl}, ausruestung:{besitz:[id], angelegt:{kopf, hals, ruecken, hand}}, uebernahmeV18}`.
  Das Level wird immer aus `ep` berechnet. Ein laufender Kampf wird nicht gespeichert. `abLaden()` steht hinter den Ausrüstungs-Konstanten (Reihenfolge wichtig).
  **Übernahme aus v1.6** (`abUebernahme`, einmalig): EP aus Abenteuer-Minuten im Verlauf und Freundebuch (erstes Mal doppelt, Wiederholungen `ziel / 2`),
  Position = Station nach dem letzten befreundeten Wesen.
  **Übernahme aus v1.7** (`abUebernahmeV18`, einmalig): Glühbeeren aus Abenteuer-Minuten im Verlauf und Freundebuch, Geschenke bereits befreundeter Wesen.
- **Grafik:** Platzhalter-SVGs: `wesenSvg(id, stimmung)` (grummelig < 33 %, neutral bis 66 %, fröhlich darüber, strahlend beim Sieg, skeptisch kurz bei
  Resistenz), Karte `karteSvg()`, Figur `figurSvg()`/`figurBild()` mit `teilSvg()`, Laden `ladenBild()`. Zum Ersetzen durch echte Bilder nur diese Funktionen ändern.
- **Animationen** (nur CSS/SVG, bei `prefers-reduced-motion` aus bzw. reduziert, `WENIG_BEWEGUNG`): Treffer alle 2–3 s (`treffer`: kichern + Herzchen in
  Kategorie-Farbe; Schwäche: lachen, Funkenregen, „Das mag es!“; Resistenz: skeptischer Blick + graues Wölkchen), Stimmungswechsel „Plopp“ mit Glitzer,
  Grummel-Angriff (Backen aufblasen, Wolke fliegt zum Energie-Balken, Balken wackelt), Sieg mit Blüten-Konfetti, EP-Zähl-Animation, Level-up-Overlay.
- **Erweiterungspunkte für später:** Begleiter (Bonus in `launeProSek`), Gebiet 2 und weitere Gebiete mit Bossen (`KARTE`),
  Bedingungen (Felder in `WESEN`/`KARTE`), Tagesaufgaben, Abzeichen, eigene Grafiken.

## Statistiken (v1.12)
Code im Abschnitt `/* ---------- Statistiken` in `index.html`. Der Verlauf hat drei Reiter (`V_TAB`): Trainings · 📈 Übungen · 📊 Überblick.
- **Sessions** (`uebungSessions(id, modus)`): Einträge einer Übung je Modus gruppiert nach `t` bzw. Kalendertag, mit Summe und bestem Satz.
  Wdh. und Sekunden werden nie vermischt (Umschalter, wenn eine Übung beides hat).
- **📈 Übungen:** Liste aller Übungen mit Leistungen (nach Sessions sortiert, Suche). Screen `uebungstat` (`renderUebungStat`, auch über „📈 Statistik“ im
  Übungs-Editor): Kennzahlen im Zeitraum (4 Wochen · 3 Monate · 1 Jahr · Alles) + „insgesamt“, Rekorde (bester Satz / beste Session bzw. längste Haltezeit /
  meiste Sekunden), Graph „Pro Woche“ (`balkenSvg`, leere Wochen als 0, aktuelle Woche hervorgehoben), Graph „Pro Session“ (`linienSvg`: Summe + bester Satz
  gestrichelt, ⭐ = neuer Rekord gegenüber allen früheren Sessions), letzte Sessions mit L/R bei einseitigen Übungen. Tippen auf Balken/Punkte → Info-Zeile (`graphBinden`).
- **📊 Überblick** (`verlaufUeberblick`, Zeitraum 3 Monate · 1 Jahr · Alles): Minuten und Trainings pro Monat, Kategorien-Verteilung (über `trainingKats`),
  Top 10 Übungen nach Sessions, Trainingsarten (Anzahl und Minuten).
- Graphen sind eigenes SVG ohne Bibliothek.
- **Verlauf-Liste** (v1.16, Abschnitt `/* ---------- Verlauf-Liste und Trainings-Detail`): kompakte Zeilen mit Datum-Kachel, „Name · Dauer“ (`trainingName()`:
  Zufall / 🔁 Wiederholung / Planname / Frei bzw. Frei-Planname / 🌳 Abenteuer), Zeile „Wochentag Uhrzeit · X Übungen · Y Sätze“ (Abenteuer: Angriffe · Wesen),
  „abgebrochen“ dezent, Kategorien-Farbbalken (`katBalken()`, Anteile nach Sätzen; Cozy Kategorie-Farben, Frost `--kb1…--kb6`), ★-Anzahl neuer Rekorde, „›“.
  **Zählung** (`trainingZahlen()`): Übungen = verschiedene IDs (Sätze + `uebungIds`, nicht mehr `uebungen`), Sätze = Leistungs-Einträge des Trainings
  (`trainingSaetze()`: `t === sid`, ohne `sid` über das Zeitfenster des Trainings, Einträge ohne `t` über `d`). Ohne Satzdaten nur die Übungszahl.
- **Trainings-Detail** (Screen `trainingdetail`, `renderTrainingDetail({datum})`, Zustand `TD`): Kopf mit Datum und 🗑 (Löschen mit Bestätigung), Titel
  (Frost mit blauem Punkt) + Kategorien, Kacheln Dauer · Wdh. gesamt · Übungen / Sätze · Haltezeit (nur > 0); Abenteuer: Angriffe, EP, Glühbeeren, Wesen.
  Übungen in der Reihenfolge der Sätze (`uebungGruppen()`: je Übung und Modus Summe, Vergleich zur vorigen Session ↑/↓/±0, Satz-Rekord = Kästchen blau mit ★,
  Session-Rekord = ★ neben der Summe, gegenüber allen früheren Sessions); danach Übungen ohne Werte („keine Werte gespeichert“). Erst 3 Übungen,
  „+ X weitere Übungen“ zum Aufklappen. Tippen auf eine Übung → `uebungstat`. Unten „🔁 Nochmal machen“ (nicht beim Abenteuer).
- **Wochenziel** (v1.15): Minuten pro Woche, pro Profil in `S.wochenziel` (`null` = kein Ziel). Einstellen im Verlauf (Reiter Trainings, Karte „Diese Woche“:
  „🎯 Wochenziel setzen“ bzw. Antippen der Zielanzeige → `wochenzielEinstellen()`, 10–1200 Min in 10er-Schritten, „Kein Ziel“). Anzeige mit Balken und ✓ bei
  erreichtem Ziel (`zielStand()`, zählt wie `dieseWoche()` alle Trainings inkl. Abenteuer) im Verlauf, auf der Startseite (Cozy: im Wochen-Kasten,
  Frost: „ZIEL 60 MIN ✓“ im blauen Wochenblock). Fertig-Screen: einmal pro Woche „🎯 Wochenziel geschafft!“ (`zielFeierHtml()`, Merker `S.zielGefeiert` = Wochenstart).

## Abzeichen & Avatar (v1.11)
- **Abzeichen** (`AZ_REIHEN`, Code im Abschnitt `/* ---------- Abzeichen` in `index.html`): pro Profil, für alle Trainings inkl. Abenteuer (jeder Verlauf-Eintrag).
  Reihen: Dranbleiber (Trainings 1·5·10·25·50·100·250, +250), Serie (Wochen in Folge 2·4·8·16·26, +13), Ausdauer (Stunden 1·5·12·24·50, +50),
  Wiederholungs-Sammler (Wdh. aus `leistung` 500·1000·2500·5000·10000, +10000), Entdecker (verschiedene Übungen 10·20·30·45·60, +15),
  je Hauptkategorie „…-Meister“ und je Gerät „…-Fan“ (Trainings 10·25·50·100·200, +200), Frühaufsteher (Start vor 8 Uhr), Nachteule (Start ab 21 Uhr),
  Wochenend-Held (Sa/So) (je 5·15·30·60·100, +50). Einzel: Allrounder (alle Hauptkategorien), Glückspilz (Zufall), Planer (Timer-Plan), Freigeist (Frei).
  Start eines Trainings = `datum − dauer` (Abenteuer: `datum`). Werte in `azStatistik()`/`azWert()`, Stufe in `azStufe()` (nach der letzten Grenze je `plus` eine Stufe).
- **Frost Mono** (v1.14): `abzeichenSvg(reihe, optik, sterne, zahl)` verzweigt bei `S.design === 'frost'` zu `abzeichenFrostSvg()`: 0 grauer gestrichelter
  Umriss · 1 weiß mit schwarzer Linie · 2 schwarz · 3 + blauer Ring · 4 + feiner schwarzer Außenring · 5 + blauer Querbalken · 6 blau mit feinem blauem Ring,
  Sterne weiß über dem Symbol. Mitte: Linien-Symbol aus `AZ_LINIEN` (je Reihen-ID, 24er-Raster), darunter die Stufen-Grenze in Monospace (`azFrostZahl()`).
  Gesperrte Abzeichen in der Wand und im Detail = Optik 0. Startseiten-Knopf in Frost: letztes Abzeichen + Anzahl (`.frost-az-knopf`).
- **Optik** (`abzeichenSvg(reihe, optik, sterne)`, `azOptik()`): Sechseck mit Symbol und Reihenfarbe; Optik 0 Umriss · 1 blass · 2 farbig · 3 Rahmen ·
  4 Band · 5 Lorbeer · 6 Krone mit Edelsteinen, danach je Stufe ★ (ab ★★★ Glitzern, bei `prefers-reduced-motion` aus). Rahmenfarbe Silber → Bronze → Gold → Rosé.
  Dranbleiber nutzt alle Optiken (Stufe 1 = Umriss), andere Reihen beginnen bei „farbig“ (Stufe 1 = Optik 2), Einzel-Abzeichen = Optik 2.
- **Abzeichen-Knopf auf der Startseite** (v1.11.1, `abzeichenKnopf()`, `#h-abzeichen` links neben dem Avatar): zeigt das zuletzt erreichte Abzeichen
  (neuestes `datum`) in seiner Optik bzw. ein Umriss-Sechseck, Zähler-Punkt mit der Anzahl erreichter Abzeichen (bei 0 ausgeblendet), Tippen → Abzeichen-Wand.
  Hüpft einmal, wenn seit dem letzten Anzeigen der Startseite eine neue Stufe dazukam (Merker `flivfit.abzeichen.gesehen.<Profil>` = `{<reihe-id>:stufe}`).
- **Abzeichen-Wand** (Screen `abzeichen`, über Verlauf, Garderobe und den Abzeichen-Knopf): Raster nach Gruppen, Fortschritt „17 / 25“, Tippen = Details.
- **Freischalten** (`abzeichenFeiern()` im Fertig-Screen bzw. am Sitzungsende im Abenteuer): Overlay mit neuen Stufen und neuen Outfits.
  **Übernahme** (`azLaden()` nach `bauePool()`, weil der Übungspool gebraucht wird): erster Start berechnet alles still, dann einmalig „Du hast schon X Abzeichen gesammelt!“.
  Abzeichen geben keine EP oder Glühbeeren.
- **Avatar = Abenteuer-Figur** mit gemeinsamer Garderobe; kleiner Avatar auf der Startseite (öffnet die Garderobe). Plätze (`PLAETZE`): kopf, hals,
  oberteil, hose, schuhe, ruecken, hand. Figur mit Körper (`figurInhalt()`, Grundkleidung `GRUND`, Teile über `teilSvg()`; Karte/Kampf/Garderobe/Startseite).
- **Garderobe** (Screen `ausruestung`, `renderAusruestung(arg)`; aus dem Abenteuer mit `{abenteuer:true}` in Abenteuer-Farben): Abenteuer-Teile (Boni nur
  im Abenteuer) und Abzeichen-Outfits (`OUTFITS`, in `AUSRUESTUNG` mit `outfit:true`, kein Bonus, nicht im Laden). Gesperrte Outfits blass mit
  „Freischalten: … Stufe X“. Basis-Shirt in 3 Farben (`AB.ausruestung.farben.basisshirt`). Neue Outfits werden bei freiem Platz gleich angelegt.
  Besitz/Angelegt weiter in `flivfit.abenteuer.<Profil>` → `ausruestung`; `ausruestungsBonus` wirkt nur über Teile mit Boni.

## Design
Nur fürs Handy (Hochformat) gedacht; Safe-Areas beachten. Schrift Nunito. **Zwei Designs** (v1.13), pro Profil wählbar in den Einstellungen (Bereich „Design“
ganz oben), gespeichert in `S.design = 'cozy' | 'frost'` (Standard `'cozy'`). `designAnwenden()` (läuft in `profilLaden()`) setzt `<html data-design="…">`
und die `theme-color`; Umschalten ohne Neuladen, Profilwechsel wechselt das Design mit.
- **🌸 Cozy:** warm, pastellig, rund – Werte in `:root`.
- **Frost Mono:** hell, reduziert, Schwarz-Weiß mit Blau `#2E5BFF` als Akzent (Orange `#FF6B3D` nur für Hinweise), Ecken 4 px, keine weichen Schatten,
  1-px-Linien, große enge Überschriften, Technik-Labels in System-Monospace (`--mono`, Großbuchstaben, 11 px). Alles im CSS-Block
  `/* ===== v1.13: Design „Frost Mono“` unter `html[data-design="frost"]`. Startseite mit eigenen Bausteinen (`.nur-frost` / `.nur-cozy`):
  Profil-Label „● FLIVFIT / FLIV“ (Tippen wechselt das Profil), Abzeichen-Knopf in Frost-Optik (`abzeichenKnopf(true)`), Begrüßung „Hallo / Fliv.“,
  `kwText()`, blauer Wochenblock (`frostWoche()`), nummerierte Kategorie-Kacheln, Start-Button mit blauem Pfeilkreis. Timer: Pause = blaue Vollfläche.
- **Regeln:** Oberflächenfarben der normalen App nur über CSS-Variablen (`--flaeche`, `--flaeche2`, `--hinweis-bg`, `--gefahr`, `--nav-bg`, `--graph-*` …),
  keine neuen fest eingetragenen Hex-Werte in UI-CSS oder UI-Templates. Kategorie-/Gerätefarben, Abzeichen-, Avatar-, Wesen- und Karten-Grafiken bleiben fest.
  **Abenteuer vorerst ausgenommen:** Bereiche mit `.abenteuer` (Reiter-Inhalt, `#s-training.abenteuer`, Laden, Freundebuch, Garderobe aus dem Abenteuer,
  Sieg-Screen) setzen unter Frost die Cozy-Grundwerte zurück; Frost-Regeln für gemeinsame Klassen sind mit `:not(.abenteuer *)` bzw. `:not(.abenteuer)` begrenzt.

## Testen
Lokal z. B. mit `python3 -m http.server` im Repo-Ordner und im Browser mit Handy-Ansicht (ca. 390 × 800) öffnen.
