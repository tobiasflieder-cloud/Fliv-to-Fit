# Auftrag: FlivFit Version 1.9 – Videos in der App bearbeiten (Kürzen, Drehen, Zuschneiden)

Bitte vorher `CLAUDE.md` lesen (Abschnitt „Daten & Speicher“ → Videos, `komprimiereVideo()`). Baut auf v1.8 auf.
Alle Texte auf Deutsch, Stil wie die normale App (Pastell, nicht die kräftigen Abenteuer-Farben).

## Ziel
Tobi findet das Schneiden in Google Fotos nervig. Videos sollen direkt in FlivFit gekürzt, gedreht und zugeschnitten werden können.
Alles läuft in **einem Durchgang** zusammen mit der bestehenden Komprimierung (Canvas + MediaRecorder): Es wird nur der gewählte Zeitbereich,
gedreht und auf den gewählten Ausschnitt zugeschnitten, neu aufgenommen. Dauer = Länge des Ausschnitts.

## 1. Wann öffnet sich die Bearbeiten-Ansicht?
- **Immer automatisch**, wenn beim Hinzufügen (`#datei` onchange) ein Video ausgewählt wurde – vor der Komprimierung.
  Bei mehreren ausgewählten Videos nacheinander, je eins. Fotos laufen wie bisher ohne diese Ansicht.
- **Nachträglich** über ein neues ✂️-Symbol auf dem Video-Vorschaubild im Übungs-Editor (`renderBilder`), auch für Videos vom GitHub-Stand (Pfad → Blob laden).
  Das Ergebnis ersetzt das Video an derselben Stelle; die Übung gilt danach als lokal geändert (normaler Weg über Speichern/Export).

## 2. Die Ansicht (Vollbild-Overlay, Handy-Hochformat)
- Oben das **Video groß** (stumm, Tippen = Play/Pause), Vorschau zeigt Drehung und Zuschnitt live.
- Drei Reiter (Segment-Umschalter wie in der App):
  1. **✂️ Kürzen**
     - Zeitleiste über die ganze Breite (gern mit ein paar Vorschaubildern als Filmstreifen, wenn einfach machbar) mit zwei ziehbaren Griffen **Start** und **Ende**,
       Bereich außerhalb abgedunkelt, Abspielposition als Strich.
     - Anzeige „2,0 s – 8,0 s · Länge 6,0 s“.
     - Knöpfe zum Feinjustieren: Start −0,5 s / +0,5 s, Ende −0,5 s / +0,5 s.
     - „▶ Ausschnitt abspielen“ spielt nur Start bis Ende (in Schleife bis Stop).
     - Mindestlänge 1 s.
  2. **🔄 Drehen** – Buttons „↺ 90°“ und „↻ 90°“, Vorschau dreht sich mit. Werte 0/90/180/270°.
  3. **⬚ Zuschneiden** – Rahmen über dem Video mit ziehbaren Ecken und verschiebbarer Fläche, außerhalb abgedunkelt.
     Schnellwahl: **Frei / Hochkant 3:4 / Quadrat 1:1 / Quer 4:3** (bei festem Seitenverhältnis bleiben die Ecken im Verhältnis).
     „Zurücksetzen“ = ganzes Bild. Zuschnitt bezieht sich auf das **gedrehte** Bild.
- Unten zwei große Buttons: **„Ganzes Video“** (keine Änderungen, nur wie bisher komprimieren) und **„Übernehmen“**.
  Zusätzlich oben ein X zum Abbrechen (Video wird dann nicht hinzugefügt bzw. bleibt unverändert).
- Bedienung mit Touch (Pointer-Events), Griffe groß genug für Finger (mind. 36 px Trefferfläche).

## 3. Verarbeitung
- `komprimiereVideo()` erweitern bzw. eine Variante mit Optionen `{start, ende, drehung, zuschnitt:{x, y, b, h} (relativ 0–1)}`:
  - zu `start` springen, nur bis `ende` aufnehmen,
  - Canvas-Größe nach Drehung und Zuschnitt berechnen (Ziel weiter max. 720p an der langen Seite, ca. 1,5 Mbit/s, ohne Ton),
  - Frames per `ctx.translate/rotate` drehen und nur den Zuschnitt zeichnen.
- Fortschrittsanzeige wie bisher (dauert so lange wie der Ausschnitt). Klappt die Aufnahme nicht, verständliche Meldung; bei „Ganzes Video“ weiter das bisherige
  Verhalten (Original nehmen, wenn Komprimierung nicht kleiner ist oder fehlschlägt).
- Größenlimit `VIDEO_MAX_MB` danach wie bisher prüfen (durch Kürzen werden zu große Videos jetzt oft passend – Meldung bei zu groß entsprechend anpassen:
  „… bitte kürzer schneiden“).
- Auf Android-Chrome und iOS-Safari testen bzw. sicherstellen, dass `seek` + Aufnahme zuverlässig startet (z. B. auf `seeked` warten, bevor `play` + Recorder starten).

## 4. Abschluss
- Version **1.9.0** (`APP_VERSION` in `index.html`, `VERSION` in `sw.js`).
- `CLAUDE.md` im Abschnitt Videos ergänzen (Bearbeiten-Ansicht, Optionen der Komprimierung).
- In Handy-Größe testen: neues Video → Ansicht geht automatisch auf; Kürzen mit Griffen und ±0,5 s; Drehen; Zuschneiden mit Seitenverhältnissen; „Ganzes Video“;
  ✂️ bei vorhandenem Video; Ergebnis im Training abspielen (Länge, Ausrichtung, Ausschnitt stimmen).
- Danach wie üblich in `main` mergen und kurz zusammenfassen, was geändert wurde.
