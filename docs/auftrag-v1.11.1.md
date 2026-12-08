# Auftrag: FlivFit Version 1.11.1 – Abzeichen-Knopf auf der Startseite

Bitte vorher `CLAUDE.md` lesen (Abschnitt „Abzeichen & Avatar“). Kleines Update auf v1.11.

## Abzeichen-Knopf neben dem Avatar
- In der Begrüßungszeile der Startseite (`.home-gruss`) **direkt links neben dem Avatar** (`#h-avatar`) einen runden Knopf im gleichen Stil wie der Avatar-Knopf
  (gleiche Größe, Karten-Hintergrund, Schatten), z. B. `#h-abzeichen`.
- **Inhalt:** ein kleines Sechseck-Abzeichen per `abzeichenSvg()` – das **zuletzt erreichte** Abzeichen (neuestes `datum` in `flivfit.abzeichen.<Profil>`)
  in seiner aktuellen Optik. Noch kein Abzeichen → blasses/Umriss-Sechseck.
- **Zähler-Punkt** oben rechts am Knopf mit der Anzahl erreichter Abzeichen (Reihen mit Stufe ≥ 1 + erreichte Einzel-Abzeichen), z. B. „14“.
  Kleiner runder Badge in Akzentfarbe, weiße Schrift; bei 0 ausblenden.
- **Tippen** öffnet direkt die Abzeichen-Wand (`navigiere('abzeichen')`).
- **Neues Abzeichen:** Wurde seit dem letzten Anzeigen der Startseite ein neues Abzeichen bzw. eine neue Stufe erreicht, hüpft der Knopf beim nächsten Öffnen
  der Startseite einmal kurz (CSS-Animation, bei `prefers-reduced-motion` aus). Merker z. B. als zuletzt gezeigter Stand pro Profil.
- Auf ca. 390 px Breite muss die Begrüßung weiterhin gut lesbar bleiben (Überschrift darf umbrechen; Knöpfe nicht quetschen).
- Profilwechsel aktualisiert Knopf und Zähler.

## Abschluss
- Version **1.11.1** (`APP_VERSION` in `index.html`, `VERSION` in `sw.js`).
- `CLAUDE.md` im Abschnitt „Abzeichen & Avatar“ ergänzen (Knopf auf der Startseite).
- In Handy-Größe testen (mit und ohne Abzeichen, Hüpfen nach neuem Abzeichen, Profilwechsel), dann wie üblich in `main` mergen und kurz zusammenfassen.
