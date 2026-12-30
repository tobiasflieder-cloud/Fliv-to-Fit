# Auftrag: FlivFit Version 1.14 – Abzeichen im Frost-Mono-Stil, Training wiederholen, „Fest dabei“ im Zufallstraining

Bitte vorher `CLAUDE.md` lesen. Baut auf v1.13.1 auf. Alle Texte auf Deutsch.

## 1. Abzeichen im Frost-Mono-Design
Nur wenn `S.design === 'frost'`; im Cozy-Design bleiben die bisherigen bunten Abzeichen (`abzeichenSvg`) unverändert.
- Eigene Darstellung (z. B. `abzeichenSvgFrost(reihe, optik, sterne)` oder Weiche in `abzeichenSvg`), gleiche Stufen-Logik (`azOptik()`), nur andere Optik:
  | Optik | Frost-Darstellung |
  |---|---|
  | 0 | Sechseck nur als gestrichelter Umriss in `#8A8C85` |
  | 1 | weißes Sechseck mit schwarzer Linie (1,5 px) |
  | 2 | schwarz gefülltes Sechseck |
  | 3 | schwarz + äußerer blauer Ring (Sechseck, 2 px, `#2E5BFF`) |
  | 4 | wie 3 + zweiter, äußerster feiner schwarzer Ring |
  | 5 | wie 4 + kleiner blauer Querbalken oben im Sechseck |
  | 6 | blau gefülltes Sechseck mit feinem blauem Außenring (statt Krone) |
  | ★ | Sterne klein in Weiß unter der Zahl bzw. über dem Symbol; ab ★★★ dezentes Glitzern (bei `prefers-reduced-motion` aus) |
- **Mitte:** das Symbol der Reihe als **feine Linien-Grafik** (Strichstärke ~1,5, keine Füllung; weiß auf Schwarz/Blau, schwarz auf Weiß),
  darunter klein die **Grenze/Zahl der Stufe in Monospace** (z. B. „25“).
- Gilt überall: Abzeichen-Wand (Raster, Details), Abzeichen-Knopf auf der Startseite, Freischalt-Overlay (`abzeichenFeiern`), Garderobe-Hinweise.
- Gesperrte Abzeichen in der Wand: Optik 0 in Grau mit Fortschritt („17 / 25“) in Monospace.

## 2. Training wiederholen („🔁 Nochmal machen“)
- **Speichern:** Ab jetzt speichern Verlauf-Einträge von **Zufall** und **Plan** ihren genauen Ablauf, z. B. `ablauf = {bloecke:[{titel, runde?, gruppe?, items:[{id, modus, wert}]}], pause, rundenpause?, runden?}`
  (so, dass daraus wieder ein `PLAN` gebaut werden kann). **Frei** speichert `uebungIds` (gibt es schon) und ggf. Frei-Plan-Bezug.
- **Aufruf:**
  - Im Verlauf (Reiter Trainings): Tippen auf einen Eintrag öffnet eine kleine Detailansicht/Dialog mit Übungsliste und Knopf **„🔁 Nochmal machen“**.
  - In der Übungs-Statistik (`uebungstat`) in der Liste „Letzte Sessions“: pro Session „🔁“ → wiederholt das **Training**, zu dem die Session gehört
    (Zuordnung über Session-Kennung `t` ↔ Verlauf-Eintrag; ohne Treffer bzw. bei alten Einträgen ohne `t`: Training desselben Tages, sonst Knopf ausblenden).
- **Verhalten:**
  - **Zufall/Plan mit `ablauf`:** exakt dieselben Übungen, Reihenfolge, Werte, Runden und Pausen → direkt in die Plan-Vorschau (`renderPlan`), von dort
    „Los geht’s“ oder 💾 „Als Plan speichern“. Übungen, die es nicht mehr gibt, werden weggelassen (kurzer Hinweis).
  - **Zufall/Plan ohne `ablauf` (ältere Einträge):** Training aus `uebungIds` in gespeicherter Reihenfolge mit den aktuellen Standardwerten des Profils
    (Runden 1, normale Pause); Hinweis „Ältere Trainings: aktuelle Standardwerte“.
  - **Frei:** startet ein freies Training mit denselben Übungen (wie `zweck:'frei'`), die letzten Werte stehen wie gewohnt als Vorschlag im Eintrag-Dialog.
    Gehörte es zu einem Frei-Plan, der noch existiert: diesen Plan starten.
  - **Abenteuer:** kein „Nochmal machen“ (Knopf nicht anzeigen).
  - Wiederholte Trainings landen ganz normal im Verlauf (Art wie das Original; Titel bei Zufall z. B. „🔁 Wiederholung vom 28.12.“).

## 3. „📌 Fest dabei“ im Zufallstraining
- Reiter Zufall, unter „Was trainieren?“: neuer Bereich **„📌 Fest dabei“** mit den gewählten Übungen als Chips (mit ✕) und Knopf **„+ Übung“**
  → bestehende Übungsauswahl (`renderAuswahl`, neuer Zweck z. B. `'fest'`, Mehrfachauswahl, Suche/Filter wie gewohnt, Pool des Profils).
- **Logik in `erstellePlan()`:**
  - Feste Übungen kommen **auf jeden Fall** in den Hauptteil, auch wenn sie nicht zu den gewählten Kategorien/Geräten passen.
  - Sie werden **verteilt** eingeplant (nicht alle am Anfang), die restliche Zeit füllt die bisherige Logik (Runden-Verteilung, Kategorien, Geräte, „Geräte nacheinander“).
  - Ohne Runden: jede feste Übung mindestens einmal; reicht die Zeit für mehr Durchläufe, zählen sie in der normalen Runden-Verteilung mit.
  - Mit Runden: feste Übungen sind Teil des Zirkels, also in **jeder** Runde. Mit „Geräte nacheinander“ in der passenden Gerätegruppe (ohne Gerät eingestreut).
  - Passen allein die festen Übungen nicht in die gewählte Zeit: trotzdem alle einplanen, in der Vorschau Hinweis „Dauert ca. 18 statt 15 Min“.
  - Sind keine Kategorien/Übungen sonst passend, aber feste Übungen gewählt: Training nur aus den festen Übungen (kein Fehler-Toast).
- **Nicht merken:** Die Liste ist nach jedem gestarteten bzw. abgebrochenen Training (und beim Profilwechsel) wieder leer. Bis zum Start bleibt sie beim Hin- und Herwechseln
  der Reiter erhalten; „Neu mischen“ in der Vorschau behält die festen Übungen.
- In der Plan-Vorschau feste Übungen mit kleinem 📌 markieren.

## 4. Abschluss
- Version **1.14.0** (`APP_VERSION` in `index.html`, `VERSION` in `sw.js`).
- `CLAUDE.md` aktualisieren (Frost-Abzeichen, `ablauf` im Verlauf + Wiederholen, „Fest dabei“).
- In Handy-Größe testen: Abzeichen-Wand/Knopf/Overlay in beiden Designs; Wiederholen aus Verlauf (neues Zufallstraining mit Runden, Plan, Frei, alter Eintrag ohne `ablauf`)
  und aus der Statistik; „Fest dabei“ mit/ohne Runden, mit „Geräte nacheinander“, mit Übung außerhalb der Kategorien, Überlänge-Hinweis, Liste leer nach Training.
- Danach wie üblich in `main` mergen und kurz zusammenfassen, was geändert wurde.
