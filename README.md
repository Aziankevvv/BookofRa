# Nilgold für CC:Tweaked 1.89

Ein eigenständiges Walzenspiel mit ägyptischer Pixelgrafik, Diskettenanmeldung und fünfstufiger Risikoleiter. Alle Bilder und Töne sind in `nilgold.lua` enthalten. Das Spiel verwendet die virtuelle Währung des Minecraft-Bankservers.

## Installation

1. Baue einen **Advanced Monitor aus 6 Blöcken Breite und 4 Blöcken Höhe**. Die Wand aus 24 Blöcken muss als ein Monitor verbunden sein. Schließe ihn direkt oben an den Computer an.
2. Schließe das Modem für Bankserver **6829** links und das Kabelmodem für die Geräte rechts an. Verbinde das rechte Modem über Networking Cable mit je einem Wired Modem am Disk Drive und am Speaker. Aktiviere die Modems an beiden Geräten per Rechtsklick. Das Spiel meldet die erkannten Gerätenamen am Computer.
3. Kopiere **nur `nilgold.lua`** ins Hauptverzeichnis des Spielcomputers. Im lokalen Minecraft-Spiel lässt sich die Computer-ID mit `id` anzeigen. Der zugehörige Ordner liegt innerhalb des Weltordners unter `computer/<ID>/`. Auf einem Server kann die Datei über den dort freigegebenen Dateitransfer übertragen werden.
4. Starte am Computer mit `nilgold`. Für automatischen Start kannst du zusätzlich `startup.lua` übernehmen. Wenn bereits ein Startprogramm existiert, füge dort stattdessen `shell.run("/nilgold.lua")` ein.
5. Für einen öffentlich zugänglichen Automaten empfiehlt sich der CraftOS-Befehl `set shell.allow_disk_startup false`. Er verhindert, dass beim Neustart ein fremdes Startprogramm auf der eingelegten Diskette Vorrang hat. Schütze den Computer und die Kabel vor direktem Zugriff.

| Anschluss am Computer | Gerät | Verwendung |
| --- | --- | --- |
| `top` | Advanced Monitor, 6 × 4 | Touch, 121 × 52 Zeichen bei Textgröße 0,5 und 242 × 156 Bildpunkte |
| `left` | Bankmodem | Rednet an ID 6829, Protokoll `banking`, ATM-Name `casino_1` |
| `right` | Wired Modem | Disk Drive und Speaker über das Kabelnetz |

Bei mehreren Laufwerken setze in der Tabelle `cfg` am Anfang der Datei die Namen, etwa `drive="drive_0", speaker="speaker_1"`. Nur Geräte des rechten Kabelnetzes werden verwendet. Ohne Speaker bleibt das Spiel bedienbar. Der Ton lässt sich über das Lautsprechersymbol umschalten. Rednet darf für den Bankverkehr nur links geöffnet sein.

## Spielen

- Lege eine bei der Bank registrierte Diskette ein. Tippe die **fünfstellige PIN** am Monitor oder über die Tastatur ein und bestätige mit **OK**. Die Taste **<** korrigiert die letzte Ziffer. Die Diskette bleibt bis zur manuellen Entnahme im Laufwerk.
- Wähle mit **−** und **+** die Linienzahl und den Betrag pro Linie. Eine bezahlte Runde kostet Linienzahl × Betrag. Der Standard sind 9 Linien zu je 1. **Start** sendet die Abbuchung an die Bank. Erst nach Bestätigung drehen sich die Walzen.
- Tippe eine Nummer am Rand an, um den Linienverlauf zu sehen. **Info** zeigt die Gewinntabelle mit Symbolbildern, alle neun Linien und die Regeln. Die hellen Rahmen markieren die passenden Felder. Bei mehreren Treffern wechselt die Anzeige.
- **Nehmen** schreibt den gesamten offenen Gewinn auf dem Bankkonto gut. **Leiter** öffnet die Risikoansicht. Dort kannst du noch ohne Risiko nehmen. Jeder Druck auf **Risiko** verdoppelt den Gewinn mit 50 % Wahrscheinlichkeit oder setzt den offenen Gewinn auf null. Das übrige Guthaben bleibt unberührt. Nach fünf Erfolgen wird der 32-fache Betrag zur Gutschrift gesendet.
- Zur Abmeldung entnimm die Diskette direkt am Laufwerk. Das Programm wirft sie nie aus. Wer die eingelegte und freigeschaltete Karte am Monitor vorfindet, kann weiterspielen. Ein noch offener Gewinn oder Freispielstand lässt sich **am selben Automaten** nach erneuter Anmeldung mit derselben Karte fortsetzen.

## Linien und Freispiele

Es zählen die ersten 1 bis 9 Linien. Jede Zelle der Tabelle gibt die Position auf der jeweiligen Walze an. O bedeutet oben, M Mitte und U unten.

| Linie | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| 1 | M | M | M | M | M |
| 2 | O | O | O | O | O |
| 3 | U | U | U | U | U |
| 4 | O | M | U | M | O |
| 5 | U | M | O | M | U |
| 6 | M | O | O | O | M |
| 7 | M | U | U | U | M |
| 8 | U | U | M | O | O |
| 9 | O | O | M | U | U |

Eine Kombination beginnt links auf der ersten Walze und läuft ohne Lücke weiter. Pro aktiver Linie zählt die längste gültige Kombination. Der Faktor aus der Gewinntabelle wird mit dem Einsatz pro Linie multipliziert. Die Papyrusrolle ist Joker und Streusymbol. Jede normale Gewinnkombination braucht mindestens ein echtes Symbol.

Drei, vier oder fünf Rollen irgendwo auf dem Feld zahlen zusätzlich das 2-, 12- oder 60-Fache des Gesamteinsatzes und bringen **10 Freispiele**. Mit **Frei** wird jeweils eine Runde ohne Abbuchung gespielt. Einsatz und Linien bleiben unverändert. Weitere drei oder mehr Rollen bringen zehn zusätzliche Runden mit demselben Bonussymbol.

Das ausgeloste Bonussymbol zählt auf jeder Walze einmal. Sobald es für einen Gewinn auf genügend Walzen erscheint, füllt es diese Walzen und zahlt zusätzlich auf allen aktiven Linien, auch mit Lücken. Ein Joker kann es nicht ersetzen. Der Gesamtgewinn steht nach der letzten Freirunde zum Nehmen oder für die Leiter bereit.

## Bank und unterbrochene Buchungen

Das Programm verwendet die Disketten-ID als Kontonummer und das vorhandene `banking`-Protokoll mit `bal`, `wit` und `dep`. Der ATM-Name `casino_1` ist aus den anderen Casino-Projekten übernommen und kann in `cfg.atm` angepasst werden. **Die PIN wird an den Bankserver übertragen.** Das vorliegende Protokoll verschlüsselt die PIN nicht. Die lokale Bankserver-Vorlage kann sie in ihren Logs erfassen. Verwende ausschließlich eigene Spiel-PINs. Das Spiel schreibt keine PIN und keine Kontodaten auf die Diskette. Das lokale Buchungsjournal unter `/.nilgold` enthält die Disketten-ID und den Spielstand, keine PIN.

Das Bankprotokoll liefert keine eindeutige Vorgangsnummer. Bei ausbleibender Antwort wartet das Spiel nach acht Sekunden gesperrt weiter auf eine verspätete Antwort. Es sendet keine zweite Buchung. Wenn keine Antwort mehr eintrifft, prüfe als Betreiber die Verbindung und das Bankprotokoll. Beende das Spiel am Computer mit Strg+T. Bei einer offenen Buchung arbeite wie folgt.

1. Zeige den Vorgang mit `nilgold pruefen 123` an. Ersetze 123 durch die auf dem Computer angezeigte Disketten-ID. `wit` steht für den Einsatz, `dep` für die Gutschrift. Eine reine Kontostandsanfrage lässt sich nach einem Neustart wiederholen.
2. **Erst nach eindeutigem Abgleich mit der Bank** bestätige den tatsächlichen Ausgang mit `nilgold pruefen 123 gebucht` oder `nilgold pruefen 123 abgelehnt`. Dies korrigiert ausschließlich den lokalen Stand. Bei einer bestätigten Abbuchung bleibt ein möglicher Gewinn verfügbar. Bei einer abgelehnten Gutschrift bleibt der offene Gewinn erhalten. Bei unklarem Status keine Entscheidung raten.
3. Starte `nilgold` erneut und melde die betreffende Karte an. Lösche den Journalordner nicht, solange es offene Beträge oder Freispiele gibt.

## Technik und Quellen

Die Spielmechaniken wurden anhand der [Greentube-Spielbeschreibung](https://b2b-assets.greentube.com/wp-content/uploads/bookofraclassic_nl.pdf) und der [Spielregeln mit Liniendiagramm](https://content.klondaika.lv/klondaika_lv/files/Casino-games-rules/Book%20of%20Ra%20Classic.pdf) recherchiert. Die Leiter orientiert sich am [Prinzip der Gewinnverdopplung](https://www.slot-spiele.de/risikoleiter/). Nilgold hat eigene Bilder, Walzenstreifen, Gewinnfaktoren und eine eigene Oberfläche.

Für die Darstellung werden [Monitor-Touch und blit](https://tweaked.cc/peripheral/monitor.html) mit den 2 × 3 Grafikzeichen und 16 eigenen Palettenfarben kombiniert. Der Speaker nutzt [playNote](https://tweaked.cc/peripheral/speaker.html). Die [Disketten-ID](https://tweaked.cc/peripheral/drive.html) kommt vom Laufwerk. Das Spiel braucht keine HTTP-Verbindung, externen Bilddateien oder neueren Audio-APIs.

Getestet mit der Cobalt-Laufzeit und der Tabellenserialisierung aus CC:Tweaked 1.89.2 für Minecraft 1.12.2, simulierten Geräten und simulierter Bank. Die Vorschau zeigt die ausgegebenen Monitorzeichen. Eine Minecraft-Liveverbindung zur Bank wurde nicht aufgebaut.

Im Quellprojekt baut `node src/build.cjs` die eigenständige Lua-Datei aus `src/game.lua` und den gezeichneten Symbolen. Mit Java 17 oder neuer und dem lokalen Mod-JAR testet `java -cp "<Pfad zum CC-Tweaked-JAR>" tests/CobaltCheck.java tests/check.lua .check/frames.txt` den Code. Lege dafür zuvor das Verzeichnis `.check` an. `node tests/preview.cjs` rendert die Testbilder.

