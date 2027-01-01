# Emet – eine App. Drei KI-Motoren. Große Modelle lokal.

**95 Milliarden Parameter auf einem Mac mit 36 GB Arbeitsspeicher.** Emet vereint Splash, MLX und llama.cpp in einer einzigen Mac-App. So kannst du leistungsstarke lokale KI-Modelle nutzen, ohne für jedes Modell oder Format einen anderen Client installieren zu müssen.

**[⬇ Emet für Mac herunterladen (DMG)](https://github.com/7vhz87z8j5-source/emet-download/releases/latest/download/Emet-Mac.dmg)** · [ZIP-Download](https://github.com/7vhz87z8j5-source/emet-download/releases/latest/download/Emet-Mac.zip) · [iPhone & iPad](https://apps.apple.com/app/id6844931477) · [Android](https://play.google.com/store/apps/details?id=de.leventbiricik.emet)

**Emet Mac 1.0.112** · Apple Silicon · macOS 13 oder neuer · signiert und von Apple notarisiert.

[DMG 1.0.112](https://github.com/7vhz87z8j5-source/emet-download/releases/download/v1.0.112/Emet-Mac.dmg) · [ZIP 1.0.112](https://github.com/7vhz87z8j5-source/emet-download/releases/download/v1.0.112/Emet-Mac.zip) · [SHA-256](https://github.com/7vhz87z8j5-source/emet-download/releases/download/v1.0.112/SHA256SUMS.txt)

[Installation und Update](#installation-und-update) · [Neu in 1.0.112](#neu-in-emet-mac-10112) · [Projektbeispiel](#ein-projekt-ausprobieren) · [Datenschutz](#deine-daten-und-deine-entscheidungen)

## Installation und Update

1. Lade die DMG oder ZIP herunter. Für die Mac-App brauchst du einen Mac mit Apple Silicon und mindestens macOS 13. Einzelne KI-Motoren haben höhere Anforderungen.
2. **Beim Update** lasse laufende Aufträge fertig werden oder halte sie an. Beende Emet mit ⌘Q. Sichere wichtige Arbeit vor dem Austausch.
3. Öffne die DMG oder entpacke die ZIP. Ziehe Emet in „Programme“. Bei einem Update ersetze dort die bisherige App. Deine Modelldateien und Chats liegen separat.
4. Öffne Emet aus „Programme“. Bei der ersten Einrichtung hilft dir die App, ein passendes Modell zu wählen und herunterzuladen. Dafür brauchst du Internet und ausreichend freien Speicher.

<details>
<summary>Download mit SHA-256 prüfen</summary>

Speichere die [Prüfsummen für 1.0.112](https://github.com/7vhz87z8j5-source/emet-download/releases/download/v1.0.112/SHA256SUMS.txt) und das gewünschte Paket im selben Ordner. Öffne dort ein Terminal. Führe für die DMG folgenden Befehl aus.

```sh
shasum -a 256 Emet-Mac.dmg
```

Für die ZIP verwende `shasum -a 256 Emet-Mac.zip`. Vergleiche die vollständige Ausgabe vor dem Dateinamen mit der passenden Zeile in der Prüfsummendatei. Bei einer Abweichung öffne das Paket nicht und lade es erneut aus dem [Release](https://github.com/7vhz87z8j5-source/emet-download/releases/tag/v1.0.112).

</details>

## Drei Motoren statt drei verschiedener Apps

| Motor | Was er besonders gut kann |
| --- | --- |
| **Splash** | Spezialisierte Beschleunigung für unterstützte Modelle. Lädt bei Bedarf einzelne Modellteile von der SSD nach und kombiniert passende Modelle mit einem schnelleren Vorschreibmodell. So werden auch Modelle möglich, deren Dateien größer als der verfügbare RAM sind. |
| **MLX** | Für Apples Chiparchitektur optimiert. Effiziente lokale Inferenz mit kompatiblen MLX-Modellen und gemeinsamem Arbeitsspeicher. |
| **llama.cpp** | Breite Unterstützung für GGUF-Modelle, unterschiedliche Modellarchitekturen und Quantisierungen sowie Metal- und CPU-Inferenz. |

Emet empfiehlt den passenden Motor für dein Modell, deinen Mac und deine Aufgabe. Du kannst ihn bei kompatiblen Modellen auch selbst wählen. **Deine Chats, Projekte, Dokumente, Werkzeuge und dein Wissen bleiben dabei in derselben App.** Statt dich auf ein Modellformat oder eine einzige Inferenztechnik festzulegen, hast du eine gemeinsame Oberfläche für drei etablierte Technologien.

## Große Modelle auf einem Mac mit 36 GB RAM

Große Sprachmodelle müssen nicht vollständig in den Arbeitsspeicher passen. Bei passenden Mixture-of-Experts-Modellen (MoE) kann Splash nur die gerade benötigten Modellteile aus dem SSD-Speicher in den RAM holen. Du profitierst von großen Modellen auch auf kompakteren Macs, sofern Modell, Quantisierung und Hardware zusammenpassen.

**Mistral 5 Nano 95B:** Auf einem Mac Studio mit M5 Max, 36 GB RAM und Splash erreichte das 2-Bit-Modell in unseren Texttests 112–158 ausgegebene Tokens pro Sekunde. Im integrierten Emet-Test waren es rund 115 Tokens/s auf Deutsch und 155 Tokens/s bei Code. Die Modellvariante wurde ohne Bildverarbeitung getestet.

| Arbeitsspeicher | Beispiele aus Emets Modellangebot |
| --- | --- |
| 16 GB | Qwen- und Gemma-Modelle in kleineren Größen |
| 32 GB | Qwen4 35B-A3B, Muse Glimmer 1.5 30B, Qwen3.8 27B |
| 36 GB | Mistral 5 Nano 95B (2-Bit), NVIDIA Nemotron-Labs Cascade-3 30B, weitere Splash-Varianten bis 122B/125B |
| 64–96 GB | Qwen3-Coder-Next 80B oder gpt-oss 120B (je nach RAM und Variante) |
| 192–384 GB | MiniMax M2.1 230B, GLM-4.7 355B, Qwen3-Coder 480B (je nach RAM und Variante) |
| 512 GB | Auch Modellvarianten wie DeepSeek V3.1 671B oder Kimi K2.6 mit 1 Billion Parametern sind im Katalog aufgeführt. |

Die Tabelle zeigt Modellangebote und Voraussetzungen, keine garantierten Benchmarks. Nicht jede Variante wurde auf jeder RAM-Stufe praktisch getestet. Die größeren Modelle können erheblichen SSD-Speicher und längere Ladezeiten benötigen. Tatsächliche Geschwindigkeit, Kontextlänge und Qualität hängen von Chip, Quantisierung und Aufgabe ab. Splash ist in Emet ab M3 mit macOS 26.4 verfügbar; einzelne Modelle verlangen mehr RAM. MLX ist in Emet ab macOS 14 verfügbar.

## Der Emet-Kern: tippen, sprechen und zeigen

Der runde Punkt auf der Emet-Bühne ist der **Kern**. Er macht Emet zu einem interaktiven Assistenten, nicht nur zu einem Chatfenster.

| Geste | Aktion |
| --- | --- |
| **Antippen** | Öffne die Eingabe und schreib deine Frage. Du kannst auch direkt lostippen. |
| **Gedrückt halten** | Sprich mit Emet. Loslassen sendet die Aufnahme, Wegziehen verwirft sie. |
| **Ziehen** | Zeige mit dem Kern auf einen Absatz, ein Bild, ein Blatt oder sogar auf Inhalte eines anderen Programms. Emet liest gezielt das, worauf du zeigst, und kann passende Schritte vorschlagen. |
| **Bestätigen** | Bei einer angezeigten Aktionsvorschau führst du die angebotene Änderung durch Halten des Kerns aus; Escape verwirft sie. |

Für Sprachgespräche gibt es den freihändigen Dialog: Emet hört zu, antwortet laut und lässt sich durch Berühren des Kerns sofort unterbrechen. Mit **⌥ Leertaste** öffnest du das Schnellfenster auch außerhalb des Hauptfensters. Für Mikrofon und Bildschirmzugriff sind gegebenenfalls deine macOS-Freigaben nötig.

### So behältst du den Überblick

- **Bühne und Zeitachse:** Führe Gespräche in Fäden und springe zu früheren Ständen. Zurückspulen zeigt den früheren Zustand; Änderungen lassen sich separat mit Vorschau rückgängig machen.
- **Funken:** Starte eine Aufgabe im Hintergrund und frag währenddessen weiter. Ergebnisse erscheinen in der Seitenleiste; Aktionen, die deine Zustimmung brauchen, warten auf dich.
- **Modellvergleich:** Wähle je Faden ein Modell, vergleiche zwei Modelle nebeneinander oder lade bei ausreichendem Arbeitsspeicher zwei Modelle. Der Projektmanager führt Aufträge nacheinander aus.
- **Weiter damit:** Verwandle eine Antwort in ein Dokument, einen Termin, eine Erinnerung, einen Mail-Entwurf oder eine Routine; die Vorschau zeigt dir zuerst die geplante Aktion.
- **Eigenes KI-Backend:** Nutze Emets optionalen lokalen API-Server auch mit kompatiblen Programmen und Code-Editoren. Der Server ist anfangs ausgeschaltet.

## Mehr als ein Modell-Player

- **Chat und Programmierung:** Schreibe, plane, übersetze und analysiere. Erzeuge Code und prüfe ihn mit freigegebenen Entwicklungswerkzeugen.
- **Dein Wissen:** Verbinde ein GitHub-Repository, etwa dein Obsidian-Vault. Emet durchsucht die lokale Kopie und kann passende Quellen anzeigen. Änderungen prüfst du als Entwurf bzw. Pull Request.
- **Projekte statt isolierter Chats:** Organisiere Gesprächsfäden, Unterlagen, Anweisungen und Entscheidungen. Nutze optional ein eigenes Gedächtnis und lasse bei langen Gesprächen eine Übergabe erstellen.
- **Dokumente und Bilder:** Arbeite mit PDFs, Word-Dateien, Tabellen, Texten und Screenshots. Erstelle Dokumente, Tabellen, kleine Webseiten und mit geeigneten lokalen Bildmodellen auch Bilder.
- **Browser und Mac-Werkzeuge:** Recherchiere neben dem Chat, arbeite mit Dateien und nutze freigegebene Mac-Funktionen. Vor sensiblen Aktionen und Veröffentlichungen fragt Emet nach.
- **Sprache, Routinen und Erweiterungen:** Diktiere, lass dir Antworten vorlesen, richte wiederkehrende Aufgaben ein und ergänze Skills oder MCP-Werkzeuge.

## Neu in Emet Mac 1.0.112

### Projekte Schritt für Schritt fortsetzen

- Der Projektmanager stellt Aufträge in eine Warteschlange. Sobald ein Arbeitspaket erfolgreich abgeschlossen ist, beginnt das nächste. Eine ausstehende Entscheidung oder ein Fehler bleibt sichtbar. Für eine feste Reihenfolge schreibe „Bearbeite nacheinander“ und gib die Schritte als nummerierte Liste an.
- „Mach weiter, wo der letzte Faden aufgehört hat“ greift den letzten passenden Arbeitsstand auf. Aus einem Unterfaden kannst du offene Aufgaben an den Projektmanager für einen Folgefaden übergeben.
- Jeder Unterfaden zeigt verwendete und freie Tokens sowie die Übergabegrenze. Emet kennzeichnet Schätzungen. Bei aktivierter automatischer Übergabe wechseln Projektfäden ab 80 % nach dem laufenden Schritt. Für normale Chats gilt deine Einstellung.

### Freigaben im Projekt behalten

- Öffentliche Websuche und Seitenlesen kannst du einmal für ein Projekt erlauben. Die Freigabe gilt über mehrere Domains, Fäden und Neustarts hinweg.
- Mit „Für das Projekt merken“ gilt die Dateifreigabe auch für neue Unterordner im bestätigten Arbeitsordner. Lokale Terminalprüfungen haben eine eigene Projektfreigabe. Die Rechte kannst du unter „Vertrauen“ widerrufen oder „Immer fragen“ wählen.
- Repository-Lesen und Schreiben bleiben getrennt. Jede Änderung im Repository braucht eine eigene Bestätigung. Neue Bereiche, sensible Befehle, Uploads und Veröffentlichungen brauchen eine gesonderte Zustimmung.

### Ein Projekt ausprobieren

Öffne den Projektmanager in einem neuen Projekt und sende diese drei Schritte als **eine Nachricht**. Verwende einen leeren Testordner und aktiviere die Dateiwerkzeuge.

```text
Bearbeite nacheinander diese drei Aufgaben. Nutze je Aufgabe einen Faden.
1. Schreibe drei Vorschläge für einen Ausflug in Dateien/Ausflug/Ideen.txt.
2. Lies Dateien/Ausflug/Ideen.txt und schreibe für die erste Idee eine Packliste in Dateien/Ausflug/Plan/Packliste.txt.
3. Lies beide Dateien und schreibe eine kurze Zusammenfassung in Dateien/Ausflug/Ueberblick.txt.
```

Wähle beim ersten Schreibzugriff **„Für das Projekt merken“**, wenn du den angezeigten Arbeitsbereich dauerhaft freigeben willst. Bei einer längeren Vorschau kannst du die dauerhafte Freigabe über das Kontrollkästchen auswählen. **„Einmal erlauben“** gilt nur für die aktuelle Aktion. Prüfe anschließend die drei Dateien.

Emet arbeitet die Liste selbstständig ab, solange die App läuft und das Modell verfügbar ist. Bei einer offenen Entscheidung, einem Fehler oder einer Pause prüfe den letzten Faden und das zuletzt gespeicherte Ergebnis. Mit „Mach weiter, wo der letzte Faden aufgehört hat“ kannst du die Arbeit wieder aufnehmen. Prüfe wichtige Ergebnisse selbst, besonders vor weiteren Änderungen. Ein erfolgreiches Werkzeugergebnis garantiert keine fachliche Richtigkeit.

### Kontext passend zum Modell wählen

Emet bietet automatisch und manuell bis zu **16.777.216 Tokens** für das gesamte Kontextfenster an. Wie viel davon nutzbar ist, hängt vom Modell und vom verfügbaren Speicher ab. MLX und llama.cpp berücksichtigen Modellgröße, Quantisierung, KV-Cache, Hilfsmodelle, Reserven und weitere geladene Modelle. Splash kann bei Bedarf bis zu 12 GiB temporären SSD-Cache nutzen.

Emet berechnet den Speicherbedarf von Gemma 4 und Cascade-3 genauer und erkennt Fehler beim Aufwärmen von llama.cpp. Der lokale Server akzeptiert für Chat Completions, Completions und Messages Textanfragen bis 200 MB. Das Modelllimit gilt weiterhin.

### Was wir gemessen haben

- **Auf einem Mac Studio mit M5 Max und 36 GB RAM** startete Qwen4 35B-A3B über Splash automatisch mit 262.144 Tokens. In einem separaten Lauf verarbeitete Qwen4 eine Eingabe mit 373.768 Tokens und gab eine Zahl vom Textanfang korrekt wieder.
- **NVIDIA Nemotron-Labs Cascade-3 30B-A3B** lief als GGUF Q4_K_M mit llama.cpp und Metal. Bei einem Fenster von 524.288 Tokens beantwortete es eine Eingabe mit 4.057 Tokens korrekt. Bei 1.048.576 Tokens reichte der Speicher schon beim Aufwärmen nicht aus.
- **Simuliert** haben wir Modellstarts bis 16.777.216 Tokens für Splash, MLX und llama.cpp. Eine echte Inferenz mit dieser Länge steht aus. Die Kontextwerte für Qwen3.5 9B und Gemma 4 12B sind Hochrechnungen.

## Auch auf iPhone, iPad und Android

Emet begleitet dich unterwegs mit kleineren lokalen Modellen, passend zur Hardware des Mobilgeräts. Für anspruchsvolle Aufgaben kannst du die mobile App mit deinem eigenen Mac verbinden und das dort geladene Modell nutzen. Splash selbst läuft in Emet auf dem Mac.

[Für iPhone und iPad herunterladen](https://apps.apple.com/app/id6844931477) · [Für Android herunterladen](https://play.google.com/store/apps/details?id=de.leventbiricik.emet)

## Deine Daten und deine Entscheidungen

Lokale Modelle verarbeiten deine Eingaben auf dem Gerät. Emet verwendet für den lokalen Chat keine Cloud-KI, kein Tracking und keine Analysedienste. Wenn du das Gedächtnis aktivierst, kannst du gespeicherte Erinnerungen ansehen, ändern oder löschen. Auch Chats, Projekte und Modelle lassen sich entfernen.

Einige Funktionen brauchen eine Verbindung nach außen. So kannst du entscheiden, welche du nutzen möchtest.

- **Downloads und Websuche.** Beim Laden von Modellen und Hilfsdateien kontaktiert Emet die jeweiligen Anbieter. Bei einer Websuche erhält der Suchdienst die Suchbegriffe. Für die reine Offline-Nutzung schalte „Web“ aus.
- **Browser.** Besuchte Seiten sehen Eingaben und hochgeladene Dateien. Emet nutzt für die Namensauflösung Quad9, um bekannte schädliche Domains zu blockieren. Quad9 sieht die angefragten Domainnamen. Ist der Dienst nicht erreichbar, nutzt Emet den Namensdienst deines Netzes.
- **Trennung im Browser-Chat.** Nach der Browsernutzung sind im selben Faden Zugriffe auf Dateien, E-Mails, Termine, Bildschirm, MCP-Plugins und andere Chats gesperrt. Nur von dir freigegebene Seiten können mit dem Gedächtnis arbeiten.
- **GitHub.** Verbundene Repositories werden lokal synchronisiert. Beim Hochladen gelangen die bestätigten Inhalte ins gewählte Repository. Wer dort mitlesen kann, hängt von den Zugriffsrechten ab. Für ein rein lokales Gedächtnis lässt du „Gedächtnis im GitHub-Repo speichern“ ausgeschaltet.
- **Weitere Dienste.** Bei der Verbindung mit deinem Mac gehen Anfragen an diesen Rechner. Externe Plugins und die Android-Spracheingabe können Daten an den jeweiligen Dienst übertragen.

Mehr dazu in der [Datenschutzerklärung](https://emet-ki.netlify.app/#datenschutz).

## Inferenzmotoren

Die drei Inferenzmotoren stammen aus eigenständigen Projekten: [Splash](https://github.com/incoai/splash), [MLX](https://github.com/ml-explore/mlx) und [llama.cpp](https://github.com/ggml-org/llama.cpp). Emet verbindet sie mit einer einheitlichen Benutzeroberfläche.

**[Jetzt Emet für Mac herunterladen](https://github.com/7vhz87z8j5-source/emet-download/releases/latest/download/Emet-Mac.dmg)** · [ZIP](https://github.com/7vhz87z8j5-source/emet-download/releases/latest/download/Emet-Mac.zip) · [Alle Releases](https://github.com/7vhz87z8j5-source/emet-download/releases)

## Nutzung und Lizenzen

Emet ist kostenlos nutzbar. Für die KI-Modelle gelten die Lizenzen der jeweiligen Anbieter. KI-Antworten können Fehler enthalten. Prüfe wichtige Angaben, Berechnungen und Code vor der Verwendung.

Wenn etwas nicht funktioniert, erreichst du den Support in der App über **„Problem melden“**.

**Emet darf nicht verkauft oder weitergegeben werden. Die Weitergabe und der Verkauf der App sind ausdrücklich untersagt.**
