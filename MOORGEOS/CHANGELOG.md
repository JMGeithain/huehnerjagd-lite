# Änderungsprotokoll

## Version 0.8.1 – Testpaket (29. Dezember 2026, nur Farbänderung)

- Der Anwender hat 0.8 getestet und bestätigt: „lieber hellgelber als grün, es geht aber alles!“ Deshalb nur die Hühnerfarben geändert: hellgelber Körper und lachsorange Flügel statt hellgrün/dunkelgrün, in Spiel-Sprite und Icons (48×30 und 15×15). Magenta-Kamm mit drei kurzen Spitzen, Silhouette, Spielablauf, Info, Hilfe und alles Übrige unverändert; Versionsanzeige 0.8.1.
- Nichts hochgeladen; Upload erst nach dem Retest des Anwenders.

## Version 0.8 – vom Anwender funktional bestätigt (29. Dezember 2026)

- Umbenennung in **Hühnerjagd lite** (sichtbarer Name überall: Fenster, Info, Hilfe, Doku; bis 0.7 „GeoMoorhuhn lite“). Interne Bezeichner (`MoorGEOS…`), Dateiname `moorgeos.geo` und Token `MHun`/16506 bleiben bewusst, damit die neue Fassung die alte in `WORLD` sauber ersetzt. Repository noch nicht umbenannt (Vorschlag: `huehnerjagd-lite`, erst nach Freigabe des Anwenders), nichts hochgeladen.
- Hühnergrafiken in Spiel und Icon farblich und in der Silhouette eigenständig: hellgrüner Körper, dunkelgrüne Flügel, Magenta-Kamm mit drei kurzen Spitzen statt der einen hohen Kammfeder; Icons neu aus dem umgefärbten Sprite erzeugt (48×30 und 15×15, 4-bit mit Maske).
- Info-Fenster: exakt „Programmiert mit Hilfe von KI (Muse, ChatGPT und Claude)“ als letzte Zeile vor OK, Versionsanzeige 0.8, übrige Info-Inhalte und Logo unverändert.
- ESC schließt jetzt nur das Info-Fenster (`@VMO_CANCEL` am einzigen OK-Knopf, wie bei den Schwester-Apps); OK schließt wie bisher.
- Logo-GString mit `GSEndString()` abgeschlossen (Maske und Pixeldaten unverändert) gegen Schraffur/Absturz beim zweiten Öffnen der Info.
- Echte Hilfe `HUEHNH.000` („Hühnerjagd Hilfe“, Quelle `hilfe/HILFE-VORSCHLAG.TXT`) nach `USERDATA\HELP`; F1 und „?“ laufen über die Oberfläche (`ATTR_GEN_HELP_FILE`/`ATTR_GEN_HELP_CONTEXT` TOC), kein doppeltes Hilfe-Menü.
- Sprechende Variablennamen (u. a. `crosshairCenterX/Y`, `previousCrosshairX/Y`, `shotHitBird`, `anyBirdFallingOrWaiting`, `scoreDigitIndex`), benannte Konstanten für Huhn-Zustände und Fall-Animation (`BIRD_FLYING/FALLING/WAITING`, `BIRD_FALL_STEP`, `BIRD_GROUND_Y`, `BIRD_WAIT_TICKS`) und erklärende Kommentare der Programmierschritte; bestehende Kommentare erhalten, Spielverhalten unverändert.
- `MOORGEOS/.gitattributes`: `.goc`/`.goh` als C zählen lassen, nur für diesen Ordner.
- README: Hinweis auf inoffizielles, nicht kommerzielles Fanprojekt, inspiriert von klassischen Moorhuhn-Spielen, ohne Verbindung zum Rechteinhaber der Moorhuhn-Marke (ak tronic Software & Services GmbH), eigener Code und eigene Grafiken, keine Originalgrafiken/-sounds.
- Nichts hochgeladen; Upload erst nach dem Retest des Anwenders.

## Version 0.7 – erfolgreich gebaut und im Emulator getestet

- Fallgeschwindigkeit für alle drei Hühner von 12 auf 18 Pixel pro Animationstakt erhöht (50 % mehr Weg pro Tick); Timerintervall bleibt unverändert.
- Während ein Huhn im Zustand FALLING ist, wird über dem normalen Hühner-Sprite ein deutlich fetteres, vollständig schwarzes X aus jeweils fünf parallelen Strichen pro Diagonale gezeichnet (statt des zuvor zu schwach sichtbaren roten X mit Kontur). Beim Respawn verschwindet das Trefferzeichen automatisch, da das Huhn wieder den Zustand FLYING erhält.
- Der Anwender meldet, dass die v0.6-Treffer-/Fall-/Respawn-Funktion bereits recht gut funktioniert. Der Anwender bestätigt: Version 0.7 wurde erfolgreich gebaut und die Änderungen funktionieren im Emulator.


## Version 0.6 – im Emulator funktionsfähig

- Trefferprüfung merkt sich, welches der drei fliegenden Hühner getroffen wurde.
- Nur das getroffene Huhn wechselt in den Zustand FALLING; fallende bzw. ausgeblendete Hühner können nicht erneut getroffen werden.
- Separater schneller GEOS-Timer animiert das Huhn nach unten, unabhängig von der 60-Sekunden-Spieluhr.
- Nach dem Aufkommen wird das Huhn fünf Animationstakte ausgeblendet und erscheint anschließend an einer anderen Startposition mit geänderter Flugrichtung wieder.
- Zwei Animationstakte nach dem Schuss wird ein synthetischer Stimmeffekt über `IP_CHOIR_AAHS` abgespielt, damit er das Schussgeräusch nicht überdeckt. Dies ist keine Sprachaufnahme.
- Der Falltimer wird beendet, wenn keine Hühner mehr in FALLING/WAITING sind, außerdem bei Spielende und beim Neustart.
- Versionsanzeige im Infofenster auf `Version 0.6` geändert.
- Erster Buildversuch: GOC meldete zwei Fehler wegen `retVal` im benutzerdefinierten `MSG_MOORGEOS_FALL_TICK`-Handler. Diese Timer-Nachricht besitzt keinen `MouseReturnParams`-Rückgabewert; die beiden unzulässigen `retVal->flags`-Zuweisungen wurden entfernt.
- Die Timer-Handler-Korrektur wurde anschließend erfolgreich in den laufenden Entwicklungsstand übernommen. Der Anwender bestätigt, dass Treffer-, Fall- und Respawn-Verhalten in v0.6 im Emulator bereits recht gut funktionieren.

## Version 0.5 – im Entwicklungszweig getestet

- Versionsanzeige im Infofenster auf `Version 0.5` geändert.
- Schussgeräusch auf das GEOS-Instrument `IP_GUNSHOT` umgestellt.
- Das Instrument wird mit `SoundAllocMusicNote(IP_GUNSHOT, 0, MIDDLE_C, DYNAMIC_FFFF, SSDTT_TEMPO, QUARTER, ...)` vorbereitet und bei Mausklicks über `UserStandardSound(SST_CUSTOM_SOUND, ...)` abgespielt.
- `library sound` in `src/moorgeos.gp` ergänzt. Damit wird `SoundAllocMusicNote` beim Linken aufgelöst; zuvor trat `SOUNDALLOCMUSICNOTE undefined2` auf.
- Anwender bestätigt erfolgreichen Build nach Ergänzung der Sound-Bibliothek.
- Anwender bestätigt den Emulator-Test: Der Klang funktioniert und klingt wie ein Schuss.

## Version 0.4 – 3. November 2026

### Grafik und Darstellung
- Masken- und Pixeldaten der 52 × 70 Pixel großen Vogel-Bitmap zeilenweise verschachtelt: je Scanline 7 Byte Maske plus 26 Byte 4-bpp-Pixeldaten.
- Dadurch werden die drei Hühner-Sprites vollständig statt als horizontale Streifen dargestellt.
- Transparenzmaske für das 72 × 72 Pixel große JM-Logo ergänzt. Äußerer schwarzer Hintergrund ist transparent; innere schwarze Motivteile bleiben erhalten.
- Schwarze Hintergründe der HUD- und Statusmeldungen vergrößert, damit die Schrift mehr Abstand zum Rand hat.
- Anwender bestätigt, dass die Darstellung im Emulator nicht mehr flackert.

### Spielablauf und Anzeige
- Drei bewegte Vogel-Sprites.
- Fadenkreuz während des Spiels.
- Punkte-, Fehler- und Zeitanzeige.
- 60-Sekunden-Runde, Treffer-/Daneben-Anzeige und Spielende-Meldung.

### Build und Test
- Anwender meldet erfolgreichen Build der `moorgeos.geo` mit 0 Compilerwarnungen und 0 Compilerfehlern.
- Version 0.4 wurde im Emulator gestartet und anhand von Bildschirmaufnahmen geprüft.

### Noch offen
- Mauszeiger-Rückwechsel bei Spielende und Neustart gezielt in weiteren Randfällen testen.
- Weitere Spielrunden und unterschiedliche Treffer-/Fehlschussfolgen prüfen.
- Reproduzierbaren Build mit den konkreten SDK-Versionen und vollständigen Toolchain-Informationen dokumentieren.

## Frühere Entwicklungsstände

Die ältere Prototyp-Fassung unter `src/` wurde zunächst als nicht kompilierter FreeGEOS-Entwurf dokumentiert. Version 0.4 ersetzt diesen Funktionsstand. Die Versionshistorie bleibt im Git-Verlauf nachvollziehbar.
